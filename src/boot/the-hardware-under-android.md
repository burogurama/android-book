# The hardware under Android

## Questions this chapter answers

- What is inside the SoC, and what is on the board around it?
- Which privilege levels does an ARM 64-bit processor have, and which software runs at each one?
- How does the hardware control access to memory, for processes and for units like the GPU and the modem?
- Which other processors in a phone run their own software, and what does this mean for security?
- How is the flash storage built, and what is special about its replay-protected part?
- Where does the hardware keep secrets, and facts that cannot change?
- How does the kernel learn which hardware it runs on?
- Which processor features make attacks harder?
- What does the CDD require from the hardware?

This chapter describes the parts of the hardware that the rest of the book depends on. It is not a full description of a phone. Each topic is here because a later chapter needs it.

The example device is the Pixel 6. Its SoC has the name GS101, and Google sells it as "Tensor". The reason for this choice is practical. The Linux kernel contains a public description of this chip, so the details in this chapter can be checked.

Some paths in this chapter start with `arch/`, `drivers/`, or `include/`. These files are in the kernel tree, not in the platform tree. Chapter 3 explained why the two trees are separate. The branch is `android17-6.18`.

## The SoC and the board around it

Chapter 2 introduced the SoC, one chip that holds many parts. The SoC and all other chips are fixed on a circuit board, which this chapter calls the **board**.

```text
  +------------------------------ SoC ------------------------------+
  |                                                                 |
  |  Application processor           Other processors               |
  |  +-------------------------+     +---------------------------+  |
  |  | big    middle   small   |     | camera, video, AI, power, |  |
  |  | cores  cores    cores   |     | often the modem           |  |
  |  +-------------------------+     +---------------------------+  |
  |                                                                 |
  |  GPU     Memory         Storage        USB and other            |
  |          controller     controller     connections              |
  +-------------|---------------|---------------|-------------------+
                |               |               |
               RAM        flash storage    other chips: power supply,
                                           secure element, Wi-Fi,
                                           sensors, cameras, screen
```

### The processor cores

Android runs on the main group of processor cores. This group is named the **application processor**, or **AP**. Its cores are not all equal. The Pixel 6 has eight cores of three kinds:

| Number of cores | Type | Relative speed | Relative power use |
|---|---|---|---|
| 4 | Cortex-A55 | 250 | 70 |
| 2 | Cortex-A76 | 620 | 284 |
| 2 | Cortex-X1 | 1024 | 650 |

The numbers come from the chip's description in the kernel, `arch/arm64/boot/dts/exynos/google/gs101.dtsi`. They compare the cores at the same clock speed, and the power use also at the same voltage. A small core does about a quarter of the work of a big core. But it needs only about a ninth of the power. This is why a phone has both kinds. Work that nobody waits for can run on the small cores. Work that the user waits for can run on the big ones. The kernel decides which work goes where. Part III explains how.

### The units around the cores

The SoC also contains units that are not processor cores. The GPU draws. A **controller** handles one kind of connection, such as the RAM, the storage, or USB.

A core talks to such a unit through memory addresses. Each unit has its own range of addresses. When a core writes to an address in this range, the value does not go to the RAM. It goes to the unit, as a command. This is named **memory-mapped I/O**, or **MMIO**. On the Pixel 6, for example, the storage controller starts at the address `0x14700000`.

### The chips outside the SoC

Some parts are separate chips on the board. The RAM and the flash storage are chips of their own. So is the chip that supplies the right voltage to every other part. It is named the **PMIC**, the power management integrated circuit. The modem can be inside the SoC, or it can be a chip of its own.

## Privilege levels in the processor

You know two processor modes from other systems: user mode and kernel mode. An ARM 64-bit processor has up to four levels. They are named **exception levels**, and their names are EL0, EL1, EL2, and EL3. A higher number means more rights.

Chapter 2 also introduced two worlds, the normal world and the secure world. The levels EL0, EL1, and EL2 exist in both worlds. EL3 exists only once, on the secure side.

