# The source tree and the build

## Questions this chapter answers

- Android's source code is split into many Git repositories. What joins them into one tree?
- What are the main top-level directories, and which layer from chapter 2 does each one hold?
- Which code is not in this tree, and why?
- You see a process, a file, or an app on a device. How do you find its source code?
- Which tools turn the source code into a system, and what does each one do?
- What decides whether a program is on the device, and on which partition? What files does the build produce?
- Some code is in the tree but is switched off on a device. How does this work?
- How do the build variants `user`, `userdebug`, and `eng` differ?
- Which keys sign a build, and what can an attacker do if a device ships with the public test keys?

The rest of this book names source files by their path, for example `system/core/init/init.cpp`. This chapter explains what these paths mean, and how the files behind them become the programs on a device. It explains what the build does. It does not give the steps to run a build yourself.

The paths and numbers in this chapter come from the branch `android17-release`, the first release of Android 17. If another version is meant, the text says so.

## One tree made of many repositories

A **Git repository** holds the files of one project, together with the history of every change to them. Many software projects are one repository. Android is not. Android 17 is made of 1,087 repositories.

The AOSP documentation gives the reason. Google wanted the components to be replaceable, and wanted the interesting ones "to have a life of their own, outside of Android". So ART is one repository and Bionic is another. Each project that Android takes from outside, such as SQLite, also has its own.

Git does not know how to put many repositories together into one directory. Google wrote a tool on top of Git that does this. The tool is named **`repo`**. It reads a file named the **manifest**, which is the list of all repositories. (The word "manifest" has a second meaning in Android. It is also the description file inside each app. The two files have nothing to do with each other.)

The manifest is an XML file named `default.xml`. It is stored in a small repository of its own, `platform/manifest`. Here are three entries from the Android 17 version:

```xml
<default revision="android17-release"
         remote="aosp"
         sync-j="4" />

<project path="build/make" name="platform/build" groups="pdk,sysui-studio" >
<project path="art" name="platform/art" groups="pdk" />
```

Each `project` entry describes one repository.

- `name` is the name of the repository on the server, `android.googlesource.com`.
- `path` is the directory where `repo` puts it in the tree.
- `revision`, in the first entry, is the **branch** to take. A branch is a named line of development. Here, every repository uses the branch `android17-release`.

The other attributes control which repositories are downloaded and how. We do not need them.

Often `name` and `path` are nearly the same: `platform/art` goes to `art`. Sometimes they differ: `platform/build` goes to `build/make`. This matters when you search. A path in this book is always the `path`, the place in the tree. To find the repository on the server, you need the `name`.

When `repo` has downloaded everything, the result looks like one large directory. This is the **source tree**. You can read the same tree in a browser at <https://cs.android.com>, without downloading anything.

The tree is very large. The AOSP documentation asks for 250 GB of disk space for the source code, and 150 GB more to build it. A full build takes about 40 minutes on a machine with 72 processor cores. It takes about 6 hours on a machine with 6 cores.

### Check the branch before you read

The same path can hold different code on different branches.

- `android17-release` is the first release of Android 17, from June 2026. This book uses it.
- `android-latest-release` always points to the newest release that was published. So its content changes. Since the end of 2026 it points to `android17-qpr2-release`. **QPR** means Quarterly Platform Release. It is an update of the system between two main versions.

So a file that you open on `android-latest-release` can already differ from what this book describes.

## A map of the tree

The table lists the most important top-level directories. The last column gives the layer from chapter 2.

| Directory | What is in it | Layer |
|---|---|---|
| `bootable/` | The recovery program, and library code for bootloaders. | Boot |
| `trusty/` | Trusty, a secure operating system from Google that can run as the TEE. | Secure world |
| `kernel/` | Kernels that are already compiled, kernel configuration rules, and kernel tests. Not the kernel source. | Kernel |
| `hardware/` | The HAL interfaces, in `hardware/interfaces/`, and some HAL code. | HALs |
| `bionic/` | The C library and the dynamic linker. The dynamic linker is the program that loads shared libraries when a process starts. | Native |
| `system/` | `init`, most native daemons, the SELinux policy, and the update engine. | Native |
| `art/` | ART, and its compiler `dex2oat`. | ART |
| `libcore/` | The core Java libraries. | ART |
| `frameworks/` | The framework, most system services, SurfaceFlinger, `servicemanager`, `libbinder`, and the media services. | Framework and system services |
| `packages/` | Preinstalled apps, and the source of many Mainline modules. | Apps |
| `device/` | The configuration of each device that the tree can build. | All layers |
| `external/` | Code from other open source projects. | All layers |
| `build/` | The build system. | None. It runs on the build machine. |
| `prebuilts/` | Tools and libraries that are already compiled, such as the compilers. | Mostly none. Most of it runs on the build machine. |
| `cts/`, `test/` | Test suites. The CTS from chapter 1 is in `cts/`. | None |

Three things about this map help when you read the source.

