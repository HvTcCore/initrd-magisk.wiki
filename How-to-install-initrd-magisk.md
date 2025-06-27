## [Download/Build](How-to-install-initrd-magisk#downloadbuild)
There are two way:

1. Use pre-build image from release page
2. Fork or clone this repo, and run GitHub action to build `initrd-magisk.img` and `boot-magisk.img`
> Only Support Magisk v27.0- / Kitsune v27.2- for now

### [Installation](How-to-install-initrd-magisk#installation)
#### _For initrd-magisk v1.19+_
In Android x86 directory will be like this:

![217208618-b15fc720-59e0-448f-8f8c-519cab83d7c5](https://github.com/user-attachments/assets/3e464fa7-3e5a-40bf-9648-4720f6bc4dd3)

1. In Android-x86 directory, create a new folder named `boot`, move `initrd.img` to `boot` folder.

2. Put `initrd-magisk.img` as `initrd.img` in Android-x86 directory

3. Put `boot-magisk.img` in `boot` Android-x86 directory

4. Boot into Android x86, install and open Magisk app. Enjoy ~~

#### _For initrd-magisk v1.18_
In Android x86 directory will be like this:
```
- ...
- boot-magisk.img ← Boot image will be loaded by initrd-magisk
- data.img or data folder ← userdata will be stored inside this
- findme
- initrd.img (initrd-magisk.img) ←initial ramdisk will be loaded by kernel
- initrd_real.img (initrd.img) ← Original initrd image will be loaded by initrd-magisk
- install.img
- kernel
- ramdisk.img ← exist if using rootfs method for Android root directory
- system.img ← Android system files are stored inside this image
- ...
```
1. In Android-x86 directory, rename `initrd.img` to `initrd_real.img` and put `initrd-magisk` as `initrd.img`.

2. Or put `initrd-magisk.img` into Android-x86 directory. Search for kernel cmdline `initrd /$SOURCE_NAME/initrd.img` in GRUB custom code and change it to `initrd /$SOURCE_NAME/initrd-magisk.img`

3. Put `boot-magisk.img` into Android-x86 directory

4. Boot into Android x86, install and open Magisk app. Enjoy ~~

### [Update Magisk](How-to-install-initrd-magisk#update-magisk)
* Update Magisk app and do **Direct Install**.

### [Uninstall](How-to-install-initrd-magisk#uninstall)
There way to remove Magisk from system:

* **From Magisk app:** Open Magisk app and do **Uninstall Magisk → Complete uninstall** (remove all magisk and its modules) or **Restore boot image** (remove magisk only).

* **Reset boot image:** Remove `boot-magisk.img`, the next boot `initrd-magisk` will create new boot image.

* Remove initrd-magisk

### [Important](How-to-install-initrd-magisk#important)
* rusty-magisk is the broken Magisk implementation, using initrd-magisk along with rusty-magisk will cause unexpected bugs.
* If you update Android-x86 OTA, it might wipe out `initrd.img` so you might need to do again.

_`Page [Restored from archive.org] 2024. Maybe outdated`_