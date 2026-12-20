> `Changelog:`
> - All significant changes to this project will be documented here.
---

> [8.0.0]
>
> - Added author verification in `verify_module_id` in `verify.sh` to detect forked or re-authored copies of the module.
> - Added `FinaSU`, `Aster`, `BakaSU` and `WeaveMask` detection in `detect_root_all` in `customize.sh`.
> - Added detection of spoofed KernelSU variants through the installed app label in `detect_root_all` in `customize.sh`.
> - Added `SukiSU Nova` detection in `detect_root_all` in `customize.sh`.
> - Added a validity check of the Android SDK version in `device_info` in `customize.sh`.
> - Added Android 18 (SDK 38) codename in `device_info` in `customize.sh`.
> - Added `AUDIO` properties for gapless playback, low-latency audio, bass enhancement, recording quality, multi-app recording, power-saving offload playback, HDMI audio, call audio and audio decoding in `service.sh`.
> - Added a check in `post-fs-data.sh` and `service.sh` that a property already exists on the device and has the same value type before it is changed.
> - Added a read-back check after every property change in `post-fs-data.sh` and `service.sh`.
> - Added `apply.log` in `post-fs-data.sh` and `service.sh` to record every property that is set, kept, skipped or failed.
> - Added `orig.prop` in `post-fs-data.sh` and `service.sh` to back up the original value of every changed property.
> - Added `Dolby/dolby.conf` to configure Dolby settings from a config file in `service.sh`, applied only to existing settings of the active profile and skipped on devices without Dolby.
> - Added `Dolby/presets.conf` with bass EQ presets that `service.sh` adds to the preset list of the Dolby app, creating the preset file when the app has none, existing names are kept and devices with a different EQ scale or without Dolby are skipped.
> - Added a stronger stop of the Dolby app around file writes, because system apps such as Dolby are restarted by the system and ignore a normal stop.
> - Added restoration of the original Dolby settings in `uninstall.sh`, and removal of any setting and Dolby preset the module added, run in the background after boot completes.
> - Added `detect_app` in `customize.sh` to write `Dolby/dolby.conf` and `Dolby/presets.conf` during installation, only on devices with Dolby.
> - Added a restart of the audio HAL together with `audioserver` in `service.sh` after the Dolby settings are applied, only when a property value was changed.
> - Changed `detect_root_all` in `customize.sh` to detect root managers from a package list instead of chained conditions.
> - Changed the order of root detection in `detect_root_all` in `customize.sh` to APatch → KernelSU → Magisk.
> - Changed the APatch output in `detect_root_all` in `customize.sh` to include the manager version and the APatch version code.
> - Changed the KernelPatch version fetch in `detect_root_all` in `customize.sh` to use a 5 second timeout and to verify the HTTPS certificate.
> - Changed the `KernelSU Next` label in `detect_root_all` in `customize.sh` to `KernelSU-Next`.
> - Changed unrecognized KernelSU variants in `detect_root_all` in `customize.sh` to be reported as `KernelSU Spoofed`.
> - Changed the Android line in `device_info` in `customize.sh` to be shown through `ui_print`.
> - Changed property application in `post-fs-data.sh` and `service.sh` to override only keys that already exist on the device instead of creating them.
> - Changed all property changes in `service.sh`, including `persist.*`, to be applied in memory only with `resetprop -n`.
> - Changed the audio services restarted in `service.sh` from `audioserver` and `mediaserver` to the running audio HAL and `audioserver`.
> - Changed the hash algorithm order in `extract` in `verify.sh` so that `md5` is checked last instead of first.
> - Changed the features list in `README.md` to describe the benefits of what the module applies.
> - Changed the module description in `module.prop` and `README.md`.
> - Changed the banner image in `README.md`.
> - Removed 153 audio properties without a verified reader from `post-fs-data.sh` and `service.sh`.
> - Removed the `system.prop` fallback from `post-fs-data.sh` and `service.sh`.
> - Removed deletion of applied properties, the stop of `audioserver` and `mediaserver`, cache, log and temporary file cleanup, `fstrim`, `sync` and `rm -rf` of the module folder from `uninstall.sh`.
> - Removed detection of the alternate `KernelSU Next` package in `detect_root_all` in `customize.sh`.
> - Removed the RAM output from `device_info` in `customize.sh`.
> - Removed the Android 12L (SDK 32) codename from `device_info` in `customize.sh`.
> - Removed `ReSukiSU` and `SukiSU Ultra` detection from `detect_root_all` in `customize.sh`.
> - Removed `Wild KSU` and `Wild KSU Spoofed` detection from `detect_root_all` in `customize.sh`.
> - Removed `SKIPUNZIP` and `DEBUG` from `customize.sh`.
> - Removed `zip` path cleaning from `extract` in `verify.sh`.
---

