# Xperia XZ1 Compact G8441 · Evolution X 12.4 · Android 17

This branch moves the msm8998 Qualcomm media modules into the Yoshino
device tree. The G8441 OTA tested on 2026-11-29 is pinned on
[`lineage-24.0-evox-lilac`](https://github.com/justinlin099/Justin-Android-Release/tree/lineage-24.0-evox-lilac).

```sh
repo init -u https://github.com/justinlin099/Justin-Android-Release.git -b lineage-24.0-evox-lilac-device
repo sync -c
export WITH_GMS=true
source build/envsetup.sh
lunch lineage_lilac-cp2a-userdebug
m -j4 evolution
```

The device forks use GitHub SSH. Supply the Yoshino kernel toolchain
and any private signing configuration locally. This branch contains no
signing keys or OTA archives.

The pre-migration OTA SHA-256 is
`bf6306b26f0b8a646f1a0cf24b728ea4761c280680b6c32a7e1dd8723c9608a3`.
SettingsGoogle used the ROM's prebuilt ODEX during four cold starts,
including two after reboot. SELinux was enforcing and netd was running.

`tested-source-revisions.tsv` lists the baseline revisions and the
corresponding tested source. Where GitHub could not accept the shallow
history, the published commit has the exact tested Git tree.

The new device tree synced successfully and Soong generated build
rules from the relocated modules. Two attempts at the module build
encountered NUL bytes in generated Ninja files on the build volume.
The module build and handset validation are pending.

The lilac and yoshino-common repositories now use the same
`lineage-24.0` branches as LineageOS. Both product configurations
select the shared media modules. EvoX uses the platform light HIDL
definition and adds the GMS ION policy when built with `WITH_GMS=true`.
LineageOS uses the device light HIDL definition when the platform
definition is absent.

The current build pins the upstream hostapd source. The device tree
continues to declare the lilac WPA3-SAE hotspot support.

The GMS manifest uses upstream Twelve. GMS packages do not include the
app. For a non-GMS build, initialize with `-m evox-vanilla.xml` and set
`WITH_GMS=false` to retain the lilac Twelve fixes.
