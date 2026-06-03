# Core CapCut / ByteDance DLLs Analysis Report

This document contains the filtered list of core DLL files from the CapCut installation, excluding standard OS dependencies, C++ runtimes, and common third-party libraries (Qt, FFmpeg, CEF, OpenVINO, OpenGL, etc.).

## Summary Statistics

- **Total DLL Files Analyzed**: 235
- **Core CapCut / ByteDance DLLs Kept**: 44
- **Excluded DLLs (OS/Third-Party)**: 191

### Breakdown of Excluded DLLs by Category

- **Qt 6 Framework Library or Plugin**: 90 files
- **Windows OS API Set / Dependency**: 44 files
- **Common Third-Party Library**: 14 files
- **GPU / Graphics Engine Library (DirectX, OpenGL, Vulkan)**: 11 files
- **Microsoft C/C++ Runtime Library**: 10 files
- **FFmpeg Multimedia Library**: 9 files
- **System Utility / Compression Library**: 5 files
- **Machine Learning & AI Toolkit (Intel OpenVINO / NVIDIA TensorRT)**: 5 files
- **Chromium Embedded Framework (CEF)**: 2 files
- **Chromium Base Utility (Common Infrastructure)**: 1 files

---

## Batch-by-Batch Analysis (20 DLLs per Batch)

### Batch 1 (DLLs 1 to 20)

| Index | File Name | Relative Path | Size (KB) | Status | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `7z.dll` | `7z.dll` | 1461.8 | Exclude | System Utility / Compression Library |
| 2 | `api-ms-win-core-console-l1-1-0.dll` | `api-ms-win-core-console-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 3 | `api-ms-win-core-console-l1-2-0.dll` | `api-ms-win-core-console-l1-2-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 4 | `api-ms-win-core-datetime-l1-1-0.dll` | `api-ms-win-core-datetime-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 5 | `api-ms-win-core-debug-l1-1-0.dll` | `api-ms-win-core-debug-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 6 | `api-ms-win-core-errorhandling-l1-1-0.dll` | `api-ms-win-core-errorhandling-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 7 | `api-ms-win-core-fibers-l1-1-0.dll` | `api-ms-win-core-fibers-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 8 | `api-ms-win-core-file-l1-1-0.dll` | `api-ms-win-core-file-l1-1-0.dll` | 27.8 | Exclude | Windows OS API Set / Dependency |
| 9 | `api-ms-win-core-file-l1-2-0.dll` | `api-ms-win-core-file-l1-2-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 10 | `api-ms-win-core-file-l2-1-0.dll` | `api-ms-win-core-file-l2-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 11 | `api-ms-win-core-handle-l1-1-0.dll` | `api-ms-win-core-handle-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 12 | `api-ms-win-core-heap-l1-1-0.dll` | `api-ms-win-core-heap-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 13 | `api-ms-win-core-interlocked-l1-1-0.dll` | `api-ms-win-core-interlocked-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 14 | `api-ms-win-core-libraryloader-l1-1-0.dll` | `api-ms-win-core-libraryloader-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 15 | `api-ms-win-core-localization-l1-2-0.dll` | `api-ms-win-core-localization-l1-2-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 16 | `api-ms-win-core-memory-l1-1-0.dll` | `api-ms-win-core-memory-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 17 | `api-ms-win-core-namedpipe-l1-1-0.dll` | `api-ms-win-core-namedpipe-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 18 | `api-ms-win-core-processenvironment-l1-1-0.dll` | `api-ms-win-core-processenvironment-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 19 | `api-ms-win-core-processthreads-l1-1-0.dll` | `api-ms-win-core-processthreads-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 20 | `api-ms-win-core-processthreads-l1-1-1.dll` | `api-ms-win-core-processthreads-l1-1-1.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |


### Batch 2 (DLLs 21 to 40)

| Index | File Name | Relative Path | Size (KB) | Status | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 21 | `api-ms-win-core-profile-l1-1-0.dll` | `api-ms-win-core-profile-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 22 | `api-ms-win-core-rtlsupport-l1-1-0.dll` | `api-ms-win-core-rtlsupport-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 23 | `api-ms-win-core-string-l1-1-0.dll` | `api-ms-win-core-string-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 24 | `api-ms-win-core-synch-l1-1-0.dll` | `api-ms-win-core-synch-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 25 | `api-ms-win-core-synch-l1-2-0.dll` | `api-ms-win-core-synch-l1-2-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 26 | `api-ms-win-core-sysinfo-l1-1-0.dll` | `api-ms-win-core-sysinfo-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 27 | `api-ms-win-core-timezone-l1-1-0.dll` | `api-ms-win-core-timezone-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 28 | `api-ms-win-core-util-l1-1-0.dll` | `api-ms-win-core-util-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 29 | `API-MS-Win-core-xstate-l2-1-0.dll` | `API-MS-Win-core-xstate-l2-1-0.dll` | 14.8 | Exclude | Windows OS API Set / Dependency |
| 30 | `api-ms-win-crt-conio-l1-1-0.dll` | `api-ms-win-crt-conio-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 31 | `api-ms-win-crt-convert-l1-1-0.dll` | `api-ms-win-crt-convert-l1-1-0.dll` | 27.8 | Exclude | Windows OS API Set / Dependency |
| 32 | `api-ms-win-crt-environment-l1-1-0.dll` | `api-ms-win-crt-environment-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 33 | `api-ms-win-crt-filesystem-l1-1-0.dll` | `api-ms-win-crt-filesystem-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 34 | `api-ms-win-crt-heap-l1-1-0.dll` | `api-ms-win-crt-heap-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 35 | `api-ms-win-crt-locale-l1-1-0.dll` | `api-ms-win-crt-locale-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 36 | `api-ms-win-crt-math-l1-1-0.dll` | `api-ms-win-crt-math-l1-1-0.dll` | 31.8 | Exclude | Windows OS API Set / Dependency |
| 37 | `api-ms-win-crt-multibyte-l1-1-0.dll` | `api-ms-win-crt-multibyte-l1-1-0.dll` | 31.8 | Exclude | Windows OS API Set / Dependency |
| 38 | `api-ms-win-crt-private-l1-1-0.dll` | `api-ms-win-crt-private-l1-1-0.dll` | 75.8 | Exclude | Windows OS API Set / Dependency |
| 39 | `api-ms-win-crt-process-l1-1-0.dll` | `api-ms-win-crt-process-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 40 | `api-ms-win-crt-runtime-l1-1-0.dll` | `api-ms-win-crt-runtime-l1-1-0.dll` | 27.8 | Exclude | Windows OS API Set / Dependency |