> [7.0.0]
>
> - Added `set_donate_link` in `customize.sh` to add a timezone-based donation link to `module.prop` during installation.
> - Added `ReSukiSU` and `ReSukiSU Spoofed` detection in `detect_root_all` in `customize.sh`.
> - Added the app version of the detected root manager in `detect_root_all` in `customize.sh`.
> - Added Android 17 (SDK 37) codename in `device_info` in `customize.sh`.
> - Added deletion of every property applied by the module in `uninstall.sh` instead of restoring them from a backup.
> - Added `fstrim` across available partitions in `uninstall.sh`.
> - Added a `system.prop` fallback in `post-fs-data.sh` and `service.sh` for properties that do not exist on the device, so they are still applied at boot.
> - Added extra `AUDIO` properties for more efficient sound enhancement.
> - Changed the license from GNU General Public License v3 to Apache License 2.0.
> - Changed the module description in `module.prop` and `README.md` to be more professional.
> - Changed the banner image and the structure of `README.md` for a better impression, including a new features list and download links.
> - Changed the time, module name and version, device, RAM, Android and kernel output in `customize.sh` into a single `device_info` function.
> - Changed RAM total and available labeling in `device_info` in `customize.sh` to use size tiers, and available RAM now reads from `MemAvailable`.
> - Changed Android codename labels in `customize.sh` from round brackets to square brackets.
> - Changed the root manager output in `customize.sh` to the `Name | Version` format.
> - Changed the order of root detection in `detect_root_all` in `customize.sh` to KernelSU → Magisk → APatch.
> - Changed `post-fs-data.sh` and `service.sh` to use one universal property list for every chipset instead of separate MediaTek and Qualcomm lists.
> - Changed the audio service restart delay in `service.sh`.
> - Removed the chipset-specific property lists and the backup and restore of original properties from `post-fs-data.sh`, `service.sh` and `uninstall.sh`.
> - Removed the `[NEXT]` tag and random emoji author branding written to `module.prop` by `service.sh`.
> - Removed the fallback `MODPATH` and `TMPDIR` declarations, the separate `display_current_time` and `check_android_version` functions (now part of `device_info`), and the `.vunzip` directory creation from `customize.sh`.
> - Removed the `TMPDIR` default and the trap-based cleanup from `verify.sh`.
> - Removed the `clear` command and the completion messages from `uninstall.sh`.
---