**About half of the repositories hold code from other projects.** 557 of the 1,087 repositories are under `external/`. Examples are BoringSSL for cryptography, SQLite for databases, and toybox for the command line tools. But the name is not exact. Some code that Google wrote for Android is there too. The code for Verified Boot, for example, is in `external/avb/`.

**`frameworks/base` holds both halves of the framework.** Chapter 2 explained that framework code runs in two places. The half that runs inside each app is in `frameworks/base/core/`. The half that runs in `system_server` is in `frameworks/base/services/`. System UI is in the same repository, in `frameworks/base/packages/SystemUI/`.

**The source of a Mainline module is not always the code on a phone.** The modules from Project Mainline are in the tree. For example, ART is in `art/`, and `adbd` is in `packages/modules/adb/`. But on devices with Google Mobile Services, these modules are signed by Google, and Google can update them between two Android releases. So the ART on such a phone can be newer than the ART in the tree of the same Android version. You can see which kind a device has from the package name. Google's modules use names that start with `com.google.android`. Modules signed with AOSP keys use `com.android`.

## What is not in the tree

Four kinds of code are missing.

**The kernel source.** The directory `kernel/` holds kernels that are already compiled, but not their source code. The kernel source has its own manifest, `kernel/manifest`, with its own branches. The branch for the newest kernel of Android 17 is `common-android17-6.18`. The name means: made for Android 17, based on Linux 6.18.

The two trees are separate because the platform and the kernel do not move together. Android 17 supports five generic kernels, from `android14-5.15` to `android17-6.18`. In the other direction, the kernel `android14-6.1` is supported on every version from Android 14 to Android 17. The kernel is also built with a different build tool, named Bazel. Part III continues from here.

**The code of the hardware vendors.** By convention, this code goes into a directory named `vendor/`. The public manifest has no repository there. A company that builds a phone puts its own files in this place. The AOSP documentation says that AOSP "can't be used on hardware without additional device-specific proprietary libraries".

**The configuration of real phones.** The files in `device/` say how to build Android for one device. The manifest of Android 15 had 51 directories for Pixel phones and their chips. The manifests of Android 16 and Android 17 have none. What is left are virtual devices, development boards, and shared configuration. This book uses **Cuttlefish** when it needs an example of a device. Cuttlefish is a virtual Android device that runs on a Linux computer.

**Google's apps, and the changes of the device makers.** Chapter 1 described both.

This limits what the public source can tell you about a phone in your hand. It shows you the common part. It does not show the vendor's HALs, the bootloader, or what the OEM changed.

## Modules and `Android.bp` files

The build works with units named **modules**. A module is one thing that the build can make: one program, one library, or one app. This is a third meaning of the word. A build module is not a kernel module, and it is not a Mainline module.

Modules are described in files named **`Android.bp`**. Nearly every directory with code has one. This is part of `system/memory/lmkd/Android.bp`, the file for the low memory killer daemon from chapter 2:

```text
cc_binary {
    name: "lmkd",

    srcs: [
        "lmkd.cpp",
        "reaper.cpp",
        "watchdog.cpp",
    ],
    shared_libs: [
        "libbase",
        "libcutils",
        "liblog",
        "libmemevents",
        "libprocessgroup",
        "libpsi",
    ],
    ...
    init_rc: ["lmkd.rc"],
    ...
}
```

Read it like this:

- `cc_binary` is the **module type**. It says what to make. Here it is a program written in C or C++.
- `name` is the name of the module. It must be unique in the whole tree, with a few exceptions. For a program, it is normally also the name of the file on the device.
- `srcs` lists the source files.
- `shared_libs` lists other modules that this one needs. These are module names, not paths. The build finds the module `libbase` by its name, wherever it is in the tree.
- `init_rc` names a small configuration file that is installed together with the program. It tells `init` how to start the program. The file `lmkd.rc` starts with the line `service lmkd /system/bin/lmkd`.

An `Android.bp` file only describes modules. It does not contain a program that runs. All the logic is in the build system itself.

These module types appear often in this book:

| Module type | What the build makes |
|---|---|
| `cc_binary`, `rust_binary` | A native program. |
| `cc_library`, `cc_library_shared` | A native library. On the device it is a `.so` file. |
| `java_library` | A `.jar` file. If it is installed on a device, it contains DEX code, not Java class files. |
| `android_app` | An APK. |
| `apex` | An APEX package. |
| `cc_defaults`, `java_defaults` | Nothing. It holds settings that other modules copy. |

## From a name on a device to its source code

You will need this often. You see a name on a device, and you want to read the code behind it. In the simple case there are three steps.

1. Find the file on the device that the name belongs to.
2. The file name is normally also the module name. Search for `name: "..."` with this name in the `Android.bp` files.
3. The directory of that `Android.bp` file is the home of the component. The `srcs` list names its source files.

For the process `lmkd`, the file is `/system/bin/lmkd`. The module is `lmkd`. The source is in `system/memory/lmkd/`.