| Level | Normal world | Secure world |
|---|---|---|
| EL0 | All apps, daemons, and HALs. | Small programs, named trusted applications. |
| EL1 | The Linux kernel. | The operating system of the TEE, for example Trusty. |
| EL2 | A hypervisor, if the device uses one. | A manager that separates parts of the secure world. Only newer processors have this level. |
| EL3 | Not available here. | The secure monitor. |

Two names in this table are new.

- A **hypervisor** is a program that has more rights than the operating system. It keeps virtual machines apart. Android's hypervisor is **pKVM**, the protected kernel-based virtual machine.
- The **secure monitor** is a small program that switches the processor between the two worlds. It is part of the firmware that starts the device.

### A higher level controls the lower ones

The kernel at EL1 decides which memory an app at EL0 can see. The hypervisor at EL2 decides which memory the kernel can see. The secure monitor at EL3 decides which world runs. A lower level cannot read or change the settings of a higher level.

This has a consequence that is easy to miss. The Linux kernel is not the highest authority on a phone. There can be two levels above it, and the secure world beside it.

### How the processor changes the level

The processor moves to a higher level only through an **exception**. An exception stops the program that is running. The processor then continues at an address that the higher level has chosen before. So a program at a lower level can ask for a service, but it cannot choose which code runs at the higher level.

An interrupt from a device is one kind of exception. Three instructions cause an exception on purpose:

| Instruction | Goes to | What it is used for |
|---|---|---|
| `svc` | EL1 | A system call from a process to the kernel. |
| `hvc` | EL2 | A request from the kernel to the hypervisor. |
| `smc` | EL3 | A request from the kernel to the secure monitor. |

### Example: turning a core off

The Linux kernel cannot turn a processor core on or off by itself. The description of the Pixel 6 chip contains these lines:

```text
psci {
    compatible = "arm,psci-1.0";
    method = "smc";
};
```

**PSCI** means Power State Coordination Interface. It is a standard set of requests for this job. The line `method = "smc"` tells the kernel to send the requests with the instruction `smc`. So each time a core goes into a deep sleep, the kernel asks the firmware at EL3 to do it.

### Example: calling the TEE

The TEE is not a separate processor. It runs on the same cores as Android, but at a different time. When Android needs the TEE, a kernel driver executes `smc`. The secure monitor stores the state of the normal world and switches the core to the secure world. The TEE does its work on this core. Then the secure monitor switches back.

### Example: a kernel that gives up rights

On a device with pKVM, the bootloader starts the kernel at EL2. The kernel first installs the hypervisor there. Then it moves itself down to EL1. From this moment the hypervisor no longer trusts the kernel. Even if an attacker takes over the kernel later, the hypervisor keeps its own memory and the protected virtual machines safe. Part X covers pKVM.

## Who may access which memory

### Processes: the MMU

Here is a short reminder. A process uses virtual addresses. The **MMU**, the memory management unit, is the part of a core that translates them to physical addresses. It uses page tables, and the kernel writes these tables. Each entry also says whether the page can be read, written, or executed, and whether EL0 may use it.

Two facts are specific to Android.

**The size of the address space.** The generic kernel of Android 17 is configured for virtual addresses of 39 bits. So a process can have at most 512 GB of virtual address space.

**The size of a page.** For many years this was always 4 KB. ARM processors can also use pages of 16 KB. Since Android 15, AOSP can be built for them. A larger page uses more memory, because the kernel rounds every request up to a full page. But it makes the system faster. Part III covers this.

### The kernel: a second translation

When a hypervisor runs at EL2, the MMU can translate every address two times. The first translation uses the tables of the kernel. The second one uses tables that only the hypervisor can change. So the hypervisor can hide a page of RAM from the kernel. The kernel cannot undo this, because it has no access to these tables.

### Units that access memory on their own

The MMU is a part of the processor cores. It checks only what the cores do. But the GPU, the modem, the camera, and the storage controller also read and write RAM. They do this directly, without a core. This is named **DMA**, direct memory access. It saves time, because no core has to copy the data.

It is also a danger. Suppose a unit can use every physical address. Then whoever controls this unit can read and change the memory of the kernel. The page tables of the cores do not stop this, because the access never goes through them.

