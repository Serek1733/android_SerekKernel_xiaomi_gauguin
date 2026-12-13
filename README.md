# SerekKernel for Xiaomi gauguin

A custom Linux 4.19.325 kernel for LineageOS 24 (Android 17), based on WeienKernel.

**Devices:** Mi 10T Lite, Redmi Note 9 Pro 5G, Mi 10i (tested on the Mi 10T Lite)

## Features
| Feature | What it does |
|---|---|
| BakaSU | Root access built into the kernel |
| SuSFS | Helps hide root from apps |
| NoMount | Module file changes without visible mounts |
| Re-Kernel | Support for app freezer tools |
| DroidSpaces | Linux containers on your phone |

KVM is disabled.

## Install
1. Unlock your bootloader and save the `boot.img` from your exact ROM build.
2. Download the ZIP from [Releases](../../releases).
3. In LineageOS recovery, choose **Apply update > Apply from ADB**.
4. Run `adb sideload <zip name>` and accept the signature warning.
5. Install the BakaSU manager.

**Bootloop?** Run `fastboot flash boot boot.img`.

## Screenshots
<img width="1080" height="2400" alt="Screenshot_20261213-151850_BakaSU" src="https://github.com/user-attachments/assets/42c241ff-32ac-49db-80ea-4e1eec6b0ef3" />


<img width="1080" height="2400" alt="Screenshot_20261213-151856_Trebuchet" src="https://github.com/user-attachments/assets/40103d8b-48cc-4e86-b0ec-115148e9cab0" />


## Credits
- Kernel / Workflow: [@liuweien339-sys](https://github.com/liuweien339-sys)
- DroidSpaces: [@ravindu644](https://github.com/ravindu644)
- NoMount: [@maxsteeel](https://github.com/maxsteeel)
- Re-Kernel: [@Sakion-Team](https://github.com/Sakion-Team)
- NonGKI_Kernel_Build_2nd: [@JackA1ltman](https://github.com/JackA1ltman)
- BakaSU: [Baka-SU](https://github.com/Baka-SU/BakaSU)
- SuSFS: [simonpunk](https://gitlab.com/simonpunk/susfs4ksu)
- Base kernel: [LineageOS](https://github.com/LineageOS/android_kernel_xiaomi_gauguin)
- AnyKernel3: [osm0sis](https://github.com/osm0sis/AnyKernel3)

## Warning
Flash at your own risk. ROM updates replace the kernel.