But a name on a device is not always a file name. The table shows the common cases.

| What you see | What it really is | Where the source is |
|---|---|---|
| Process `lmkd` | The program `/system/bin/lmkd`. | `system/memory/lmkd/` |
| File `services.jar` | The Java library module `services`. | `frameworks/base/services/` |
| Process `adbd` | A program inside the APEX `com.android.adbd`. | `packages/modules/adb/` |
| Process `zygote64` | The program `app_process64`, which changed its own name. | `frameworks/base/cmds/app_process/` |
| Process `system_server` | A copy of zygote that was given this name. No file has this name. | `frameworks/base/services/` |
| Process `com.android.settings` | An app. The process name is the package name of the app, unless its manifest asks for another one. | `packages/apps/Settings/` |
| Process from `/vendor/bin/hw/` | A HAL of the vendor. | Normally not public. Only the interface is, in `hardware/interfaces/`. |

Two of these rows need a closer look, because zygote and `system_server` are so important.

**`zygote64`.** `init` starts zygote with this command from `system/core/rootdir/init.zygote64.rc`. In the file it is one line:

```text
service zygote /system/bin/app_process64 -Xzygote /system/bin
    --zygote --start-system-server --socket-name=zygote
```

So the program is `app_process64`. The option `--zygote` tells it to work as zygote. It then changes its process name to `zygote64`, and starts the Java class `ZygoteInit`. This class is in `frameworks/base/core/java/com/android/internal/os/ZygoteInit.java`. A search for a program named "zygote" finds nothing, because no such program exists.

**`system_server`.** The file `ZygoteInit.java` contains a fixed list of arguments for the first process that zygote forks. Three of them are:

```text
--setuid=1000
--nice-name=system_server
com.android.server.SystemServer
```

The first one sets the UID. The second one sets the process name. The last one is the Java class that runs in the new process. So to read the start of `system_server`, you open that class. Its file is `frameworks/base/services/java/com/android/server/SystemServer.java`.

### When the simple steps fail

- **The file name can differ from the module name.** The file `app_process64` comes from a module named `app_process`. The build adds the ending `64` for the 64-bit version. Other modules set a property named `stem`, which gives the file a different name than the module.
- **A module can have no `srcs`.** Some modules only collect the code of other modules. `services` is one of them. Its `static_libs` list names the module `services.impl`, and the code comes from there.
- **Paths change between versions.** In Android 11, the code of `adbd` was in `system/core/adb/`. Since Android 12 it is in `packages/modules/adb/`. Many older articles name paths that no longer exist.

## What happens during a build

### Three choices at the start

Every build starts with three choices. They are written together as one name, for example:

```text
aosp_cf_arm64_only_phone-aosp_current-userdebug
```

1. **The product** says which device to build for. `aosp_cf_arm64_only_phone` is a Cuttlefish phone with a 64-bit ARM processor. The letters `cf` stand for Cuttlefish.
2. **The release configuration** says which new features in the code are switched on. `aosp_current` is a second name for the configuration of the current release. In the Android 17 tree it means the configuration `cp2a`. A later section explains this.
3. **The build variant** says how open the system is for debugging. It is `user`, `userdebug`, or `eng`. A later section explains the three.

The command that makes these choices is named `lunch`.

### From source files to images

```text
  Product makefiles         Android.bp files         Android.mk files
  (which device,            (modules)                (older way to
   which packages)                                    describe modules)
         |                         |                         |
         v                         v                         v
  1. Product         ----->   2. Soong                   3. Kati
     configuration                 |                         |
                                   v                         v
                              Ninja file                Ninja file
                                   |                         |
                                   +------------+------------+
                                                |
                                                v
                                     4. Combined Ninja file
                                                |
                                                v
                                     5. Siso runs the commands
                                        (compilers, linkers,
                                         dex2oat, image tools)
                                                |
                                                v
                                     Files and images in out/
```

**Step 1: product configuration.** The build reads the files that describe the product. These are **makefiles**, which are files written for the build tool Make. Their names end in `.mk`. The result is a set of settings, such as the processor type, the list of packages to install, and the partitions of the device.

**Step 2: Soong.** This is Android's build system. It is written in Go. Google introduced it in Android 7.0 to replace Make. Soong reads every `Android.bp` file in the tree. It does not compile anything itself. It works out which commands are needed: which compiler runs, with which options, on which input files, and which file comes out. It writes all these commands into a **Ninja file**. A Ninja file is a long list of commands, each one with its input files and its output files.

**Step 3: Kati.** Before Soong, modules were described in files named `Android.mk`, written for Make. Some products still have such files. **Kati** is a program that understands the language of Make. But it does not run the commands like Make does. It writes them into a second Ninja file.

**Step 4: the combined file.** The build writes one more Ninja file, which includes the first two. Now all commands for the whole system are in one list.

