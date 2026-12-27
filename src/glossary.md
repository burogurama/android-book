# Glossary

Terms are added here when a chapter first explains them.

**aconfig**. The build tool that turns the declaration of a feature launch flag into code. See [The source tree and the build](map/the-source-tree-and-the-build.md).

**AIDL** (Android Interface Definition Language). The language used to describe an interface that is called through Binder. It is used for system services and for HALs.

**Android.bp**. A file that describes the modules of one directory for the build system Soong. See [The source tree and the build](map/the-source-tree-and-the-build.md).

**AOSP** (Android Open Source Project). The public source code of Android, and the project that publishes it. See [What Android is](map/what-android-is.md).

**AP** (application processor). The group of processor cores in the SoC that runs Android.

**APEX**. A package format for a system component. It holds a small file system image, which is mounted under `/apex` at boot. It lets one component be updated alone.

**API level**. A whole number that names one version of the interface Android gives to apps. It goes up by one with each major release. A minor release in between adds a second number, for example 36.1. See [What Android is](map/what-android-is.md).

**ART** (Android Runtime). The virtual machine that runs app code on Android. It replaced the older Dalvik virtual machine in Android 5.0.

**Baseband**. Another name for the modem. It is a processor with its own firmware that handles the connection to the mobile network.

**Binder**. Android's mechanism for one process to call a function in another process. It has a part inside the kernel (the Binder driver) and a part in user space.

**Binderized HAL**. A HAL that runs in its own process and is called through Binder.

**Bionic**. Android's C library. It does the job that glibc does on a desktop Linux system.

**Boot ROM**. The first program the processor runs after power on. It is stored in read-only memory inside the SoC and cannot be changed.

**Bootloader**. The program that the boot ROM loads. It prepares the hardware, loads the kernel, and starts it.

**BTI** (Branch Target Identification). A processor feature. A jump through a pointer can only go to places that the compiler marked.

**Build variant**. One of `user`, `userdebug`, and `eng`. It decides how open a build is for debugging. See [The source tree and the build](map/the-source-tree-and-the-build.md).

**CDD** (Compatibility Definition Document). The document that lists what a device must do to be called compatible with Android.

**CTS** (Compatibility Test Suite). The set of automatic tests that checks a device against the CDD.

**Cuttlefish**. A virtual Android device that runs on a Linux computer.

**D8 and R8**. Two compilers that translate Java class files to DEX code. R8 also removes code that is never used.

**Daemon**. A program that runs in the background for the whole time the system is up.

**Device tree**. A description of the hardware that the bootloader gives to the kernel. The kernel uses it to find the right driver for each unit. See [The hardware under Android](boot/the-hardware-under-android.md).

**DEX** (Dalvik Executable). The file format that holds compiled app code. ART runs DEX code.

**dex2oat**. The compiler of ART. It translates DEX code to machine code. It runs on the build machine and on the device.

**Dexpreopt**. Running `dex2oat` during the build. Preinstalled code is then checked, and all of it or parts of it translated to machine code, before the device starts for the first time.

**DMA** (direct memory access). A unit such as the GPU or the modem reads or writes RAM without using a processor core.

**Domain** (SELinux). The label that SELinux gives to a process. The SELinux policy says what each domain is allowed to do.

**DTB and DTBO** (device tree blob, device tree blob for overlay). The binary form of a device tree, and of an overlay that adds to it or changes it.

**Dynamic linker**. The program that loads shared libraries when a process starts.

**Enforcing and permissive** (SELinux). The two modes of SELinux. In enforcing mode it blocks what the policy does not allow. In permissive mode it only writes a message to the log.

**Exception level**. One of the up to four privilege levels of an ARM 64-bit processor, from EL0 for apps to EL3 for the secure monitor. See [The hardware under Android](boot/the-hardware-under-android.md).

**Feature launch flag**. A switch in the code that turns a feature on or off. Its value comes from the release configuration. See [The source tree and the build](map/the-source-tree-and-the-build.md).

**Fingerprint** (build). A line of text that identifies one build. It ends with the build variant and the kind of keys that signed the build.

**Firmware**. The software of a processor other than the application processor, and the software that starts the device.

**Fuse**. A bit inside the SoC that can be changed only once. Fuses hold the root of trust and the hardware unique key.

**GKI** (Generic Kernel Image). The part of the kernel that Google builds and that is the same for all devices with the same kernel version.

**GMS** (Google Mobile Services). Google's closed-source apps and services, such as Google Play Store and Google Play services. They are not part of AOSP.

**HAL** (Hardware Abstraction Layer). A piece of code, written by the hardware maker, that sits between Android and one kind of hardware and gives Android a standard interface to it.

**HIDL** (HAL Interface Definition Language). The older language for describing HAL interfaces, used from Android 8. It is deprecated, and AIDL replaces it.

**HUK** (hardware unique key). A secret key inside the SoC that is different on every device. Other keys are calculated from it.

**Hypervisor**. A program that has more rights than the kernel. It keeps virtual machines apart. Android's hypervisor is pKVM.

**IOMMU**. A memory management unit for units that use DMA. It limits which memory they can reach. ARM's version is named SMMU.

**Kati**. A program that reads makefiles and writes a Ninja file.

**Launcher**. The app that draws the home screen and starts other apps when the user taps their icons.

