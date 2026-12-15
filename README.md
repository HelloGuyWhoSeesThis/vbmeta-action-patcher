## Patch your VBMeta Image
This github action will let you patch your vbmeta. Prebuilt files for patching aren't mine, all the credits should be given to him; [lbxzr](https://github.com/libxzr)'s [vbmeta-disable-verification](https://github.com/libxzr/vbmeta-disable-verification).

## Guide
* Fork this repository.
* Replace `vbmeta.img` with your stock or from android (google) source.
* Go to `Action` tab, then Run the workflows.
* Go to `Release` section of the repository, download the new vbmeta image, and flash it.

## Notes
* It is equivalent to: `fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img`.
* The patch only flips the two flag bits in the AVB header (bytes 120..123, `0x01` disable-verity, `0x02` disable-verification). It does **not** re-sign the image, so the bootloader still has to accept an unsigned/unverified vbmeta (unlocked bootloader).
* The `ARCHITECTURE` input is only a preference: the workflow runs the binary that matches the runner (`uname -m`) and logs a warning when they differ, so an x86_64 GitHub runner always uses `x86_64/vbmeta-disable-verification` even if `armeabi-v7a` is selected.
* The run log prints the patched flags (`vbmeta header flags: 00 00 00 03`) so you can see the patch really landed.

## Before you flash
* The image must come from the **same model and firmware** you are flashing. A vbmeta from another device is a brick, not a shortcut.
* Keep the untouched stock vbmeta; it is the only way back if the bootloader rejects the patched one.