**Step 5: running the commands.** A program reads the combined list and runs the commands. It runs many of them at the same time. It also skips every command whose input files did not change since the last build. For many years this program was **Ninja**, and the file format still has its name. In Android 17 the default program is **Siso**. Siso reads the same files and replaces Ninja. In Android 16 QPR2 the default was still Ninja.

### How much of Make is left

Step 3 can be skipped. This is named a **Soong-only** build. It works only when all modules of a product are described in `Android.bp` files. The documentation in the tree says that this cuts the time for the analysis before the commands start in half. In Android 17, the two Cuttlefish phone products that are 64-bit only are built this way. The product in the example above is one of them.

Step 1 is still Make. The files that describe products are makefiles, also in a Soong-only build. So you will still read `.mk` files when you want to know what is installed on a device.

### What happens to one module

The commands for one module depend on its language.

**A native module.** The compiler Clang translates each C or C++ file to machine code. The linker joins the results into one program or library. The build keeps two copies. The copy with debugging information stays on the build machine, in a directory named `symbols/`. A smaller copy without it goes to the device.

**A Java or Kotlin module.** The Java or Kotlin compiler produces class files, which contain Java bytecode. Then a second compiler, **D8** or **R8**, translates the class files to DEX code. R8 also removes code that is never used and makes the rest smaller.

For preinstalled apps and Java libraries there is one more step. The build runs `dex2oat`, the compiler of ART, on the build machine. It checks the DEX code, and translates all of it or parts of it to machine code, before the device has ever been started. This is named **dexpreopt**. How much is translated depends on settings that Part VII explains.

So `dex2oat` runs in two places. It runs on the build machine for preinstalled code, and it runs on the device for the apps that the user installs.

## What decides where a program goes

Two separate decisions put a program on a device. The first one is whether the program is installed at all. The second one is on which partition it is installed.

### Is it installed at all?

It is not enough that a module is in the tree. In general, a module is installed only in two cases:

- the product lists it in a variable named `PRODUCT_PACKAGES`, or
- another installed module says that it requires it.

There are also lists that count only for some builds. For example, the modules in `PRODUCT_PACKAGES_DEBUG` are left out of a `user` build.

Products take over lists from each other. This is part of the file that describes the Cuttlefish phone, `device/google/cuttlefish/vsoc_arm64_only/phone/aosp_cf.mk`:

```text
$(call inherit-product, $(SRC_TARGET_DIR)/product/core_64_bit_only.mk)
$(call inherit-product, $(SRC_TARGET_DIR)/product/generic_system.mk)
...
$(call inherit-product, device/google/cuttlefish/shared/phone/device_vendor.mk)
...
PRODUCT_NAME := aosp_cf_arm64_only_phone
PRODUCT_DEVICE := vsoc_arm64_only
```

`inherit-product` means: take everything from this other file. If you follow these files, you reach `build/make/target/product/base_system.mk`. It holds the basic list for the `system` partition. The names `lmkd`, `servicemanager`, `vold`, and `services` are all in it.

So the answer to "is this program on that device?" is in the product files, not in the source code of the program.

### On which partition?

This decision is made by the module itself, with a property in its `Android.bp` file.

| Property in `Android.bp` | Partition |
|---|---|
| none of the properties below | `system` |
| `system_ext_specific: true` | `system_ext` |
| `product_specific: true` | `product` |
| `vendor: true`, or `soc_specific: true` | `vendor` |
| `device_specific: true` | `odm` |

The function `modulePartition` in `build/soong/android/paths.go` makes the choice. If a device has no separate `vendor` partition, the files go to `/system/vendor` instead. The same rule exists for the other partitions.

One module description can say a lot. These are four lines from `packages/apps/Settings/Android.bp`:

```text
android_app {
    name: "Settings",
    ...
    certificate: "platform",
    system_ext_specific: true,
    privileged: true,
    ...
}
```

- `system_ext_specific` puts the app on the `system_ext` partition.
- `privileged` puts it in the directory `priv-app`. So it is a privileged app, as described in chapter 2.
- `certificate` says which key signs it. A later section explains what the `platform` key means.

The same source can also be used for two partitions. The file `frameworks/native/cmds/servicemanager/Android.bp` describes the module `servicemanager`, which goes to `system`. It also describes the module `vndservicemanager`, which uses the same source files, has `vendor: true`, and goes to `vendor`.

## What the build produces

Everything the build makes is under the directory `out/`. The source directories stay unchanged.

```text
  out/
   |
   +-- soong/                     working files of Soong
   +-- host/                      tools that run on the build machine
   +-- target/product/<device>/   everything for the device
        |
        +-- system/               files of the system partition
        +-- vendor/               files of the vendor partition
        +-- symbols/              native code with debugging information
        +-- system.img            the system partition as one image
        +-- vendor.img            the vendor partition as one image
        +-- boot.img, ...         more images
```