The solution is a second kind of MMU for these units. Its general name is **IOMMU**. ARM's version is the **SMMU**, the System Memory Management Unit. Each unit gets its own tables, and it can reach only the pages that are in them.

```text
   Processor cores ----->  MMU   -----+
                                      |
   GPU             ----->  SMMU  -----+----->  RAM
                                      |
   Modem           ----->  SMMU  -----+
```

Not every phone has this protection for every unit. The CDD only recommends it. pKVM is stricter. It needs an IOMMU for every unit that can do DMA. Without it, the kernel could tell a unit to read a page that the hypervisor has hidden.

### The secure world

The memory of the secure world is separated by the hardware as well. During the boot, the firmware marks a region of the RAM as secure. After that, the hardware refuses every access to this region from the normal world. This also holds for the kernel.

### Reserved memory is not protected memory

The description of a chip also lists regions of the RAM that Linux must leave alone. This is one from the Pixel 6:

```text
tpu_fw_reserved: tpu-fw@93000000 {
    reg = <0x0 0x93000000 0x1000000>;
    no-map;
};
```

It reserves 16 MB for the software of the AI processor. The word `no-map` tells Linux not to use this region.

Be careful with such entries. They are an instruction to Linux, and Linux follows it. They do not stop anybody. An attacker who controls the kernel can ignore them. Only the hardware can stop such an access: the second translation of a hypervisor, the marking as secure memory, or an IOMMU.

## Other processors with their own software

The application processor is only one of many processors in a phone. The others each do one special job. The software that runs on them is named **firmware**. Many of them run a small operating system of their own.

| Processor | Its job | Who can send it data |
|---|---|---|
| Modem, also named baseband | Calls, messages, mobile data | The mobile network, and everybody who can imitate one |
| Wi-Fi and Bluetooth | Radio over short distances | Every device nearby |
| GPU | Drawing | Every app, through the driver in the kernel |
| Image and video processors | Pictures and video | The camera, and files from any source |
| Power controller | Voltage, clocks, and sleep | The kernel |

Linux does not run these processors. It talks to them. The power controller of the Pixel 6 is an example. The kernel's documentation says that this controller and Linux "regard each other as independent hardware component and communicate with each other using mailbox messages and shared memory".

The firmware is stored in the flash storage together with the rest of the system. Some devices have a special partition named `radio` for the software of the modem. During the boot, the firmware is loaded and the processors are started.

### Why these processors matter for security

**They receive data from strangers.** The modem processes messages from the mobile network before Android sees them. The user does not have to do anything. An attacker can also set up a false base station and send messages to phones nearby.

**They often have weaker protection than Android.** In 2024 Google pointed to reports by security researchers which say that "most basebands lack exploit mitigations commonly deployed elsewhere". An exploit mitigation is a protection that makes it harder to use a bug for an attack.

A case from 2023 shows the result. Project Zero, a security team at Google, reported eighteen vulnerabilities in Exynos modems from Samsung. The four worst ones let an attacker take over the modem through the internet. The attacker needed only the phone number of the victim, and the victim did not have to do anything.

An attacker who controls the modem does not control Android yet. There is one more boundary. To cross it, the attacker needs one of two things:

- DMA that no IOMMU limits, so that the modem can write into the memory of the kernel, or
- a second bug, in the Android code that reads the messages from the modem.

## The flash storage

### How flash memory works

**Flash memory** keeps its data without power. It has two properties that make it different from a magnetic disk.

1. Data cannot be overwritten directly. A whole block must be erased first. Such a block is large. The kernel documentation gives 128 KB as a typical size.
2. Each block can be erased only a limited number of times. For one common type, the same documentation gives 1,000 to 10,000 times.

The storage chip of a phone hides these properties. It contains a small controller of its own. This controller spreads the writes over all blocks, so that no block wears out early. It also keeps a table that says where each piece of data is at the moment. To the kernel, the chip looks like a simple disk with numbered blocks.

