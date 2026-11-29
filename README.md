# Xperia XZ1 Compact G8441 · Evolution X 12.4 · Android 17

This branch pins the tested G8441 build `1795954637` from 2026-11-29.

```sh
repo init -u https://github.com/justinlin099/Justin-Android-Release.git -b lineage-24.0-evox-lilac
repo sync -c
export WITH_GMS=true
source build/envsetup.sh
lunch lineage_lilac-cp2a-userdebug
m -j4 evolution
```

The device forks use GitHub SSH. Supply the Yoshino kernel toolchain
and any private signing configuration locally. This branch contains no
signing keys or OTA archives.

The tested OTA SHA-256 is
`bf6306b26f0b8a646f1a0cf24b728ea4761c280680b6c32a7e1dd8723c9608a3`.
SettingsGoogle used the ROM's prebuilt ODEX during four cold starts,
including two after reboot. SELinux was enforcing and netd was running.

`tested-source-revisions.tsv` lists the published revisions and the
corresponding tested source. Where GitHub could not accept the shallow
history, the published commit has the exact tested Git tree.