**MAC** (message authentication code). A short value calculated from a message and a secret key. It proves that the message comes from somebody who has the key, and that nobody changed it.

**Manifest**. A word with two meanings. The `repo` manifest is the list of all repositories of the source tree. The app manifest is the description file inside an app.

**MMIO** (memory-mapped I/O). A core controls a unit of the hardware by reading and writing special memory addresses.

**MMU** (memory management unit). The part of a processor core that translates virtual addresses to physical addresses and checks the access rights.

**Module** (build). One thing that the build can make, such as a program, a library, or an app. It is described in an `Android.bp` file. It is not the same as a kernel module or a Mainline module.

**MTE** (Memory Tagging Extension). A processor feature that gives every 16 bytes of memory a tag. An access with the wrong tag stops the program.

**Native code**. Code compiled to machine code for the processor, written in C, C++, or Rust. It does not run in the virtual machine.

**Ninja file**. A list of build commands, each one with its input files and output files. The programs Ninja and Siso can run it.

**Non-SDK interface**. A class or method inside the framework that is not part of the public Android API. Normal apps are blocked from using it.

**OEM** (Original Equipment Manufacturer). The company that makes and sells the device, for example Samsung or Xiaomi.

**OTA package** (over the air). The file that a device downloads to update its system.

**PAC** (Pointer Authentication Code). A processor feature that adds a short signature to a pointer, so that a changed pointer is noticed.

**PAN and PXN** (Privileged Access Never, Privileged Execute Never). Processor features that keep the kernel from using the memory of a process by accident, and from executing code in it.

**Partition**. A fixed region of the storage that holds one file system or one image.

**pKVM** (protected kernel-based virtual machine). Android's hypervisor. It can protect virtual machines even from the Android kernel.

**Platform key**. The key that signs the package `android` and the core parts of the system. Apps signed with it can get rights that other apps cannot get. See [The source tree and the build](map/the-source-tree-and-the-build.md).

**PMIC** (power management integrated circuit). The chip that supplies the right voltage to the other parts of the device.

**PSCI** (Power State Coordination Interface). The standard requests that a kernel sends to the firmware to turn processor cores on and off.

**QPR** (Quarterly Platform Release). An update of the system between two main Android versions.

**Release configuration**. The set of values for all flags of one build. See [The source tree and the build](map/the-source-tree-and-the-build.md).

**Release keys**. The secret keys of a device maker. They replace the test keys before a device is sold.

**Replay attack**. An attacker stores a valid old message or old data and uses it again later.

**repo**. Google's tool that puts many Git repositories together into one source tree.

**Rollback protection**. The device stores the lowest software version that it accepts, so that nobody can install an older version with known bugs.

**RPMB** (Replay Protected Memory Block). A small area in the storage chip that accepts only signed writes and that cannot be set back to old data. See [The hardware under Android](boot/the-hardware-under-android.md).

**seccomp**. A kernel feature that limits which system calls a process may use.

**Secure element**. A processor that is used only for secrets, with its own memory and storage.

**Secure monitor**. The program at the highest privilege level. It switches the processor between the normal world and the secure world.

**SELinux**. A kernel feature that checks every access against a central policy, on top of the normal UID checks. It also limits processes that run as root.

**servicemanager**. The daemon that keeps the directory of Binder services. A process asks it for a service by name.

**Siso**. The program that runs the build commands. It replaced Ninja as the default in Android 17.

**SoC** (System on a Chip). The main chip of a phone. It holds the processor cores, the graphics processor, the modem, and more in one package.

**Soong**. Android's build system. It reads the `Android.bp` files and writes a Ninja file. See [The source tree and the build](map/the-source-tree-and-the-build.md).

**Source tree**. The directory that contains the source code of Android, made from many Git repositories.

**StrongBox**. Android's name for a key store in a secure element.

**SurfaceFlinger**. The system service that combines the images drawn by all apps into the final image on the screen.

**System API**. Framework methods marked `@SystemApi`. Only preinstalled privileged apps can use them.

**System property**. A named value that processes can read. Properties whose names start with `ro.` cannot be changed after they are set.

**system_server**. The process that hosts most of Android's system services.

**System UI**. The privileged app that draws the status bar, the notification shade, and the lock screen.

**Target files**. A `.zip` file with the content of all partitions of a build. It is used to sign the build and to make images and OTA packages.

**TEE** (Trusted Execution Environment). A small operating system that runs in the secure world of the processor, beside Android. It keeps keys and other secrets.

**Test keys**. The keys that are part of AOSP. The build signs with them by default. The private keys are public, so a sold device must not use them.

**Trunk stable**. Google's way of developing all versions of Android on one branch, with unfinished features switched off by flags.

**Trust boundary**. A place where data or a request goes from a less trusted side to a more trusted side, so a check must happen there.

**Trusty**. A secure operating system from Google that can run as the TEE.

**TrustZone**. The ARM processor feature that provides two separate states, the normal world and the secure world.

**UFS** (Universal Flash Storage). A standard for connecting flash storage to an SoC. An older standard is eMMC.

**UID** (user ID). The number the Linux kernel uses to identify a user. Android gives each app its own UID.

**Verified Boot**. The chain of checks at boot, where each program checks the signature of the next one before running it.

**Zygote**. The process that every app process is copied from.