This has a consequence for security. When a file is overwritten, the new data goes to a different block. The old data can stay in the chip for some time. So overwriting is not a reliable way to delete something from flash. Part X explains how Android solves this with encryption.

### eMMC and UFS

Two standards define how the storage chip is connected. **eMMC** is the older one. **UFS**, Universal Flash Storage, is the newer and faster one.

The space in a chip is divided into areas that look like separate disks. In UFS they are named **logical units**. The partitions from chapter 2 are inside such units. A few units have a special job. One is for the bootloader. Another one is the RPMB, which the next section explains.

The storage controller in the SoC can also encrypt. It encrypts the data on the way to the chip and decrypts it on the way back. This is named **inline encryption**. Part X covers how Android uses it.

### RPMB: storage that cannot be turned back

Here is the problem that RPMB solves. The TEE counts how many times somebody entered a wrong PIN. It must store this counter, but it has no storage of its own. It has to use the same storage chip as Android, and Linux controls this chip.

The TEE can encrypt and sign its data. Then Linux cannot read it or change it. But Linux can still do one thing. It can make a copy of the data when the counter is low. Later it writes the old copy back. The signature is still correct, because the TEE made it. Now the counter is low again, and an attacker can try PINs without a limit. This is named a **replay attack**.

The **RPMB**, the Replay Protected Memory Block, is a small separate area in the storage chip that prevents this. It works like this:

1. During production, a secret key is written into the storage chip. This is possible only once. The TEE knows the same key. Linux does not.
2. The chip has a **write counter**. It goes up by one with every write, and it can never go down.
3. To write, the TEE sends the data, the current value of the write counter, and a **MAC**. A MAC, a message authentication code, is a short value that is calculated from a message and a secret key. Only somebody who knows the key can calculate it.
4. The chip calculates the MAC again. It accepts the write only if the MAC and the write counter are both correct.
5. To read, the TEE sends a random number. The chip puts the same number into its answer and adds a MAC. So Linux cannot answer with an old message.

```text
   TEE                      Linux                    Storage chip
   (has the key)            (has no key)             (has the key)
    |                         |                           |
    |-- data, counter, MAC -->|-------------------------->|
    |                         |            Is the MAC right?
    |                         |            Is the counter right?
    |                         |            Then write, and add 1
    |<------------------------|<------------ result, MAC -|
```

Linux still carries every message, because the driver for the storage is in Linux. But it cannot create a valid message, and it cannot use an old one again. It can only refuse to deliver a message.

RPMB does not keep data secret. It only proves that the data is real and current. If the data must also be secret, the TEE has to encrypt it before it sends it.

The AOSP documentation names the counter for failed PIN attempts as a use for RPMB.

## Secrets, and facts that cannot change

Some information must be there before any software can be trusted. It has to be in the hardware itself.

### Fuses

A **fuse** is a bit inside the SoC that can be changed only once. After that, it keeps its value forever. The maker of the device sets the fuses during production. They typically hold three kinds of information.

- **The hash of a public key.** This is the root of trust for the boot. The first program in the chip uses it to check the next program. The next chapter continues from here.
- **A secret key that is different on every device.** Its general name is the **hardware unique key**, or **HUK**. The device calculates many other keys from it. In the best case, no software can ever read this key, not even the software in the TEE. Software can only ask a special unit of the chip to use it.
- **Settings.** One example is whether the chip starts only signed software.

The HUK binds data to one device. If a key is calculated from the HUK, only this device can calculate it again. An attacker can remove the storage chip and copy everything in it. But the copy is useless, because the HUK is still inside the SoC.

Fuses also have a weakness. A mistake in them cannot be corrected. Suppose the private key that belongs to the root of trust is stolen. Then the maker cannot simply put a new key into the devices that were already sold.

### Version numbers that only go up

A device can also store the lowest software version that it still accepts. This is named **rollback protection**. It stops an attacker who wants to install an old version with a known bug. The old version has a correct signature, so the signature alone does not stop it.

A real example is the update for the Pixel 6 from May 2025. It raised this number for the bootloader. Google warned the owners that they "won't be able to flash and boot older Android 15 builds" after the update.

### The secure element