First the build collects the files of each partition in a normal directory. Then it packs each directory into one **image**. An image is a single file that holds the exact content of a partition. The images match the partitions from chapter 2:

| Image | Content |
|---|---|
| `boot.img` | The generic kernel. |
| `init_boot.img`, `vendor_boot.img` | The files for the first moments of the boot. |
| `system.img`, `system_ext.img`, `product.img` | The Android side of the system. |
| `vendor.img`, `odm.img` | The vendor side of the system. |
| `system_dlkm.img`, `vendor_dlkm.img` | Kernel modules. |
| `vbmeta.img` | The Verified Boot information for the other images. |
| `super.img` | One image that contains several of the partitions above, such as `system` and `vendor`. Part II explains why. |

Two more files matter when a company releases a device.

- The **target files** package is a `.zip` file. It contains the content of all partitions, and the information that is needed to sign them and to pack them again.
- The **OTA package** is made from the target files. OTA means "over the air". It is the file that a phone downloads to update its system.

## Code that is in the tree but switched off

Reading the source tells you what the code can do. It does not always tell you what the code does on a device. A part of the code in the tree is switched off.

### Why unfinished code is in a release

Google develops all future versions of Android on one internal branch. The documentation names this way of working **trunk stable**. All official releases are made from this one branch. So at the moment of a release, the branch also contains features that are not finished. These features must not run on the released system. For this reason, each new feature is placed behind a **feature launch flag**. A flag is a switch in the code that is either on or off.

In the code, a flag looks like a normal function call. This is from `frameworks/base/services/core/java/com/android/server/pm/SaferIntentUtils.java`:

```java
final boolean enforce = Flags.blockNullActionIntents()
        && args.isChangeEnabled(IntentFilter.BLOCK_NULL_ACTION_INTENTS);
...
if (enforce) {
    Slog.w(TAG, "Blocking intent with null action: " + args.intent);
    componentList.remove(i);
}
```

You do not need to know yet what an intent is. The important part is the first line. Nobody wrote the method `Flags.blockNullActionIntents()` by hand. The flag is declared in a small text file with the ending `.aconfig`. During the build, a tool named **aconfig** generates the method from this file.

### Where the value of a flag comes from

The value comes from the **release configuration**, the second of the three choices at the start of a build. The configurations are in `build/release/`. Two of them are important here:

- `trunk_staging` is the configuration that Google uses during development.
- `cp2a` is the configuration of the first Android 17 release. Its name is also the first part of the build ID of that release, `CP2A.260605.016`. It takes over the values of older configurations, back to the one named `ap3a`.

A configuration contains one small file per flag. A flag without such a file is off.

For the flag in the example, `trunk_staging` contains a file that switches it on. Neither `cp2a` nor any configuration it takes values from contains one. So in a build with the Android 17 release configuration, `enforce` is always `false`. The code that blocks the intent is in the tree, but it never runs.

This is not a rare case. `cp2a`, together with the older configurations, switches on 5,844 flags. `trunk_staging` switches on 6,456. There are 632 flags that are on in `trunk_staging` but not in `cp2a`.

### Can a flag change on a running device?

That depends on its permission, which is also part of the configuration.

- A **read-write** flag can be changed on a running device.
- A **read-only** flag is fixed during the build. The compiler may then remove the code that can never run.

In `cp2a` every flag is read-only. A setting in the release configurations makes a read-write flag an error.

### Build flags

There is a second kind of flag. **Build flags** control the build itself, not the code. Their names start with `RELEASE_`. For example, `RELEASE_PLATFORM_SECURITY_PATCH` holds the date of the security patch level. In `cp2a` it is `2026-06-05`.

### What this means when you read the source

If a piece of code is behind a flag, look up the flag before you say how Android behaves.

And remember that this describes the configuration published in AOSP. Google and the device makers can build with their own configurations. For a real phone, the phone itself has the answer. The build stores the flag values on each partition, for example in the file `/system/etc/aconfig_flags.pb`.

## Build variants

The same product can be built in three variants. They differ in how much they allow a developer to do.

- **`user`** is for devices that are sold.
- **`userdebug`** is for testing. It behaves like `user`, but a developer can get root access.
- **`eng`** is for daily development. It is the most open one.

The differences come from three sources: system properties, extra programs, and code that is compiled differently. A **system property** is a named value that processes can read. Properties whose names start with `ro.` cannot be changed after they are set.

| | `user` | `userdebug` | `eng` |
|---|---|---|---|
| `ro.debuggable` | 0 | 1 | 1 |
| `ro.secure` | 1 | 1 | 0 |
| `ro.adb.secure` | 1 | not set | not set |
| `adb` is on from the start | no | yes | yes |
| `adbd` can run as root | no | yes, after the command `adb root` | yes, from the start |
| The program `su` is installed | no | yes | yes |
| SELinux can be set to permissive | no | yes | yes |
| Apps that a debugger can attach to | Only apps that allow it. | Only apps that allow it, or all apps after a property is set. | All apps. |