### Batch 3 (DLLs 41 to 60)

| Index | File Name | Relative Path | Size (KB) | Status | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 41 | `api-ms-win-crt-stdio-l1-1-0.dll` | `api-ms-win-crt-stdio-l1-1-0.dll` | 27.8 | Exclude | Windows OS API Set / Dependency |
| 42 | `api-ms-win-crt-string-l1-1-0.dll` | `api-ms-win-crt-string-l1-1-0.dll` | 27.8 | Exclude | Windows OS API Set / Dependency |
| 43 | `api-ms-win-crt-time-l1-1-0.dll` | `api-ms-win-crt-time-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 44 | `api-ms-win-crt-utility-l1-1-0.dll` | `api-ms-win-crt-utility-l1-1-0.dll` | 23.8 | Exclude | Windows OS API Set / Dependency |
| 45 | `audioeffect.dll` | `audioeffect.dll` | 13557.3 | **Keep** | Core CapCut / ByteDance Component |
| 46 | `avcodec-61.dll` | `avcodec-61.dll` | 19249.3 | Exclude | FFmpeg Multimedia Library |
| 47 | `avdevice-61.dll` | `avdevice-61.dll` | 172.8 | Exclude | FFmpeg Multimedia Library |
| 48 | `avfilter-10.dll` | `avfilter-10.dll` | 5494.8 | Exclude | FFmpeg Multimedia Library |
| 49 | `avformat-61.dll` | `avformat-61.dll` | 3286.3 | Exclude | FFmpeg Multimedia Library |
| 50 | `avutil-59.dll` | `avutil-59.dll` | 1417.3 | Exclude | FFmpeg Multimedia Library |
| 51 | `base.dll` | `base.dll` | 2007.3 | Exclude | Chromium Base Utility (Common Infrastructure) |
| 52 | `bd_mojo.dll` | `bd_mojo.dll` | 1150.3 | **Keep** | Core CapCut / ByteDance Component |
| 53 | `boringssl.dll` | `boringssl.dll` | 1497.3 | Exclude | Common Third-Party Library |
| 54 | `brotlicommon.dll` | `brotlicommon.dll` | 152.8 | Exclude | System Utility / Compression Library |
| 55 | `brotlidec.dll` | `brotlidec.dll` | 63.8 | Exclude | System Utility / Compression Library |
| 56 | `brotlienc.dll` | `brotlienc.dll` | 672.3 | Exclude | System Utility / Compression Library |
| 57 | `bytebench.dll` | `bytebench.dll` | 1049.8 | **Keep** | Core CapCut / ByteDance Component |
| 58 | `bytebenchsdk.dll` | `bytebenchsdk.dll` | 930.8 | **Keep** | Core CapCut / ByteDance Component |
| 59 | `bytenn_openvinowrapper.dll` | `bytenn_openvinowrapper.dll` | 72.3 | **Keep** | Core CapCut / ByteDance Component |
| 60 | `ByteVC1_dec.dll` | `ByteVC1_dec.dll` | 925.3 | **Keep** | Core CapCut / ByteDance Component |


### Batch 4 (DLLs 61 to 80)

| Index | File Name | Relative Path | Size (KB) | Status | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 61 | `cccreator.dll` | `cccreator.dll` | 147174.8 | **Keep** | Core CapCut / ByteDance Component |
| 62 | `CefCreator.dll` | `CefCreator.dll` | 96.8 | **Keep** | Core CapCut / ByteDance Component |
| 63 | `codec_extend.dll` | `codec_extend.dll` | 70.8 | **Keep** | Core CapCut / ByteDance Component |
| 64 | `concrt140.dll` | `concrt140.dll` | 304.8 | Exclude | Microsoft C/C++ Runtime Library |
| 65 | `d3dcompiler_47.dll` | `d3dcompiler_47.dll` | 4779.8 | Exclude | GPU / Graphics Engine Library (DirectX, OpenGL, Vulkan) |
| 66 | `dav1d.dll` | `dav1d.dll` | 1006.8 | Exclude | Common Third-Party Library |
| 67 | `deviceregister_shared.dll` | `deviceregister_shared.dll` | 146.8 | **Keep** | Core CapCut / ByteDance Component |
| 68 | `EffectPlatform.dll` | `EffectPlatform.dll` | 1540.8 | **Keep** | Core CapCut / ByteDance Component |
| 69 | `ever_cloud_sdk.dll` | `ever_cloud_sdk.dll` | 8686.8 | **Keep** | Core CapCut / ByteDance Component |
| 70 | `fastcv.dll` | `fastcv.dll` | 682.8 | **Keep** | Core CapCut / ByteDance Component |
| 71 | `ffmpeg.dll` | `ffmpeg.dll` | 457.8 | Exclude | FFmpeg Multimedia Library |
| 72 | `FusionUI.dll` | `FusionUI.dll` | 2817.8 | **Keep** | Core CapCut / ByteDance Component |
| 73 | `jazz.dll` | `jazz.dll` | 1361.3 | **Keep** | Core CapCut / ByteDance Component |
| 74 | `jxl.dll` | `jxl.dll` | 3184.8 | Exclude | Common Third-Party Library |
| 75 | `jxl_cms.dll` | `jxl_cms.dll` | 155.3 | Exclude | Common Third-Party Library |
| 76 | `jxl_threads.dll` | `jxl_threads.dll` | 40.8 | Exclude | Common Third-Party Library |
| 77 | `lcms2.dll` | `lcms2.dll` | 570.3 | Exclude | Common Third-Party Library |
| 78 | `lens.dll` | `lens.dll` | 83961.8 | **Keep** | Core CapCut / ByteDance Component |
| 79 | `libiconv.dll` | `libiconv.dll` | 939.3 | Exclude | Common Third-Party Library |
| 80 | `libmp3lame-0.dll` | `libmp3lame-0.dll` | 583.45 | Exclude | Common Third-Party Library |


### Batch 5 (DLLs 81 to 100)

| Index | File Name | Relative Path | Size (KB) | Status | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 81 | `libraw.dll` | `libraw.dll` | 1101.3 | Exclude | Common Third-Party Library |
| 82 | `libvecrptor.dll` | `libvecrptor.dll` | 102.8 | **Keep** | Core CapCut / ByteDance Component |
| 83 | `libvpl.dll` | `libvpl.dll` | 470.8 | Exclude | Common Third-Party Library |
| 84 | `lynx.dll` | `lynx.dll` | 20302.8 | **Keep** | Core CapCut / ByteDance Component |
| 85 | `metasecml.dll` | `metasecml.dll` | 6288.8 | **Keep** | Core CapCut / ByteDance Component |
| 86 | `Microsoft.WindowsAppRuntime.Bootstrap.dll` | `Microsoft.WindowsAppRuntime.Bootstrap.dll` | 190.8 | Exclude | Windows OS API Set / Dependency |
| 87 | `minidump_stackwalk.dll` | `minidump_stackwalk.dll` | 2275.8 | Exclude | Common Third-Party Library |
| 88 | `mmkv.dll` | `mmkv.dll` | 194.3 | Exclude | Common Third-Party Library |
| 89 | `msvcp140.dll` | `msvcp140.dll` | 574.3 | Exclude | Microsoft C/C++ Runtime Library |
| 90 | `msvcp140_1.dll` | `msvcp140_1.dll` | 26.3 | Exclude | Microsoft C/C++ Runtime Library |
| 91 | `msvcp140_2.dll` | `msvcp140_2.dll` | 184.3 | Exclude | Microsoft C/C++ Runtime Library |
| 92 | `msvcp140_codecvt_ids.dll` | `msvcp140_codecvt_ids.dll` | 22.8 | Exclude | Microsoft C/C++ Runtime Library |
| 93 | `msvcrt.dll` | `msvcrt.dll` | 621.3 | Exclude | Microsoft C/C++ Runtime Library |
| 94 | `NetworkStateMachineSDK.dll` | `NetworkStateMachineSDK.dll` | 89.3 | **Keep** | Core CapCut / ByteDance Component |
| 95 | `nvinfer_lean.dll` | `nvinfer_lean.dll` | 59080.3 | Exclude | Machine Learning & AI Toolkit (Intel OpenVINO / NVIDIA TensorRT) |
| 96 | `nvjpeg64_12.dll` | `nvjpeg64_12.dll` | 7492.3 | Exclude | Machine Learning & AI Toolkit (Intel OpenVINO / NVIDIA TensorRT) |
| 97 | `opengl32sw.dll` | `opengl32sw.dll` | 20155.8 | Exclude | GPU / Graphics Engine Library (DirectX, OpenGL, Vulkan) |
| 98 | `openvino.dll` | `openvino.dll` | 13968.3 | Exclude | Machine Learning & AI Toolkit (Intel OpenVINO / NVIDIA TensorRT) |
| 99 | `openvino_intel_npu_plugin.dll` | `openvino_intel_npu_plugin.dll` | 2761.3 | Exclude | Machine Learning & AI Toolkit (Intel OpenVINO / NVIDIA TensorRT) |
| 100 | `openvino_ir_frontend.dll` | `openvino_ir_frontend.dll` | 426.8 | Exclude | Machine Learning & AI Toolkit (Intel OpenVINO / NVIDIA TensorRT) |


### Batch 6 (DLLs 101 to 120)

| Index | File Name | Relative Path | Size (KB) | Status | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 101 | `parfait.dll` | `parfait.dll` | 1250.3 | **Keep** | Core CapCut / ByteDance Component |
| 102 | `parfait_wer.dll` | `parfait_wer.dll` | 22.8 | **Keep** | Core CapCut / ByteDance Component |
| 103 | `pc_push.dll` | `pc_push.dll` | 23529.3 | **Keep** | Core CapCut / ByteDance Component |
| 104 | `PlatinumWebView.dll` | `PlatinumWebView.dll` | 931.3 | **Keep** | Core CapCut / ByteDance Component |
| 105 | `pthreadVC2.dll` | `pthreadVC2.dll` | 94.3 | Exclude | Common Third-Party Library |
| 106 | `Qt6Bodymovin.dll` | `Qt6Bodymovin.dll` | 226.8 | Exclude | Qt 6 Framework Library or Plugin |
| 107 | `Qt6Concurrent.dll` | `Qt6Concurrent.dll` | 34.3 | Exclude | Qt 6 Framework Library or Plugin |
| 108 | `Qt6Core.dll` | `Qt6Core.dll` | 5414.3 | Exclude | Qt 6 Framework Library or Plugin |
| 109 | `Qt6Core5Compat.dll` | `Qt6Core5Compat.dll` | 807.3 | Exclude | Qt 6 Framework Library or Plugin |
| 110 | `Qt6Gui.dll` | `Qt6Gui.dll` | 6909.3 | Exclude | Qt 6 Framework Library or Plugin |
| 111 | `Qt6LabsQmlModels.dll` | `Qt6LabsQmlModels.dll` | 173.8 | Exclude | Qt 6 Framework Library or Plugin |
| 112 | `Qt6LabsSettings.dll` | `Qt6LabsSettings.dll` | 59.3 | Exclude | Qt 6 Framework Library or Plugin |
| 113 | `Qt6Network.dll` | `Qt6Network.dll` | 1394.3 | Exclude | Qt 6 Framework Library or Plugin |
| 114 | `Qt6OpenGL.dll` | `Qt6OpenGL.dll` | 1877.3 | Exclude | Qt 6 Framework Library or Plugin |
| 115 | `Qt6Qml.dll` | `Qt6Qml.dll` | 4224.3 | Exclude | Qt 6 Framework Library or Plugin |
| 116 | `Qt6QmlLocalStorage.dll` | `Qt6QmlLocalStorage.dll` | 59.8 | Exclude | Qt 6 Framework Library or Plugin |
| 117 | `Qt6QmlModels.dll` | `Qt6QmlModels.dll` | 560.3 | Exclude | Qt 6 Framework Library or Plugin |
| 118 | `Qt6QmlWorkerScript.dll` | `Qt6QmlWorkerScript.dll` | 73.8 | Exclude | Qt 6 Framework Library or Plugin |
| 119 | `Qt6QmlXmlListModel.dll` | `Qt6QmlXmlListModel.dll` | 108.3 | Exclude | Qt 6 Framework Library or Plugin |
| 120 | `Qt6Quick.dll` | `Qt6Quick.dll` | 4780.3 | Exclude | Qt 6 Framework Library or Plugin |


### Batch 7 (DLLs 121 to 140)

| Index | File Name | Relative Path | Size (KB) | Status | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 121 | `Qt6QuickControls2.dll` | `Qt6QuickControls2.dll` | 63.3 | Exclude | Qt 6 Framework Library or Plugin |
| 122 | `Qt6QuickControls2Impl.dll` | `Qt6QuickControls2Impl.dll` | 208.8 | Exclude | Qt 6 Framework Library or Plugin |
| 123 | `Qt6QuickDialogs2.dll` | `Qt6QuickDialogs2.dll` | 116.8 | Exclude | Qt 6 Framework Library or Plugin |
| 124 | `Qt6QuickDialogs2QuickImpl.dll` | `Qt6QuickDialogs2QuickImpl.dll` | 570.3 | Exclude | Qt 6 Framework Library or Plugin |
| 125 | `Qt6QuickDialogs2Utils.dll` | `Qt6QuickDialogs2Utils.dll` | 46.3 | Exclude | Qt 6 Framework Library or Plugin |
| 126 | `Qt6QuickLayouts.dll` | `Qt6QuickLayouts.dll` | 155.8 | Exclude | Qt 6 Framework Library or Plugin |
| 127 | `Qt6QuickParticles.dll` | `Qt6QuickParticles.dll` | 503.3 | Exclude | Qt 6 Framework Library or Plugin |
| 128 | `Qt6QuickShapes.dll` | `Qt6QuickShapes.dll` | 199.3 | Exclude | Qt 6 Framework Library or Plugin |
| 129 | `Qt6QuickTemplates2.dll` | `Qt6QuickTemplates2.dll` | 1532.8 | Exclude | Qt 6 Framework Library or Plugin |
| 130 | `Qt6Sql.dll` | `Qt6Sql.dll` | 267.3 | Exclude | Qt 6 Framework Library or Plugin |
| 131 | `Qt6Svg.dll` | `Qt6Svg.dll` | 350.8 | Exclude | Qt 6 Framework Library or Plugin |
| 132 | `Qt6Widgets.dll` | `Qt6Widgets.dll` | 5795.8 | Exclude | Qt 6 Framework Library or Plugin |
| 133 | `res_pool.dll` | `res_pool.dll` | 7933.3 | **Keep** | Core CapCut / ByteDance Component |
| 134 | `Settings.dll` | `Settings.dll` | 331.3 | **Keep** | Core CapCut / ByteDance Component |
| 135 | `speechsdk.dll` | `speechsdk.dll` | 7601.3 | **Keep** | Core CapCut / ByteDance Component |
| 136 | `sscronet.dll` | `sscronet.dll` | 9264.3 | **Keep** | Core CapCut / ByteDance Component |
| 137 | `SvtAv1Enc.dll` | `SvtAv1Enc.dll` | 7265.8 | Exclude | FFmpeg Multimedia Library |
| 138 | `swresample-5.dll` | `swresample-5.dll` | 195.3 | Exclude | FFmpeg Multimedia Library |
| 139 | `swscale-8.dll` | `swscale-8.dll` | 833.8 | Exclude | FFmpeg Multimedia Library |
| 140 | `tbb12.dll` | `tbb12.dll` | 188.8 | Exclude | Common Third-Party Library |


### Batch 8 (DLLs 141 to 160)

| Index | File Name | Relative Path | Size (KB) | Status | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 141 | `Tracking.dll` | `Tracking.dll` | 1624.3 | **Keep** | Core CapCut / ByteDance Component |
| 142 | `ttheif_dec.dll` | `ttheif_dec.dll` | 1277.3 | **Keep** | Core CapCut / ByteDance Component |
| 143 | `TTNetDownloaderCrossPlatform.dll` | `TTNetDownloaderCrossPlatform.dll` | 322.3 | **Keep** | Core CapCut / ByteDance Component |
| 144 | `TTPGeckoCppSDK.dll` | `TTPGeckoCppSDK.dll` | 413.8 | **Keep** | Core CapCut / ByteDance Component |
| 145 | `ttwinrt.dll` | `ttwinrt.dll` | 82.8 | **Keep** | Core CapCut / ByteDance Component |
| 146 | `tt_c2pa_sdk.dll` | `tt_c2pa_sdk.dll` | 7734.3 | **Keep** | Core CapCut / ByteDance Component |
| 147 | `ucrtbase.dll` | `ucrtbase.dll` | 1095.8 | Exclude | Microsoft C/C++ Runtime Library |
| 148 | `UETSDKWrapper.dll` | `UETSDKWrapper.dll` | 226.8 | **Keep** | Core CapCut / ByteDance Component |
| 149 | `uploader.dll` | `uploader.dll` | 1539.8 | **Keep** | Core CapCut / ByteDance Component |
| 150 | `vcomp140.dll` | `vcomp140.dll` | 179.8 | Exclude | Microsoft C/C++ Runtime Library |
| 151 | `vcruntime140.dll` | `vcruntime140.dll` | 97.8 | Exclude | Microsoft C/C++ Runtime Library |
| 152 | `vcruntime140_1.dll` | `vcruntime140_1.dll` | 39.3 | Exclude | Microsoft C/C++ Runtime Library |
| 153 | `VEConfig.dll` | `VEConfig.dll` | 272.8 | **Keep** | Core CapCut / ByteDance Component |
| 154 | `VECreator.dll` | `VECreator.dll` | 390819.3 | **Keep** | Core CapCut / ByteDance Component |
| 155 | `VECreator.dll_Off.dll` | `VECreator.dll_Off.dll` | 390819.3 | **Keep** | Core CapCut / ByteDance Component |
| 156 | `VECreator.dll_On.dll` | `VECreator.dll_On.dll` | 390819.3 | **Keep** | Core CapCut / ByteDance Component |
| 157 | `VEExceptMonitor.dll` | `VEExceptMonitor.dll` | 238.8 | **Keep** | Core CapCut / ByteDance Component |
| 158 | `VESafeGuard.dll` | `VESafeGuard.dll` | 385.8 | **Keep** | Core CapCut / ByteDance Component |
| 159 | `videoeditor.dll` | `videoeditor.dll` | 50712.8 | **Keep** | Core CapCut / ByteDance Component |
| 160 | `zlib.dll` | `zlib.dll` | 93.8 | Exclude | System Utility / Compression Library |


### Batch 9 (DLLs 161 to 180)

| Index | File Name | Relative Path | Size (KB) | Status | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 161 | `chrome_elf.dll` | `cef\chrome_elf.dll` | 1453.8 | Exclude | Chromium Embedded Framework (CEF) |
| 162 | `d3dcompiler_47.dll` | `cef\d3dcompiler_47.dll` | 4803.8 | Exclude | GPU / Graphics Engine Library (DirectX, OpenGL, Vulkan) |
| 163 | `dxcompiler.dll` | `cef\dxcompiler.dll` | 21362.3 | Exclude | GPU / Graphics Engine Library (DirectX, OpenGL, Vulkan) |
| 164 | `dxil.dll` | `cef\dxil.dll` | 1475.3 | Exclude | GPU / Graphics Engine Library (DirectX, OpenGL, Vulkan) |
| 165 | `libcef.dll` | `cef\libcef.dll` | 212251.3 | Exclude | Chromium Embedded Framework (CEF) |
| 166 | `libEGL.dll` | `cef\libEGL.dll` | 474.8 | Exclude | GPU / Graphics Engine Library (DirectX, OpenGL, Vulkan) |
| 167 | `libGLESv2.dll` | `cef\libGLESv2.dll` | 7469.3 | Exclude | GPU / Graphics Engine Library (DirectX, OpenGL, Vulkan) |
| 168 | `vk_swiftshader.dll` | `cef\vk_swiftshader.dll` | 5068.8 | Exclude | GPU / Graphics Engine Library (DirectX, OpenGL, Vulkan) |
| 169 | `vulkan-1.dll` | `cef\vulkan-1.dll` | 935.3 | Exclude | GPU / Graphics Engine Library (DirectX, OpenGL, Vulkan) |
| 170 | `qsvgicon.dll` | `plugins\iconengines\qsvgicon.dll` | 60.3 | Exclude | Qt 6 Framework Library or Plugin |
| 171 | `qgif.dll` | `plugins\imageformats\qgif.dll` | 47.3 | Exclude | Qt 6 Framework Library or Plugin |
| 172 | `qicns.dll` | `plugins\imageformats\qicns.dll` | 54.3 | Exclude | Qt 6 Framework Library or Plugin |
| 173 | `qico.dll` | `plugins\imageformats\qico.dll` | 45.8 | Exclude | Qt 6 Framework Library or Plugin |
| 174 | `qjpeg.dll` | `plugins\imageformats\qjpeg.dll` | 445.8 | Exclude | Qt 6 Framework Library or Plugin |
| 175 | `qsvg.dll` | `plugins\imageformats\qsvg.dll` | 39.8 | Exclude | Qt 6 Framework Library or Plugin |
| 176 | `qtga.dll` | `plugins\imageformats\qtga.dll` | 37.3 | Exclude | Qt 6 Framework Library or Plugin |
| 177 | `qtiff.dll` | `plugins\imageformats\qtiff.dll` | 401.3 | Exclude | Qt 6 Framework Library or Plugin |
| 178 | `qwbmp.dll` | `plugins\imageformats\qwbmp.dll` | 36.3 | Exclude | Qt 6 Framework Library or Plugin |
| 179 | `qwebp.dll` | `plugins\imageformats\qwebp.dll` | 510.8 | Exclude | Qt 6 Framework Library or Plugin |
| 180 | `qnetworklistmanager.dll` | `plugins\networkinformation\qnetworklistmanager.dll` | 42.3 | Exclude | Qt 6 Framework Library or Plugin |


### Batch 10 (DLLs 181 to 200)

| Index | File Name | Relative Path | Size (KB) | Status | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 181 | `qwindows.dll` | `plugins\platforms\qwindows.dll` | 761.3 | Exclude | Qt 6 Framework Library or Plugin |
| 182 | `qmldbg_debugger.dll` | `plugins\qmltooling\qmldbg_debugger.dll` | 194.8 | Exclude | Qt 6 Framework Library or Plugin |
| 183 | `qmldbg_inspector.dll` | `plugins\qmltooling\qmldbg_inspector.dll` | 93.8 | Exclude | Qt 6 Framework Library or Plugin |
| 184 | `qmldbg_local.dll` | `plugins\qmltooling\qmldbg_local.dll` | 39.3 | Exclude | Qt 6 Framework Library or Plugin |
| 185 | `qmldbg_messages.dll` | `plugins\qmltooling\qmldbg_messages.dll` | 35.3 | Exclude | Qt 6 Framework Library or Plugin |
| 186 | `qmldbg_native.dll` | `plugins\qmltooling\qmldbg_native.dll` | 48.3 | Exclude | Qt 6 Framework Library or Plugin |
| 187 | `qmldbg_nativedebugger.dll` | `plugins\qmltooling\qmldbg_nativedebugger.dll` | 71.8 | Exclude | Qt 6 Framework Library or Plugin |
| 188 | `qmldbg_preview.dll` | `plugins\qmltooling\qmldbg_preview.dll` | 176.8 | Exclude | Qt 6 Framework Library or Plugin |
| 189 | `qmldbg_profiler.dll` | `plugins\qmltooling\qmldbg_profiler.dll` | 110.8 | Exclude | Qt 6 Framework Library or Plugin |
| 190 | `qmldbg_quickprofiler.dll` | `plugins\qmltooling\qmldbg_quickprofiler.dll` | 43.3 | Exclude | Qt 6 Framework Library or Plugin |
| 191 | `qmldbg_server.dll` | `plugins\qmltooling\qmldbg_server.dll` | 96.3 | Exclude | Qt 6 Framework Library or Plugin |
| 192 | `qmldbg_tcp.dll` | `plugins\qmltooling\qmldbg_tcp.dll` | 35.8 | Exclude | Qt 6 Framework Library or Plugin |
| 193 | `qsqlite.dll` | `plugins\sqldrivers\qsqlite.dll` | 1490.8 | Exclude | Qt 6 Framework Library or Plugin |
| 194 | `qsqlodbc.dll` | `plugins\sqldrivers\qsqlodbc.dll` | 115.3 | Exclude | Qt 6 Framework Library or Plugin |
| 195 | `qwindowsvistastyle.dll` | `plugins\styles\qwindowsvistastyle.dll` | 147.8 | Exclude | Qt 6 Framework Library or Plugin |
| 196 | `qcertonlybackend.dll` | `plugins\tls\qcertonlybackend.dll` | 96.3 | Exclude | Qt 6 Framework Library or Plugin |
| 197 | `qopensslbackend.dll` | `plugins\tls\qopensslbackend.dll` | 274.8 | Exclude | Qt 6 Framework Library or Plugin |
| 198 | `qschannelbackend.dll` | `plugins\tls\qschannelbackend.dll` | 211.3 | Exclude | Qt 6 Framework Library or Plugin |
| 199 | `lottieqtplugin.dll` | `Qt\labs\lottieqt\lottieqtplugin.dll` | 117.3 | Exclude | Qt 6 Framework Library or Plugin |
| 200 | `qtlabsplatformplugin.dll` | `Qt\labs\platform\qtlabsplatformplugin.dll` | 278.8 | Exclude | Qt 6 Framework Library or Plugin |


### Batch 11 (DLLs 201 to 220)

| Index | File Name | Relative Path | Size (KB) | Status | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 201 | `labsmodelsplugin.dll` | `Qt\labs\qmlmodels\labsmodelsplugin.dll` | 29.8 | Exclude | Qt 6 Framework Library or Plugin |
| 202 | `qmlsettingsplugin.dll` | `Qt\labs\settings\qmlsettingsplugin.dll` | 29.8 | Exclude | Qt 6 Framework Library or Plugin |
| 203 | `qtgraphicaleffectsplugin.dll` | `Qt5Compat\GraphicalEffects\qtgraphicaleffectsplugin.dll` | 298.8 | Exclude | Qt 6 Framework Library or Plugin |
| 204 | `qtgraphicaleffectsprivateplugin.dll` | `Qt5Compat\GraphicalEffects\private\qtgraphicaleffectsprivateplugin.dll` | 84.3 | Exclude | Qt 6 Framework Library or Plugin |
| 205 | `qmlplugin.dll` | `QtQml\qmlplugin.dll` | 29.8 | Exclude | Qt 6 Framework Library or Plugin |
| 206 | `modelsplugin.dll` | `QtQml\Models\modelsplugin.dll` | 29.8 | Exclude | Qt 6 Framework Library or Plugin |
| 207 | `workerscriptplugin.dll` | `QtQml\WorkerScript\workerscriptplugin.dll` | 29.8 | Exclude | Qt 6 Framework Library or Plugin |
| 208 | `qmlxmllistmodelplugin.dll` | `QtQml\XmlListModel\qmlxmllistmodelplugin.dll` | 29.8 | Exclude | Qt 6 Framework Library or Plugin |
| 209 | `qtquick2plugin.dll` | `QtQuick\qtquick2plugin.dll` | 29.8 | Exclude | Qt 6 Framework Library or Plugin |
| 210 | `qtquickcontrols2plugin.dll` | `QtQuick\Controls\qtquickcontrols2plugin.dll` | 35.3 | Exclude | Qt 6 Framework Library or Plugin |
| 211 | `qtquickcontrols2basicstyleplugin.dll` | `QtQuick\Controls\Basic\qtquickcontrols2basicstyleplugin.dll` | 512.8 | Exclude | Qt 6 Framework Library or Plugin |
| 212 | `qtquickcontrols2basicstyleimplplugin.dll` | `QtQuick\Controls\Basic\impl\qtquickcontrols2basicstyleimplplugin.dll` | 65.8 | Exclude | Qt 6 Framework Library or Plugin |
| 213 | `qtquickcontrols2fusionstyleplugin.dll` | `QtQuick\Controls\Fusion\qtquickcontrols2fusionstyleplugin.dll` | 486.3 | Exclude | Qt 6 Framework Library or Plugin |
| 214 | `qtquickcontrols2fusionstyleimplplugin.dll` | `QtQuick\Controls\Fusion\impl\qtquickcontrols2fusionstyleimplplugin.dll` | 118.3 | Exclude | Qt 6 Framework Library or Plugin |
| 215 | `qtquickcontrols2imaginestyleplugin.dll` | `QtQuick\Controls\Imagine\qtquickcontrols2imaginestyleplugin.dll` | 1484.8 | Exclude | Qt 6 Framework Library or Plugin |
| 216 | `qtquickcontrols2imaginestyleimplplugin.dll` | `QtQuick\Controls\Imagine\impl\qtquickcontrols2imaginestyleimplplugin.dll` | 135.3 | Exclude | Qt 6 Framework Library or Plugin |
| 217 | `qtquickcontrols2implplugin.dll` | `QtQuick\Controls\impl\qtquickcontrols2implplugin.dll` | 30.3 | Exclude | Qt 6 Framework Library or Plugin |
| 218 | `qtquickcontrols2materialstyleplugin.dll` | `QtQuick\Controls\Material\qtquickcontrols2materialstyleplugin.dll` | 590.8 | Exclude | Qt 6 Framework Library or Plugin |
| 219 | `qtquickcontrols2materialstyleimplplugin.dll` | `QtQuick\Controls\Material\impl\qtquickcontrols2materialstyleimplplugin.dll` | 149.8 | Exclude | Qt 6 Framework Library or Plugin |
| 220 | `qtquickcontrols2universalstyleplugin.dll` | `QtQuick\Controls\Universal\qtquickcontrols2universalstyleplugin.dll` | 518.8 | Exclude | Qt 6 Framework Library or Plugin |


### Batch 12 (DLLs 221 to 235)

| Index | File Name | Relative Path | Size (KB) | Status | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 221 | `qtquickcontrols2universalstyleimplplugin.dll` | `QtQuick\Controls\Universal\impl\qtquickcontrols2universalstyleimplplugin.dll` | 94.3 | Exclude | Qt 6 Framework Library or Plugin |
| 222 | `qtquickcontrols2windowsstyleplugin.dll` | `QtQuick\Controls\Windows\qtquickcontrols2windowsstyleplugin.dll` | 138.3 | Exclude | Qt 6 Framework Library or Plugin |
| 223 | `qtquickdialogsplugin.dll` | `QtQuick\Dialogs\qtquickdialogsplugin.dll` | 29.8 | Exclude | Qt 6 Framework Library or Plugin |
| 224 | `qtquickdialogs2quickimplplugin.dll` | `QtQuick\Dialogs\quickimpl\qtquickdialogs2quickimplplugin.dll` | 30.3 | Exclude | Qt 6 Framework Library or Plugin |
| 225 | `qquicklayoutsplugin.dll` | `QtQuick\Layouts\qquicklayoutsplugin.dll` | 29.8 | Exclude | Qt 6 Framework Library or Plugin |
| 226 | `qmllocalstorageplugin.dll` | `QtQuick\LocalStorage\qmllocalstorageplugin.dll` | 29.8 | Exclude | Qt 6 Framework Library or Plugin |
| 227 | `qtquickcontrols2nativestyleplugin.dll` | `QtQuick\NativeStyle\qtquickcontrols2nativestyleplugin.dll` | 499.3 | Exclude | Qt 6 Framework Library or Plugin |
| 228 | `particlesplugin.dll` | `QtQuick\Particles\particlesplugin.dll` | 29.8 | Exclude | Qt 6 Framework Library or Plugin |
| 229 | `qmlshapesplugin.dll` | `QtQuick\Shapes\qmlshapesplugin.dll` | 29.8 | Exclude | Qt 6 Framework Library or Plugin |
| 230 | `qtquicktemplates2plugin.dll` | `QtQuick\Templates\qtquicktemplates2plugin.dll` | 30.8 | Exclude | Qt 6 Framework Library or Plugin |
| 231 | `quicktoolingplugin.dll` | `QtQuick\tooling\quicktoolingplugin.dll` | 67.3 | Exclude | Qt 6 Framework Library or Plugin |
| 232 | `quickwindowplugin.dll` | `QtQuick\Window\quickwindowplugin.dll` | 30.8 | Exclude | Qt 6 Framework Library or Plugin |
| 233 | `CapCutShellExtX64.dll` | `Service\CapCutShellExtX64.dll` | 1372.8 | **Keep** | Core CapCut / ByteDance Component |
| 234 | `libEGL.dll` | `VEAngle\libEGL.dll` | 214.3 | Exclude | GPU / Graphics Engine Library (DirectX, OpenGL, Vulkan) |
| 235 | `libGLESv2.dll` | `VEAngle\libGLESv2.dll` | 5532.8 | Exclude | GPU / Graphics Engine Library (DirectX, OpenGL, Vulkan) |


---

## Final Filtered Core CapCut / ByteDance DLLs

The following table contains only the core CapCut and ByteDance engine/SDK/framework files:

| No. | File Name | Relative Path | Size (KB) | Description / Functionality |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `audioeffect.dll` | `audioeffect.dll` | 13557.3 | ByteDance audio processing and digital signal processing (DSP) effect module. |
| 2 | `bd_mojo.dll` | `bd_mojo.dll` | 1150.3 | ByteDance customized Mojo IPC (Inter-Process Communication) framework. |
| 3 | `bytebench.dll` | `bytebench.dll` | 1049.8 | ByteDance hardware benchmarking and device capability estimation engine. |
| 4 | `bytebenchsdk.dll` | `bytebenchsdk.dll` | 930.8 | ByteDance benchmark software development kit. |
| 5 | `bytenn_openvinowrapper.dll` | `bytenn_openvinowrapper.dll` | 72.3 | ByteNN (ByteDance Neural Network) wrapper module supporting OpenVINO acceleration. |
| 6 | `ByteVC1_dec.dll` | `ByteVC1_dec.dll` | 925.3 | ByteDance proprietary high-performance H.265/HEVC decoder library. |
| 7 | `cccreator.dll` | `cccreator.dll` | 147174.8 | CapCut Creator core publishing / template generation engine module (very large core binary). |
| 8 | `CefCreator.dll` | `CefCreator.dll` | 96.8 | ByteDance custom creator/helper module for Chromium Embedded Framework (CEF) instantiation. |
| 9 | `codec_extend.dll` | `codec_extend.dll` | 70.8 | Extended multimedia codec engine integration helper for video editor. |
| 10 | `deviceregister_shared.dll` | `deviceregister_shared.dll` | 146.8 | ByteDance shared hardware fingerprinting and device registration SDK. |
| 11 | `EffectPlatform.dll` | `EffectPlatform.dll` | 1540.8 | ByteDance Effect Platform SDK (powers face filters, stickers, transition effects, AR). |
| 12 | `ever_cloud_sdk.dll` | `ever_cloud_sdk.dll` | 8686.8 | ByteDance 'Ever Cloud' core cloud storage, sync, and asset delivery SDK. |
| 13 | `fastcv.dll` | `fastcv.dll` | 682.8 | Qualcomm FastCV computer vision library custom interface or ByteDance core vision SDK. |
| 14 | `FusionUI.dll` | `FusionUI.dll` | 2817.8 | ByteDance proprietary Fusion UI cross-platform render engine layer. |
| 15 | `jazz.dll` | `jazz.dll` | 1361.3 | ByteDance Jazz engine/player framework (multimedia playback orchestration). |
| 16 | `lens.dll` | `lens.dll` | 83961.8 | ByteDance Lens imaging algorithm library (AI video enhancement, denoising, upscaling). |
| 17 | `libvecrptor.dll` | `libvecrptor.dll` | 102.8 | ByteDance Video Editor Cryptor (VE Cryptor) for asset security and DRM management. |
| 18 | `lynx.dll` | `lynx.dll` | 20302.8 | ByteDance Lynx cross-platform lightweight UI framework (high-performance rendering engine). |
| 19 | `metasecml.dll` | `metasecml.dll` | 6288.8 | ByteDance MetaSec machine learning security scanner / anti-tampering engine. |
| 20 | `NetworkStateMachineSDK.dll` | `NetworkStateMachineSDK.dll` | 89.3 | ByteDance Network State Machine SDK (resilient connection and protocol manager). |
| 21 | `parfait.dll` | `parfait.dll` | 1250.3 | ByteDance Parfait static analysis / performance telemetry telemetry collector. |
| 22 | `parfait_wer.dll` | `parfait_wer.dll` | 22.8 | ByteDance Parfait telemetry integration for Windows Error Reporting (WER). |
| 23 | `pc_push.dll` | `pc_push.dll` | 23529.3 | ByteDance PC Push notification client service. |
| 24 | `PlatinumWebView.dll` | `PlatinumWebView.dll` | 931.3 | ByteDance Platinum WebView component (custom bridge between CEF and C++ code). |
| 25 | `res_pool.dll` | `res_pool.dll` | 7933.3 | ByteDance resource pooling and asset preloading engine. |
| 26 | `Settings.dll` | `Settings.dll` | 331.3 | CapCut application settings manager and local configurations module. |
| 27 | `speechsdk.dll` | `speechsdk.dll` | 7601.3 | ByteDance Speech AI engine (powers Text-to-Speech (TTS), speech recognition, auto-captions). |
| 28 | `sscronet.dll` | `sscronet.dll` | 9264.3 | ByteDance Cronet (Chromium Network) fork, optimized for mobile/desktop services. |
| 29 | `Tracking.dll` | `Tracking.dll` | 1624.3 | ByteDance analytics event tracking SDK (telemetry and user actions). |
| 30 | `ttheif_dec.dll` | `ttheif_dec.dll` | 1277.3 | ByteDance High Efficiency Image File Format (HEIF) decoder engine. |
| 31 | `TTNetDownloaderCrossPlatform.dll` | `TTNetDownloaderCrossPlatform.dll` | 322.3 | ByteDance TTNet cross-platform download manager. |
| 32 | `TTPGeckoCppSDK.dll` | `TTPGeckoCppSDK.dll` | 413.8 | ByteDance Gecko C++ SDK (local asset caching, package manager, and offline template updates). |
| 33 | `ttwinrt.dll` | `ttwinrt.dll` | 82.8 | ByteDance Toutiao WinRT platform adaptation helper library. |
| 34 | `tt_c2pa_sdk.dll` | `tt_c2pa_sdk.dll` | 7734.3 | ByteDance C2PA (Content Provenance and Authenticity) compliance metadata SDK. |
| 35 | `UETSDKWrapper.dll` | `UETSDKWrapper.dll` | 226.8 | ByteDance User Experience Tracking (UET) engine wrapper SDK. |
| 36 | `uploader.dll` | `uploader.dll` | 1539.8 | ByteDance client uploader SDK (draft sync, video publishing to TikTok/CapCut Cloud). |
| 37 | `VEConfig.dll` | `VEConfig.dll` | 272.8 | Video Editor Engine configurations management module. |
| 38 | `VECreator.dll` | `VECreator.dll` | 390819.3 | Video Editor Creator engine (main editing timeline compilation and rendering DLL). |
| 39 | `VECreator.dll_Off.dll` | `VECreator.dll_Off.dll` | 390819.3 | Video Editor Creator variant engine (Offline or non-accelerated fallback). |
| 40 | `VECreator.dll_On.dll` | `VECreator.dll_On.dll` | 390819.3 | Video Editor Creator variant engine (Online or hardware-accelerated configuration). |
| 41 | `VEExceptMonitor.dll` | `VEExceptMonitor.dll` | 238.8 | Video Editor Exception Monitor (real-time error and crash logger). |
| 42 | `VESafeGuard.dll` | `VESafeGuard.dll` | 385.8 | Video Editor Safeguard security engine (integrity checking, anti-reverse engineering). |
| 43 | `videoeditor.dll` | `videoeditor.dll` | 50712.8 | ByteDance core video editing workspace and asset database coordinator. |
| 44 | `CapCutShellExtX64.dll` | `Service\CapCutShellExtX64.dll` | 1372.8 | CapCut Windows File Explorer extension (shell integration for context menus and thumbnails). |