The TEE shares the cores, the caches, and the RAM with Android. The hardware keeps them apart, but some attacks use exactly this sharing. For example, they measure how long the TEE needs for a calculation, or they disturb the hardware from outside.

A **secure element** is a processor that is used only for secrets, and that shares as little as possible with the rest of the phone. Android's name for a key store in such a processor is **StrongBox**. The CDD lists what it needs. The most important points are:

- a processor that shares no cache, no RAM, and no other core parts with the application processor,
- a clock that Android cannot influence,
- a source of real random numbers,
- protection against physical attacks, and against measuring its power use, timing, or radiation,
- secure storage of its own.

An example is the Titan M chip, which Google introduced with the Pixel 3 in 2018. It has its own ARM processor core and only 64 KB of RAM. It stores the lock state and the version numbers for Verified Boot. It also keeps secrets, and it limits the number of wrong attempts to get them. It is connected directly to the side buttons of the phone. So software in Android cannot pretend that the user pressed a button.

| | TEE | Secure element |
|---|---|---|
| Processor | The same cores as Android | Its own |
| Memory | A part of the RAM, separated by hardware | Its own |
| Safe if the Android kernel is taken over | Yes, by design | Yes, by design |
| Built to resist physical attacks | No | Yes |
| Speed | Fast | Slower, and fewer operations at a time |

## How the kernel learns about the hardware

On a PC, many devices can tell the kernel what they are. A USB device, for example, sends an identification number. The units inside an SoC cannot do this. Nothing at the address `0x14700000` says "I am a storage controller". Somebody must tell the kernel.

This is the job of the **device tree**. It is a text that describes the hardware as a tree of nodes. It is compiled to a binary file, the **device tree blob**, or **DTB**. The bootloader must give this file to the kernel when it starts it.

This is a part of the node for the storage controller of the Pixel 6:

```text
ufs_0: ufs@14700000 {
    compatible = "google,gs101-ufs";
    reg = <0x14700000 0x200>,
    ...
    interrupts = <GIC_SPI 532 IRQ_TYPE_LEVEL_HIGH 0>;
    ...
    status = "disabled";
};
```

- `compatible` names the kind of hardware. The kernel looks for a driver that contains the same name. Here it finds `drivers/ufs/host/ufs-exynos.c`, which has the entry `{ .compatible = "google,gs101-ufs", ... }`. This is how a unit and its driver come together.
- `reg` gives the addresses of the unit.
- `interrupts` gives the number of the interrupt that the unit uses.
- `status` is `"disabled"` in this file, because the file describes the chip and not a phone. The file for the phone switches the unit on.

The description is split into three files, one for each level:

| File | What it describes |
|---|---|
| `gs101.dtsi` | The chip. It is the same in every phone with this chip. |
| `gs101-pixel-common.dtsi` | The parts that all Pixel phones with this chip share, for example the buttons and the power supply. |
| `gs101-oriole.dts` | The Pixel 6 alone. "Oriole" is its internal name. The file contains, for example, the size of the screen, 1080 by 2400. |

The chip and the phone often come from different companies. So Android supports **device tree overlays**. An overlay is a small tree that adds nodes to the main tree, or changes them. The device maker puts it on a separate partition named `dtbo`. The bootloader joins both parts before it starts the kernel.

The kernel believes what the device tree says. It has no way to check it. So the device tree must be protected like the kernel itself. The chapter on Verified Boot covers this.

## Processor features that make attacks harder

Many attacks on native code start with a memory error. The program writes behind the end of a buffer, or it uses memory that it has already freed. The attacker uses this error to change what the program does next. Newer ARM processors have features that disturb such an attack at different steps.

### Keeping the kernel out of app memory: PXN and PAN

An app controls the content of its own memory. An attacker can put prepared code or data there, and then use a bug in the kernel to make the kernel use it.

**PXN** means Privileged Execute Never. With it, the kernel cannot execute code from the memory of a process. **PAN** means Privileged Access Never. With it, the kernel cannot read or write the memory of a process by accident. When the kernel has a good reason to copy data from a process, it must switch this protection off for a short time.