The first three rows are written by the script `build/soong/scripts/gen_build_prop.py`. A product can change some of them. The other rows follow from these properties, from the list of installed packages, and from the code that is compiled differently.

**`adbd` and root.** `adbd` starts as root and then gives up its rights. From then on it runs as the user `shell`, UID 2000. On a `userdebug` build, the command `adb root` makes it restart and keep root. On a `user` build, the same command only returns the message "adbd cannot run as root in production builds".

**`adb` and permission from the user.** On a `user` build, the phone shows a dialog when a new computer connects, and the user must accept it. `ro.adb.secure` controls this on the other two variants. The build does not set it there. So by default, a `userdebug` device accepts every computer without asking.

**`su`.** This program starts a shell as root. It is installed only on `userdebug` and `eng` builds. Even there, it refuses every caller that is not root or `shell`. So an app cannot use it.

**SELinux.** SELinux can work in two modes. In **enforcing** mode it blocks what the policy does not allow. In **permissive** mode it only writes a message to the log. The part of `init` that can start the system in permissive mode is compiled into it only for `userdebug` and `eng`. On a `user` build, `init` always selects enforcing mode. The rules for the domain `su`, in which nothing is blocked, are also left out of the policy of a `user` build.

### How a device shows its variant

Each build has a **fingerprint**, a line of text that identifies it. The CDD defines the format and gives this example:

```text
acme/myproduct/mydevice:17/LMYXX/3359:userdebug/test-keys
```

From left to right it holds the brand, the product, the device, the Android version, the build ID, and a build number. The last two parts are the variant and the kind of keys that signed the build. The CDD says that the variant must be `user`, `userdebug`, or `eng`, and that the keys must be `release-keys`, `dev-keys`, or `test-keys`.

## The keys that sign a build

A digital signature is made with a **private key**, which must stay secret. It is checked with the matching **certificate**, which is public. If the check succeeds, the file was signed by somebody who has the private key, and it was not changed after that.

Android uses signatures for four kinds of files in a build.

| What is signed | Who checks the signature on the device |
|---|---|
| Each APK | The Package Manager |
| Each APEX, twice: the whole file, and the file system inside it | The Package Manager and the daemon `apexd` |
| The OTA package | The update code in the running system, and recovery |
| The partition images, through the data in `vbmeta` | The bootloader |

### Test keys

The build must sign these files, or the result would not work. But a developer who builds Android at home has no secret keys. So the tree contains a set of **test keys**, and the build uses them by default.

The keys for APKs are in `build/make/target/product/security/`. Each key is a pair of files. The file with the ending `.x509.pem` is the certificate. The file with the ending `.pk8` is the private key. Both are public, because the whole tree is public.

| Key | What it signs |
|---|---|
| `testkey` | Every package that does not name another key. |
| `platform` | Packages that are part of the core system. |
| `shared` | Packages that share a process with the home screen and contacts. |
| `media` | Packages of the media and download system. |
| `networkstack` | Packages of the network system. |
| `sdk_sandbox`, `bluetooth`, `nfc` | Packages of these three components. |

APEX modules are different. An APEX needs two keys: one for the file system inside it, and one for the whole file. The key for the file system must be a different one for every APEX. These keys are stored next to the source of each module, not in this directory.

The images have a test key as well. If the device configuration names no key for `vbmeta.img`, the build uses `external/avb/test/data/testkey_rsa4096.pem`.

The README file in the key directory warns that these keys "should NEVER be used to sign packages in publicly released images (as that would open a major security hole)".

### Release keys

Before a device is sold, its maker must replace every test key with a key of its own. These are the **release keys**. This is a separate step after the build:

```text
  source tree
      |
      |  build (signs with the test keys)
      v
  target files package
      |
      |  sign_target_files_apks (signs again with the release keys)
      v
  signed target files package
      |
      +-----------------------+
      |                       |
      v                       v
  images for the factory   OTA package for updates
```

The program `sign_target_files_apks` takes the target files package apart, replaces the signatures, and packs it again. Because this step is separate, the release keys do not have to be on the machine that runs the build.

### What the `platform` key means

The `platform` key is the most powerful of these keys. The reason is a package named `android`. Its file is `framework-res.apk`, and it stands for the system itself. It is signed with the `platform` key. An app that is signed with the same key is treated as part of the system, in three ways.

1. **The UID.** Apps that are signed with the same key can ask to share one UID. The package `android` uses the shared UID `android.uid.system`, which is UID 1000. An app that shares it runs with the UID of `system_server`. The Settings app does this.
2. **The permissions.** A permission with the protection level `signature` is given only to apps that are signed with the same key as the app that declared it. The manifest of the package `android` contains 298 permissions with exactly this level. 37 of them are behind a feature flag, so they do not exist in every build.
3. **The SELinux label.** The file `system/sepolicy/private/mac_permissions.xml` connects certificates to labels. An app signed with the `platform` key gets the label `platform`. With this label it runs in a different domain than an app from a store.

