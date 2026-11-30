# 40. UMA (integrated and shared-memory GPUs) on Windows: what we know and the usual traps

> **This is an add-on for UMA machines only.** The main write-up is about the usual PC: system RAM plus a discrete GPU with its own VRAM, which is what all our Windows test machines had. For that case, read:
> - [section 1](01-memory-model-gap.md): the console's one pool against separate CPU and GPU address spaces, the heap types (DEFAULT VRAM, UPLOAD system memory, GPU_UPLOAD Resizable BAR), and the RAM -> upload -> VRAM path;
> - [section 3.3](03-gpu-resources.md): where title-mapped buffers go (GPU_UPLOAD VRAM if available, otherwise write-combined system memory);
> - [section 5](05-exact-staging.md): getting texture bytes from system RAM into VRAM exactly, before each submission;
> - [section 8.3](08-lifetime-device-loss.md): the VRAM budget guard, which falls back to system memory under pressure, and [section 8.5](08-lifetime-device-loss.md): the commit limit;
> - [section 33](33-shared-core-findings.md): which memory number you are reading.

Notes for translator and port authors whose game misbehaves on integrated GPUs and APUs. Each point says where it comes from:
- **[ours, tested]**: measured on our machines;
- **[ours, code]**: what our own loader does, read from its source but not tested on a Windows UMA machine;
- **[general]**: standard D3D12/DXGI/driver behaviour that we did not test. Check it on the target machine before relying on it.

**Our coverage gap:** we never ran on a Windows UMA GPU. Our Windows machines all have discrete GPUs. Our only UMA machine is an AMD handheld running Linux under Proton, where vkd3d-proton and RADV handle memory differently from a Windows driver.

## 40.1 What UMA changes

- **[general]** There is one physical memory pool. The GPU's "VRAM" is either a firmware carve-out of system RAM (the "UMA frame buffer size" setting, e.g. 512 MB, 4 GB or 8 GB on AMD handhelds) or ordinary system RAM shared through the OS. Every byte the GPU uses is a byte the game's CPU side, the OS and the file cache don't get.
- **[general]** CPU and GPU share the same memory bandwidth. Heavy CPU copying or hashing slows the GPU, and a busy GPU slows CPU memory work. A higher power limit lets the GPU take more of that bandwidth.
- **[ours, tested, Linux]** A title showing about 24 GB in use on the handheld was resident memory plus GPU-mapped system RAM (GTT) plus swap, not one leak (section 33, "Which number are you reading?"). Chart them all together on a fixed route.

## 40.2 Detecting UMA correctly

- **[general]** Ask D3D12, not DXGI sizes: `CheckFeatureSupport(D3D12_FEATURE_ARCHITECTURE1)` reports `UMA`, `CacheCoherentUMA` and `IsolatedMMU` per node.
- **[general]** `DXGI_ADAPTER_DESC1.DedicatedVideoMemory` on an APU is only the carve-out, or a token value: Intel iGPUs often report about 128 MB, and AMD APUs report the firmware carve-out. `SharedSystemMemory` is usually about half of RAM. Neither is a budget.
- **[ours, code]** Our UMA classifier for picking a default graphics preset:
  1. Choose the adapter with `EnumAdapterByGpuPreference(DXGI_GPU_PREFERENCE_HIGH_PERFORMANCE)`, falling back to `EnumAdapters1(0)`.
  2. Treat `DedicatedVideoMemory == 0` as a first UMA hint.
  3. Create a throwaway device through the system `d3d12.dll` and take `D3D12_FEATURE_ARCHITECTURE.UMA` as the answer.
  4. UMA selects the conservative preset.

  Wine is checked first, so under Proton the class is "Wine", never "UMA".
- **[ours, code] A trap we found in our own loader:** a startup guard for anti-aliasing sizes its budget from `DedicatedVideoMemory` alone, with no UMA branch. On a Windows APU that number is the carve-out, so the guard would refuse or reduce AA even with plenty of shared memory. Any "VRAM < N GB" check built the same way has this problem.

## 40.3 Picking the right adapter (hybrid laptops, APU plus discrete GPU)

- **[ours, tested]** Early laptop test runs landed on the integrated GPU, and their timings described that GPU, not the discrete one (section 13). The fix:
  - prefer `DXGI_GPU_PREFERENCE_HIGH_PERFORMANCE`;
  - allow an override by adapter index (an environment variable in our case);
  - log the chosen adapter's name, LUID, vendor ID and dedicated MiB at startup.
