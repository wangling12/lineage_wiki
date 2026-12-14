## Checking the firmware and bootloader

{% include alerts/warning.html content="This is a draft for an unofficial port. Read the whole section before you start: unlocking the bootloader is the risky step and there is no EDL fallback on this device." %}

* This guide applies only to the Chinese Redmi K70 Pro (`23117RK66C`, `manet`). Do not use it on the Redmi K70, Redmi K70E, or POCO F6 Pro.
* In bootloader mode, run `fastboot getvar product` and `fastboot getvar unlocked`. Stop if the product is not `manet`, or if the bootloader is locked and you are not ready to follow the unlock section below.
* The port is tested against the `OS3.0.305.0.WNMCNXM` bootloader and radio firmware, with vendor and ODM blobs from `OS4.0.2.0.XNMCN`. Do not downgrade based on this draft.

## Unlocking the bootloader (verified on OS3.0.305.0.WNMCNXM)

{% include alerts/important.html content="Xiaomi's official Mi Unlock channel was not available to the maintainer. The bootloader was unlocked with the AC极光 (JiGuang) 8 Gen 3 offline tool, in its high-version mode, while the device was running Android 16 / OS3.0.305.0.WNMCNXM (security patch 2026-07-01). The tool states that it supports stock firmware with a security patch up to 2026-09 that has not been updated to OS4. Unlocking was not verified on other firmware versions." %}

{% include alerts/warning.html content="Unlocking erases all user data. It also replaces the boot chain with engineering firmware, then requires a patched GPT so the bootloader skips AVB verification until the official GPT is restored. A power loss or a wrong image during this sequence can hard-brick the device: fastboot oem edl is removed in the retail ABL and no EDL programmer is available. Proceed only if you accept that risk." %}

### Tool

The tool is a community package, not a LineageOS product; LineageOS offers no support for it and cannot vouch for it.

* Repository: <https://github.com/c8e-3d1a/2026-Xiaomi-Bootloader-Unlock-Tool-by-JiGuang---Support-8E5-8E-8G3-8G2-8sG4-8sG3-MTK-X9-X8->
* Release: `v1.0.0-01`
* Asset: `8Gen3.bl.7z`, 165,411,840 bytes
* SHA-256: `0ed578290f7500e640a1a522c290d930a48972516913e93e16961cf67377e4f8`
* MD5: `202a1a165534da164ea09966ada626b1`

The archive contains a `manet/` directory under both `main/` and `images/`, so no porting is needed. Extract it and work from the `out/` directory of the archive. The Windows launcher is `Unlocking(一键解锁).bat`, option `2` (高版本 / high-version mode). The same steps can be run by hand with adb and fastboot:

```bash
# Temporary kernel root through the exploit shipped in main/manet/ (memory only, lost on reboot)
adb push main/manet/exploit /data/local/tmp/exploit
adb push main/su /data/local/tmp/su
adb shell chmod 755 /data/local/tmp/exploit /data/local/tmp/su
adb shell /data/local/tmp/exploit      # wait for "setuid patch applied! Try getroot!"
adb shell "/data/local/tmp/su -c 'id'" # expect uid=0(root)

# Write the engineering ABL to both slots, then reboot to the bootloader
adb push images/manet/abl.elf /data/local/tmp/abl.elf
adb shell "/data/local/tmp/su -c 'dd if=/data/local/tmp/abl.elf of=/dev/block/by-name/abl_a'"
adb shell "/data/local/tmp/su -c 'dd if=/data/local/tmp/abl.elf of=/dev/block/by-name/abl_b'"
adb reboot bootloader

# Flash the engineering boot-chain images (the set under images/manet/)
fastboot erase frp
fastboot erase boot_ab
fastboot flash abl_ab          images/manet/abl.elf
fastboot flash xbl_ab          images/manet/xbl_s.melf
fastboot flash xbl_config_ab   images/manet/xbl_config.elf
fastboot flash shrm_ab         images/manet/shrm.elf
fastboot flash aop_ab          images/manet/aop.mbn
fastboot flash aop_config_ab   images/manet/aop_devcfg.mbn
fastboot flash tz_ab           images/manet/tz.mbn
fastboot flash devcfg_ab       images/manet/devcfg.mbn
fastboot flash featenabler_ab  images/manet/featenabler.mbn
fastboot flash hyp_ab          images/manet/hypvmperformance.mbn
fastboot flash uefi_ab         images/manet/uefi.elf
fastboot flash uefisecapp_ab   images/manet/uefi_sec.mbn
fastboot flash bluetooth_ab    images/manet/BTFM.bin
fastboot flash dsp_ab          images/manet/dspso.bin
fastboot flash keymaster_ab    images/manet/keymint.mbn
fastboot flash qupfw_ab        images/manet/qupv3fw.elf
fastboot flash multiimgoem_ab  images/manet/multi_image.mbn
fastboot flash multiimgqti_ab  images/manet/multi_image_qti.mbn
fastboot flash cpucp_ab        images/manet/cpucp.elf
fastboot flash logfs           images/manet/logfs_ufs_8mb.bin
fastboot flash rescue          images/manet/rescue.img
fastboot flash storsec         images/manet/storsec.mbn
fastboot flash toolsfv         images/manet/tools.fv
fastboot flash xbl_ramdump_ab  images/manet/XblRamdump.elf
fastboot flash imagefv_ab      images/manet/imagefv.elf
fastboot flash init_boot_ab    images/manet/init_boot.img
fastboot flash vendor_boot_ab  images/manet/vendor_boot.img
fastboot flash dtbo_ab         images/manet/dtbo.img
fastboot flash vbmeta_system_ab images/manet/vbmeta_system.img
fastboot erase metadata
fastboot set_active a
fastboot reboot bootloader

# Patch the GPT: vbmeta_a/vbmeta_b are renamed to sbxiaomi, so AVB is skipped
fastboot flash partition:4 main/manet/gpt_both4.bin

# Boot the unlocker image; the screen goes black or garbled, this is expected.
# After about 10 s, force-reboot with Power + Volume Down into fastboot.
fastboot boot main/Unlocking-SM8650.img

# Verify the unlock, then restore the official GPT
fastboot getvar product               # must still be manet
fastboot getvar unlocked              # must be unlocked: yes
fastboot flash partition:4 images/manet/gpt_both4.bin
fastboot reboot bootloader
```

{% include alerts/warning.html content="Once unlocked, never run fastboot flashing lock. The boot chain is not signed by Xiaomi, so relocking hard-bricks the device. Also never flash a package with an anti_version higher than the device's current anti; the engineering firmware used here is anti-version 1." %}

The device now reports `unlocked: yes` but carries the 2023-12 engineering firmware and has no operating system. Continue with the installation steps below; flashing the LineageOS package replaces the boot-chain partitions with the OS3.0.305.0.WNMCNXM images.

{% include alerts/note.html content="If installing add-ons later in this guide, reboot into recovery after sideloading LineageOS. Accept the recovery prompt or select **Advanced** > **Reboot to Recovery**. Once recovery has restarted, select **Apply update** > **Apply from ADB**. Do not boot into LineageOS before installing the add-ons." %}