Android 15 added limits to the first two. They apply to an app that is signed with the `platform` key but was not preinstalled. On a `user` build, such an app cannot share `android.uid.system`, and it does not get the `signature` permissions of the system. The device maker can allow exceptions in a list on the device. The limits do not apply on `userdebug` and `eng` builds.

Part IX covers the signing of apps, and Part X covers permissions.

### What an attacker can do with a test key

Suppose a device is sold, and its preinstalled apps are still signed with the `platform` test key. An attacker can download the private key from AOSP.

- **A false update.** The attacker builds an app with the package name of a preinstalled app, for example Settings, and signs it with the test key. When this app is installed, the Package Manager compares its signature with the signature of the existing app. They match. So it accepts the file as a normal update. The code of the attacker now runs with everything the real app had. In the case of Settings this includes UID 1000. The limits of Android 15 do not stop this, because an update of a preinstalled app is an exception to them. They only stop the update from getting system permissions that the real app never asked for.
- **A new app.** Before Android 15 the attacker did not need to replace an app. A completely new app could ask for `android.uid.system` and for every `signature` permission.

The attacker must still get the file installed, for example by convincing the user to install it. But after that, no check was broken. Every check on the device worked as designed. The mistake was made earlier, when the build was signed.

The other keys have the same problem in their own area. With the test key for OTA packages, an attacker can sign a false system update. With the test key for `vbmeta`, an attacker who can write to the partitions can change the system and sign it again, and the bootloader accepts the result.

## Security view

**The build decides what the device trusts.** Verified Boot and the signature checks on a device confirm one thing only: the code is the code that the maker signed. They cannot tell whether that code is good. So a person who can change the source code, the build tools, or the build machine can put code into the trusted part of every device.

**What the build trusts.** The build trusts much more than the source code that Google wrote.

- 73 repositories under `prebuilts/` contain files that are already compiled. The compilers themselves are among them. Nobody can check them by reading the source code in the tree.
- 557 repositories under `external/` come mostly from other projects. A bug in one of them becomes a bug in Android.
- The binaries of the hardware vendors are added without source code.

**How the build protects itself.** The steps of the build run inside a **sandbox**, made with a tool named `nsjail`. Inside it, a build step has no access to the network. Since Android 17 it also sees the source tree as read-only. The main goal is a correct and repeatable build. But it also makes it harder for one bad build step to download code or to change the source of another component. There are two limits. A product can switch these protections off in its configuration. And if `nsjail` does not work on a machine, the build prints a message and continues without the sandbox.

**Test keys have been found on real devices.** Two published cases show this.

- **CVE-2023-45779.** In 2023, Meta's Red Team X examined devices of 14 brands. On seven of them, at least one APEX was signed only with test keys from AOSP. So anyone could make an update for these modules. One of the modules, `com.android.vndk`, held libraries that are loaded into zygote, SurfaceFlinger, and the HAL processes. A normal app cannot install an APEX. So the attacker also needed another step, such as access through `adb`.
- **CVE-2025-48613.** The Android security bulletin of March 2026 lists a case with `vbmeta`. The description says that it was possible "to modify and resign VBMeta using a test key", if the original image was signed with the same key. The bulletin does not name the devices.

**Why this mistake is easy to make.** Every APEX has its own keys, and the keys are spread over the whole tree. The maker must name a replacement for each one. The signing program checks that every file has a key. It does not check whether that key is still a test key, and it does not warn. Its option for the default keys replaces only the keys that it knows. In Android 17 this list does not contain the `nfc` key, for example. The CTS looks for known test keys on a device, but the report on CVE-2023-45779 found that its list was not complete at that time. According to the same report, Google has corrected the CTS since then.

**The fingerprint is a label, not a proof.** The signing program itself changes the text `test-keys` in the fingerprint to `release-keys`. It does this even if some files keep their test keys. All seven devices in the report from 2023 had a fingerprint that ended in `user/release-keys`. To know which key signed a file, you must look at the file.

**A private release key is as dangerous as a test key when it leaks.** At the end of 2022, Google reported malware that was signed with the real `platform` keys of several device makers.

**A `userdebug` build does not belong on a sold device.** `adb` is on, it asks no question by default, and it can give a root shell. Several other checks are also weaker on such a build, for example the limits for apps signed with the `platform` key.

**A check in the source is not always a check on the device.** The flag `block_null_action_intents` from this chapter is a security feature. A reader who sees only the code could believe that Android 17 blocks these intents. When you study a protection in the source code, look up its flag as well.

## Check your understanding