### Signed pointers: PAC

A classic attack overwrites a return address. When the function ends, the processor jumps to an address that the attacker chose.

**PAC** means Pointer Authentication Code. The processor calculates a short signature from the pointer, a second value such as the stack pointer, and a secret key. It stores the signature in the upper bits of the pointer, which are not used for the address. Before the program uses the pointer, the processor checks the signature. If an attacker changed the pointer, the check fails.

There is a detail that is special to Android. The kernel gives a process new random keys when the process calls `exec`. It does not change them after `fork`. All apps are made by `fork` from zygote, and they normally do not call `exec`. The code of zygote, of `fork` in Bionic, and of ART does not set new keys either. So all apps, and `system_server` too, use the same keys as zygote. A signature that is valid in one app is also valid in another one. This makes PAC weaker between apps than its description suggests.

### Marked jump targets: BTI

**BTI** means Branch Target Identification. An attacker often lets the program jump into the middle of a function. With BTI, a jump through a pointer can only go to a special instruction. The compiler puts this instruction only at places where such a jump is allowed. A jump to any other place stops the program.

### Tagged memory: MTE

**MTE** means Memory Tagging Extension. It finds the memory error itself, which is the first step of such an attack.

Every piece of memory of 16 bytes has a tag, a number of 4 bits. A pointer to this memory carries the same tag in its upper bits. On each access, the processor compares the two tags. If they differ, the access is an error.

The tags are chosen by the memory allocator, the code behind `malloc`. When memory is freed, it gets a new tag, so an old pointer normally no longer fits. For neighbouring pieces of memory, Android's allocator has two modes. In the first mode, neighbours always have different tags. Then a write that runs over into the next piece is always found. In the second mode, all tags are random. Then MTE finds about 93 percent of both kinds of errors.

MTE cannot find every error. There are only 16 different tags, so a wrong access can have the right tag by chance.

MTE has a precise mode and a fast mode. In the **synchronous** mode, the program stops at the wrong access. In the **asynchronous** mode it stops a little later, at the next entry into the kernel. This costs less time.

### Where Android 17 uses them

These features need the right processor, and they also need software that uses them.

- **PXN and PAN** are required by the CDD for all devices that were first sold with Android 9 or later. If the processor does not have them, the kernel must do the same in software.
- **PAC and BTI** need extra instructions in the code. The build adds them to the native code of the system only if the device configuration selects a processor version that has these features, for example `armv9-a`. The basic configuration in AOSP, `armv8-a`, does not add them. On an older processor, the extra instructions do nothing.
- **MTE** is switched on for single processes. The AOSP documentation names `system_server`, most daemons for the network, and the Bluetooth and NFC services. Zygote has it as well, so that apps can ask for it in their manifest. The first phones on Google's list of devices with MTE are the models of the Pixel 8. The generic kernel of Android 17 also contains the support to protect its own memory with MTE.

Part X describes these protections again, together with the ones that exist only in software.

## What the CDD requires

The CDD uses fixed words for its rules. **MUST** is a requirement. A device that does not fulfil it is not compatible. **STRONGLY RECOMMENDED** and **SHOULD** are advice. A device can ignore them and still be compatible.

| Hardware feature | Word in the CDD for Android 17 |
|---|---|
| Support for at least one processor type from a fixed list, such as `arm64-v8a` or `x86-64` | MUST |
| A hardware key that cannot be changed, as the start of Verified Boot | MUST |
| Storage in which Android cannot change data without being noticed, for the lock state and the lowest accepted version | MUST |
| An isolated environment for keys, and for checking the PIN on a phone | MUST |
| No execution of app memory by the kernel, and no accidental access to it | MUST |
| At least 1,280 MB of RAM for the kernel and the processes, on a 64-bit phone with a Full HD screen | MUST |
| An IOMMU for every unit that can do DMA | STRONGLY RECOMMENDED |
| StrongBox, on devices that have a secure processor | STRONGLY RECOMMENDED |
| Rollback protection for other firmware, such as the modem | SHOULD |

About StrongBox, the CDD says that it "will likely become a requirement in a future release".