- **[ours, code]** A follow-up bug of the same kind: a memory guard that queries adapter 0 while the device honours the override reads the wrong GPU. Look up the device's actual adapter by LUID (`IDXGIFactory4::EnumAdapterByLuid`) instead.
- **[general]** The Windows per-app "Graphics settings" preference and vendor control panels can override the choice. Record what the OS actually used in every test log.

## 40.4 Budgets and residency

- **[general]** Read budgets with `IDXGIAdapter3::QueryVideoMemoryInfo`. On UMA the budget is reported in the LOCAL segment group and NON_LOCAL is normally 0, so code that sums, or prefers, NON_LOCAL for "system memory" gets it wrong.
- **[general]** The budget moves when other apps allocate. Register `RegisterVideoMemoryBudgetChangeNotificationEvent` and react, rather than reading the budget once at startup.
- **[general]** Over budget, the video memory manager demotes, evicts and pages. On UMA that shows as stutter and system-wide memory pressure, not a clean out-of-memory error. `MakeResident`, `Evict` and `SetResidencyPriority` still apply.
- **[general]** A larger firmware carve-out is not more GPU memory overall. It moves RAM from the OS into a fixed GPU slice. Too big starves the game's CPU side; too small makes some games' "VRAM" checks fail. It is the user's setting and needs a reboot. Measure both before recommending one.

## 40.5 Heaps and copies

- **[general]** On UMA every heap type lives in system memory, but DEFAULT resources still use the GPU's layout and are not CPU-mappable. The usual UPLOAD -> DEFAULT copy still happens; it is memory-to-memory on the same bus, so it competes for bandwidth with everything else.
- **[general]** With `CacheCoherentUMA`, a CUSTOM heap (`D3D12_MEMORY_POOL_L0`, `D3D12_CPU_PAGE_PROPERTY_WRITE_BACK`) can be both CPU-visible and GPU-usable, which can remove a copy for buffers. Textures with `D3D12_TEXTURE_LAYOUT_UNKNOWN` can only be filled with `WriteToSubresource`. CPU/GPU ordering rules still apply: unified memory removes a copy, not the need to order conflicting accesses (section 34).
- **[ours, reasoning]** For an Xbox translator, unified memory does not let the GPU sample console-tiled title memory directly. The bytes are in a console tiled layout, so they still have to be detiled and their CPU writes tracked; we ruled that redesign out. See section 3 for how we placed title-mapped DEFAULT buffers in CPU-visible heaps, and section 33.2 for the desktop limits on CPU-visible textures.
- **[general]** `D3D12_FEATURE_D3D12_OPTIONS16.GPUUploadHeapSupported` (GPU_UPLOAD heaps) may be reported on some integrated GPUs. Treat it as a capability check, not a given.

## 40.6 Commit limit and page file

- **[ours, tested, Windows discrete GPU]** We hit commit-limit problems even with a discrete GPU: page-file size, and the need to commit title ranges lazily. Expect them to be worse on UMA, where GPU allocations also come out of system memory. Log commit-limit headroom (Task Manager "Committed", or `GetPerformanceInfo`) in every memory test.
- **[general]** Task Manager splits GPU memory into "Dedicated" (the carve-out) and "Shared". A game can look fine on Dedicated while Shared plus the process working set exhausts RAM.

## 40.7 What to log in every UMA test

1. The adapter: name, LUID, vendor, the `ARCHITECTURE1` flags (UMA, CacheCoherentUMA) and the firmware carve-out size.
2. Every 1-5 s: process private bytes and working set, system commit and commit limit, the `QueryVideoMemoryInfo` LOCAL budget and usage, and page faults.
3. Frame times on the same clock, so hitches can be matched to budget drops, eviction or paging.
4. On handhelds, the power limit, because it changes how much bandwidth the GPU takes.

## 40.8 Related sections

- Section 13: measurement discipline (which GPU a hybrid laptop actually used).
- Section 33: which memory number you are reading (RSS, GTT, committed, swap).
- Section 34: public references, including the RADV unified-heap driver option for integrated GPUs, which is off by default.
- Section 39: the Series X memory budget against PC VRAM, and a public report of an out-of-memory crash on an Intel integrated GPU without sparse support.