1. The manifest has an entry with `name="platform/build"` and `path="build/make"`. Which of the two do you use to find a file in the tree? Which one do you use to find the repository on the server?
2. A friend searches the Android 17 tree for the source code of the Linux scheduler and finds nothing. Why? Where should they look?
3. You see a process named `zygote64`, but there is no program with this name on the device. Explain how you find its source code.
4. A module is in the tree and it compiles without errors. But the program is not on the device. Which file do you look at first, and why?
5. An `Android.bp` file contains `vendor: true`. Where is the module installed? Where would it go without this line?
6. Soong does not run the compiler. What does it do instead? Which program runs the compiler in Android 17?
7. `dex2oat` runs on the build machine and on the device. Which code does it compile in each place?
8. You read a new permission check in the Android 17 source code. It is inside `if (Flags.newCheck())`. What must you look up before you can say that Android 17 performs this check?
9. An attacker connects a cable to a phone with a `userdebug` build. Name three things that are possible here and not possible on a `user` build.
10. A device has a fingerprint that ends in `user/release-keys`. What does this tell you? What does it not prove?
11. A phone with Android 17 and a `user` build has a Settings app that is signed with the `platform` test key. Describe the attack that still works, and the attack that worked only on older versions.

## Sources

Documentation:

- Source control tools: <https://source.android.com/docs/setup/download/source-control-tools>
- Set up for AOSP development, with the hardware requirements: <https://source.android.com/docs/setup/start/requirements>
- Download the Android source: <https://source.android.com/docs/setup/download>
- Build Android: <https://source.android.com/docs/setup/build/building>
- Convert from Make to Soong: <https://source.android.com/docs/setup/build/make-to-soong>
- Add a new device, with the build variants: <https://source.android.com/docs/setup/create/new-device>
- Build numbers and tags: <https://source.android.com/docs/setup/reference/build-numbers>
- Build kernels: <https://source.android.com/docs/setup/build/building-kernels>
- Android common kernels, with the supported versions: <https://source.android.com/docs/core/architecture/kernel/android-common>
- Mainline modules: <https://source.android.com/docs/core/ota/modular-system>
- Dexpreopt: <https://source.android.com/docs/core/runtime/configure>
- Feature launch flags: <https://source.android.com/docs/setup/build/feature-flagging>
- Sign builds for release: <https://source.android.com/docs/core/ota/sign_builds>
- APEX: <https://source.android.com/docs/core/ota/apex>
- Signature permission allowlist: <https://source.android.com/docs/core/permissions/signature-permission-allowlist>
- Trusty: <https://source.android.com/docs/security/features/trusty>
- Cuttlefish: <https://source.android.com/docs/devices/cuttlefish>
- Compatibility Definition Document for Android 17: <https://source.android.com/docs/compatibility/17/android-17-cdd>
- Siso: <https://chromium.googlesource.com/build/+/refs/heads/main/siso/README.md>

Security reports:

- Meta Red Team X on CVE-2023-45779: <https://rtx.meta.security/exploitation/2024/01/30/Android-vendors-APEX-test-keys.html>
- Android security bulletin, December 2023: <https://source.android.com/docs/security/bulletin/2023-12-01>
- Android security bulletin, March 2026, with CVE-2025-48613: <https://source.android.com/docs/security/bulletin/2026/2026-03-01>
- The Register on the platform keys that were used for malware, December 2022: <https://www.theregister.com/2022/12/05/compromised_android_keys/>

Places in the source tree, on the branch `android17-release`:

- `default.xml` in the repository `platform/manifest`: the manifest.
- `build/soong/README.md` and `build/soong/docs/soong_only.md`: Soong and Soong-only builds.
- `build/soong/ui/build/build.go`: the order of the steps of a build.
- `build/soong/ui/build/config.go`: the choice of Siso as the default.
- `build/soong/ui/build/sandbox_linux.go`: the sandbox around the build.
- `build/soong/android/paths.go`: the choice of the partition.
- `build/soong/scripts/gen_build_prop.py`: the properties of the three variants.
- `build/make/target/product/base_system.mk`: the basic package list for `system`.
- `build/make/target/product/security/`: the test keys for APKs.
- `build/make/tools/releasetools/sign_target_files_apks.py`: the signing program.
- `build/release/`: the release configurations and the flag values.
- `packages/modules/adb/daemon/main.cpp`: how `adbd` gives up root.
- `system/core/init/selinux.cpp`: how `init` selects the SELinux mode.
- `frameworks/base/core/java/com/android/internal/os/ZygoteInit.java`: the arguments for `system_server`.
- `frameworks/base/services/core/java/com/android/server/pm/ReconcilePackageUtils.java`: the limits for apps signed with the `platform` key.

Notes on differences between the sources:

- The numbers of repositories and flags were counted for this chapter from the manifest and from the files in `build/release/`. They are not official numbers.
- The official build page names Ninja and does not mention Siso. The statement that Siso is the default comes from the source code.
- The official page on signing lists five keys for APKs. The directory in Android 17 contains eight, and one more that is used only by CTS tests.
- The official build page still uses a Pixel phone as an example of a product. The manifest of Android 17 does not contain this product.
- The original Google report on the leaked `platform` keys could not be opened. Its content was read through the news article listed above.