The last three rows are important for security. Two phones can both be compatible, and still protect the kernel very differently against a modem that was taken over.

## Security view

**All software trusts this layer.** Every protection in the later chapters needs hardware that works as described. If the MMU, the fuses, or the switch between the two worlds is wrong, no software above can repair it. Often the software cannot even notice it.

**The kernel is not the highest level.** A bug in the secure monitor or in the TEE gives an attacker more than a bug in the kernel does. It is also harder to notice, because Android cannot look into these levels.

**Isolation inside one chip is not perfect.** Two programs can be separated correctly by the page tables and still influence each other, because they share the same hardware. The CDD names two such cases, CVE-2017-5754 and CVE-2017-5715. They are known as Meltdown and Spectre. The CDD requires protection against both on processors that have the problem. Another case is Rowhammer. Here an attacker reads some rows of the RAM again and again, until bits in a neighbouring row change. The AOSP documentation advises makers to choose memory with protection against it.

**Every processor with its own firmware can be attacked.** The modem and the Wi-Fi processor read data from strangers. The IOMMU decides how much an attacker gains by taking them over. The CDD does not require one.

**The GPU is close to every app.** For speed, the part of the graphics driver that runs in user space is loaded directly into each app. So every app talks directly to the GPU driver in the kernel, and no system service stands between them. A bug in this driver can lead from an app directly to the kernel. Google's security team wrote in 2024 that the GPU software "has become a way for attackers to gain permissions".

**Some mistakes stay forever.** Software can be updated. The first program in the chip and the fuses cannot. The next chapter shows what this means.

**An attacker can hold the device in their hands.** They can remove the storage chip, copy it, and write old data back. The hardware unique key, RPMB, and the secure element are the answers to this kind of attack. Each one answers a different part of it. The unique key makes a copy useless. RPMB makes old data useless. The secure element resists an attack on the chip itself.

## Check your understanding

1. A phone has small cores and big cores. Why does it not use only big ones?
2. For each of the levels EL0, EL1, EL2, and EL3, name one program that runs there. Which of these programs can read the memory of an app?
3. An app executes the instruction `svc`. Why can the app not choose which code of the kernel runs next?
4. The kernel wants to turn off a processor core. Whom does it ask, and with which instruction?
5. The MMU protects the memory of the kernel from apps. Why does it not protect this memory from the modem? What does?
6. A region in the device tree is marked `no-map`. An attacker controls the kernel. Is the region safe? Explain.
7. A TEE stores the number of wrong PIN attempts in a signed file on the normal storage. Describe an attack that still works. How does RPMB stop it?
8. A thief copies the complete storage chip of a phone. Why can the thief not decrypt the copy on another computer?
9. The kernel starts, but the storage does not work. The driver is there. Which property in the device tree do you check first, and what must it match?
10. PAC, BTI, and MTE each disturb an attack at a different step. Name the step for each one.
11. Why do two different Android apps use the same PAC keys?
12. Two phones with the same Android version are both compatible. In one of them, a modem that was taken over can read the memory of the kernel. In the other one it cannot. How is this possible under the rules of the CDD?

## Sources

Android documentation:

- Compatibility Definition Document for Android 17, sections 3.3.1, 7.6.1, 9.7, 9.10, and 9.11: <https://source.android.com/docs/compatibility/17/android-17-cdd>
- Hardware security best practices: <https://source.android.com/docs/security/best-practices/hardware>
- 16 KB page size: <https://source.android.com/docs/core/architecture/16kb-page-size/16kb>
- pKVM architecture, with the exception levels and DMA: <https://source.android.com/docs/core/virtualization/architecture>
- Trusty: <https://source.android.com/docs/security/features/trusty>
- Gatekeeper, with the use of RPMB: <https://source.android.com/docs/security/features/authentication/gatekeeper>
- Hardware-wrapped keys, with inline encryption: <https://source.android.com/docs/security/features/encryption/hw-wrapped-keys>
- Device tree overlays: <https://source.android.com/docs/core/architecture/dto>
- Arm Memory Tagging Extension: <https://source.android.com/docs/security/test/memory-safety/arm-mte>
- Devices with MTE: <https://developer.android.com/ndk/guides/arm-mte>
- PAC and BTI in the NDK: <https://developer.android.com/ndk/guides/abis>
- Android Keystore, with StrongBox: <https://developer.android.com/privacy-and-security/keystore>
- Factory images for Pixel, with the notes on rollback: <https://developers.google.com/android/images>