> [6.6.6]
>
> - Added `ro.audio.hifi` to enable Hi-Fi (High Fidelity) audio mode.
> - Added `ro.audio.volume.music` to set the maximum default volume for music/media to 100%.
> - Added `ro.config.audio.speaker_boost` to enable boost for internal speakers.
> - Added `ro.config.hifi_enhance_support` to enable Hi-Fi quality enhancement support.
> - Added `ro.config.hw_music_lp` and `ro.config.music_lp_vol` to disable low-power mode and the low volume setting for music playback.
> - Added `ro.config.media_vol_default` to set the default media volume to the maximum value `(255)`.
> - Added `md5` to the hash algorithms checked by `extract` in `verify.sh`.
> - Added the module name and version output in `customize.sh`.
> - Added `MamboSU`, `Kitsune Mask`, and `FolkPatch` detection in `detect_root_all` in `customize.sh`.
> - Added the `[NEXT]` version tag in `service.sh`.
> - Added Android 12L (SDK 32) codename in `customize.sh`.
> - Changed `detect_root_all` in `customize.sh` to detect root managers from the installed package with a single `case` match.
> - Changed the detection of spoofed KernelSU variants in `customize.sh` to also read the version of installed apps.
> - Changed `ksud` lookup in `customize.sh` to check the known install paths before falling back to `ksud` in `PATH`.
> - Changed the root manager output in `customize.sh` by removing the check mark.
> - Changed `FILES` handling and the `uninstall.sh` permission step in `customize.sh`.
> - Changed `ro.vendor.audio.speaker.stereo` order in `post-fs-data.sh`.
> - Changed the author and version tag handling in `service.sh`.
> - For `MTK` chipset users, it is still the same as the previous version, there are no changes.
---

> [6.0.0]
>
> - Added unified root detection function `detect_root_all()` that replaces the previous separate functions for Magisk, APatch, and KernelSU variants.
> - Added detection of `Wild KSU` and `KowSU` in `detect_root_all` in `customize.sh`.
> - Added detection of spoofed KernelSU variants (`Wild KSU Spoofed`, `KernelSU Next Spoofed`, `KernelSU Spoofed`) in `detect_root_all` in `customize.sh`.
> - Added chipset detection (MediaTek vs Qualcomm) in both `post-fs-data.sh` and `service.sh` to apply chipset-specific audio properties.
> - Added backup of the original audio properties to a `BACKUP` folder before they are changed, and restoration of those values in `uninstall.sh`.
> - Added a check that a property exists in the current `getprop` output before it is overridden in `post-fs-data.sh` and `service.sh`.
> - Added `verify_module_id` in `verify.sh` to verify the module ID and name from `module.prop` inside the ZIP.
> - Added many more audio properties compared to the previous universal list, including Dirac, Dolby DS2, spatial audio, USB Hi-Fi and offload options.
> - Changed the audio properties from one universal list to chipset-specific sets (MediaTek and Qualcomm) in `post-fs-data.sh` and `service.sh`.
> - Changed the APatch version display in `customize.sh` to use a single KernelPatch version fetch.
> - Changed the audio service stop in `uninstall.sh` to `killall` with a short delay.
> - Changed the `module.prop` and `README.md` descriptions and features list, and the banner image in `README.md`.
> - Changed the version tag in `service.sh` from `[FINAL]` to `[THE FINAL END]`.
> - Changed the checksum mismatch message in `verify.sh` to the simplified format without expected and received values.
> - Changed the success message in `customize.sh` from `Verified Module` to `Verified Success`.
> - Changed the `uninstall.sh` shebang to `#!/system/bin/sh` and its messages to describe the restore step.
> - Removed `ro.config.media_vol_steps`, `ro.config.vc_call_vol_steps`, `ro.config.ringtone_vol_steps`, and `ro.config.alarm_vol_steps` from `post-fs-data.sh`.
> - Removed `media.aac_51_output_enabled`, `persist.sys.media.volume`, and `qcom.hw.aac.encoder` from `service.sh`.
---

> [5.0.0]
>
> - Added `TMPDIR` default and trap-based automatic cleanup in `verify.sh`.
> - Added a multi-algorithm hash fallback (SHA512→384→256→224→1) in `verify.sh`.
> - Added the received value to the checksum mismatch message in `verify.sh`.
> - Added advanced root detection in `customize.sh` for all Magisk variants (Stable/Canary/Kitsune/Alpha).
> - Added full APatch support in `customize.sh`, including dynamic KernelPatch version fetching from GitHub.
> - Added `display_ram_info` in `customize.sh` to show available and total RAM.
> - Added the `[FINAL]` version tag and random emoji author branding in `module.prop` through `service.sh`.
> - Added `ro.audio.high_res_enabled`, USB DAC 96kHz and 16ms buffer in `post-fs-data.sh`.
> - Added stereo speaker enforcement, speaker calibration, Fluence and SSR tunnel in `post-fs-data.sh`.
> - Added ringtone and alarm volume steps of 20 and vendor Hi-Fi mode in `post-fs-data.sh`.
> - Added multiple `ro.vendor.audio.*` flags for more Qualcomm features in `post-fs-data.sh`.
> - Added Dirac Audio (music and speaker), Dolby DS2, TFA calibration, and SFX HD Music in `service.sh`.
> - Added `persist.vendor` level persistence for all `service.sh` enhancements.
> - Added a skip for Termux files in the cleanup of `uninstall.sh`.
> - Changed the device information in `customize.sh` to show the model and capitalized device name.
> - Changed `customize.sh` into separate functions (`display_current_time`, `display_device_info`, `check_android_version`, `module_remove_check`, `post_install_actions`).
> - Changed the devil message in `customize.sh` to name-only format with 15 variants.
> - Changed the `uninstall.sh` messages from Indonesian to English.
> - Changed `module.prop` by removing the `support` and `donate` links, and updating the banner link.
> - Changed the banner image in `README.md` and fixed a wording typo in the supported root managers line.
> - Removed `ro.vendor.audio.sdk.fluencetype=none` in favor of `fluence` in `post-fs-data.sh`.
> - Removed the dependency check for required commands from `verify.sh`.
---

> [4.0.0]
>
> - Added `post-fs-data.sh` for more optimal results.
> - Added headset and speaker auto volume set to maximum for fuller, louder, and clearer sound.
> - Added a fix for the automatic volume drop issue.
> - Added increased heap buffer for more reliable audio processing.
> - Added increased audio buffer size for stable playback.
> - Added Qualcomm Fluence noise cancellation.
> - Added Dolby DS2 / Dolby Atmos system-wide.
> - Added a default music profile with EQ tuned for deeper, cleaner bass without distortion.
> - Added disabling of Reactive Audio Scene for consistent sound, suitable for Dolby & manual EQ use.
> - Added disabling of surround sound recording (rarely used).
> - Added disabling of speaker calibration for raw, more powerful output.
> - Added forced software AAC encoder for improved quality.
> - Changed the restored system audio effects compatibility (no longer bypassing other effects, ensures Dolby stability).
> - Changed `verify.sh` hash handling and applied minor updates.
> - Changed `customize.sh` for a better installation flow and more professional installation messages.
> - Changed the `module.prop` and `README.md` descriptions.
> - Removed `system.prop` in favor of runtime `resetprop`.
> - Removed Android 9 support for improved stability.
---

> [3.0.0]
>
> - Added `uninstall.sh`.
> - Added `verify.sh` to automate the `integrity` check.
> - Added module banner for KernelSU Next.
> - Added gapless playback.
> - Added offload if the duration is sufficient.
> - Added PCM 24-bit offload.
> - Added offload for videos and individual tracks.
> - Added multi-AAC support & AAC 5.1 output.
> - Added media volume steps & general volume steps.
> - Added more phone volume steps.
> - Added Ultra Hi-Quality Audio `samsung only`.
> - Added more stream offload & for 3D/spatial content.
> - Added better USB DAC support.
> - Added hardware DSP handling of decoding.
> - Added a guarantee that offload is not turned off.
> - Changed the Magisk module structure to be more competitive.
> - Changed `service.sh` code to be more optimal.
> - Changed system DSP effects to be bypassed.
> - Changed the default silent audio mode to disabled.
---

> [2.0.0]
>
> - Added properties for high-resolution audio with a sample rate of `96000` Hz and a bit depth of `24-bit`.
> - Added audio buffer optimization by setting the buffer size and buffer depth.
> - Added a guarantee that audio offloading is enabled.
> - Added HiFi mode `if supported by device`.
> - Added audio latency optimization.
> - Added automatic writing of `system.prop`.
> - Changed `customize` and `functions`.
---

> [1.0.0]
>
> - Initial release.
---