Kernel and firmware documentation:

- Booting ARM 64-bit Linux: <https://docs.kernel.org/arch/arm64/booting.html>
- Memory layout on ARM 64-bit Linux: <https://docs.kernel.org/arch/arm64/memory.html>
- Pointer authentication: <https://docs.kernel.org/arch/arm64/pointer-authentication.html>
- Memory Tagging Extension: <https://docs.kernel.org/arch/arm64/memory-tagging-extension.html>
- Linux and the device tree: <https://docs.kernel.org/devicetree/usage-model.html>
- Remote processors: <https://docs.kernel.org/staging/remoteproc.html>
- Universal Flash Storage: <https://docs.kernel.org/scsi/ufs.html>
- UBIFS, with the properties of flash memory: <https://docs.kernel.org/filesystems/ubifs.html>
- Trusted Firmware-A, design: <https://tf-a.docs.trustedfirmware.org/en/latest/design/firmware-design.html>
- Trusted Firmware-A, trusted board boot: <https://tf-a.docs.trustedfirmware.org/en/latest/design/trusted-board-boot.html>
- OP-TEE, secure storage with RPMB: <https://optee.readthedocs.io/en/latest/architecture/secure_storage.html>
- OP-TEE, hardware unique key: <https://optee.readthedocs.io/en/latest/architecture/porting_guidelines.html>

Articles by security teams at Google:

- Hardening firmware, 2023: <https://security.googleblog.com/2023/02/hardening-firmware-across-android.html>
- Vulnerabilities in cellular modems, 2024: <https://security.googleblog.com/2024/10/pixel-proactive-security-cellular-modems.html>
- Project Zero on Exynos modems, 2023: <https://projectzero.google/2023/03/multiple-internet-to-baseband-remote-rce.html>
- GPU security, 2024: <https://security.googleblog.com/2024/09/google-arm-raising-bar-on-gpu-security.html>
- Titan M, 2018: <https://security.googleblog.com/2018/10/building-titan-better-security-through.html>

Files in the kernel tree, on the branch `android17-6.18`:

- `arch/arm64/boot/dts/exynos/google/gs101.dtsi`, `gs101-pixel-common.dtsi`, and `gs101-oriole.dts`: the description of the chip and of the Pixel 6.
- `arch/arm64/configs/gki_defconfig`: the configuration of the generic kernel.
- `arch/arm64/kernel/process.c`: the place where a process gets new keys for PAC.
- `drivers/ufs/host/ufs-exynos.c`: the driver for the storage controller.
- `include/ufs/ufs.h`: the special logical units of UFS.
- `include/linux/rpmb.h`: the format of an RPMB message.

Files in the platform tree, on the branch `android17-release`:

- `build/soong/cc/config/arm64_device.go` and `build/soong/android/arch_list.go`: when the build adds PAC and BTI.
- `frameworks/base/core/jni/com_android_internal_os_Zygote.cpp`, `bionic/libc/bionic/fork.cpp`, and `art/runtime/native/dalvik_system_ZygoteHooks.cc`: the code after a fork from zygote.
- `frameworks/base/cmds/app_process/Android.bp`: MTE for zygote.
- `bionic/libc/include/malloc.h`: the two modes for choosing memory tags.

Notes on what is not checked against a primary source:

- Arm's own architecture manuals were not used for this chapter. The statements about the exception levels, PAC, and MTE come from the documentation of the kernel and of Android.
- The statement that all apps share the PAC keys of zygote comes from reading the files listed above. The Android documentation does not mention it.
- The parts of the Pixel 6 that are not in the public kernel files, such as its GPU and its modem, are not described here as facts about this phone.
