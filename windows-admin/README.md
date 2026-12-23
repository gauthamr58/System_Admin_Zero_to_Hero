# Windows Desktop Support Engineer — Interview Handbook

![Level](https://img.shields.io/badge/Level-L1%20%7C%20L2-blue) ![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D4) ![Updated](https://img.shields.io/badge/Reviewed-December%202026-green)

A practical interview preparation guide for Desktop Support, System Support and IT Service Desk engineers. Includes definitions, commands, troubleshooting workflows and enterprise scenarios.

> [!IMPORTANT]
> Windows 10 standard support ended on **14 October 2025**. Windows 11 is the normal migration target for compatible business PCs. ESU-enrolled devices and certain LTSC editions have different servicing arrangements.


### 1. Which Windows 10 version are you using?

Windows 10 version 22H2

Scenario: A legacy application only runs on Windows 10. What will you do?
If a legacy application only supports Windows 10 and the organization is migrating to Windows 11, I would follow these steps:

Ans: If a legacy application only runs on Windows 10, I first check whether an updated version is available and try running it using compatibility settings in Windows 11. I also verify the required application dependencies. If it still does not work, I would recommend running the application inside a secured Windows 10 virtual machine using Hyper-V or VMware, subject to organizational approval. For a permanent solution, I would coordinate with the vendor to upgrade or replace the application.

### 2. Which Windows 11 version are you using?

I use the winver command to check the installed Windows version. As of December 2026, Windows 11 26H2 is the latest feature release. Organizations may use older supported versions based on their update policies.

### 3. What are the minimum hardware requirements for Windows 10?

| Component | Windows 10 (recent releases) |
|---|---|
| CPU | 1 GHz or faster compatible processor or SoC |
| RAM | 1 GB (32-bit), 2 GB (64-bit) |
| Storage | 32 GB for newer releases |
| Graphics | DirectX 9 or later with WDDM 1.0 |
| Display | 800 × 600 |

**Interview tip:** Minimum requirements are not recommended business specifications. An SSD and 8–16 GB RAM are more practical for typical office workloads. Windows 10 is now a legacy deployment choice.

### 4. What are the minimum hardware requirements for Windows 11?

| Component | Requirement |
|---|---|
| CPU | Compatible 64-bit CPU/SoC, 1 GHz+, 2+ cores, supported model |
| RAM | 4 GB |
| Storage | 64 GB or more |
| Firmware | UEFI, Secure Boot capable |
| TPM | Version 2.0 |
| Graphics | DirectX 12 compatible, WDDM 2.0 |
| Display | 720p, greater than 9 inches diagonally, 8 bits per color channel |

If a computer has 16 GB RAM but cannot upgrade to Windows 11, I check processor compatibility, TPM 2.0, UEFI, Secure Boot and available storage. I also use the PC Health Check tool to identify the exact compatibility issue.(Microsoft PC Health Check tool)

Copilot+ PCs are AI-enabled Windows 11 computers that require a minimum of 16 GB RAM, 256 GB storage and an NPU capable of 40 TOPS or higher

### 5. Would you bypass Windows 11 hardware requirements if the system does not meet the minimum requirements?

No, I would not bypass Windows 11 hardware requirements on corporate computers. I would follow Microsoft's recommended hardware requirements and organizational IT policies to ensure system security, stability and compatibility.

Reasons for not bypassing:
- It may cause security vulnerabilities.
- It may cause system stability and compatibility issues.
- Future Windows updates are not guaranteed.
- It may violate organizational IT policies.
- Microsoft may not provide technical support.

### 6. What is TPM?

TPM stands for Trusted Platform Module.

It is a hardware-based or firmware-based security technology that securely generates, stores and protects cryptographic keys and helps protect the computer against unauthorized access and tampering.

### 7. What is NPU?
NPU stands for Neural Processing Unit.

It is a specialized processor designed to perform Artificial Intelligence (AI) and Machine Learning (ML) tasks efficiently without putting excessive load on the CPU or GPU.

### 8.How do you install windows OS?

- Check system hardware requirements and back up data
RAM, processor, storage, TPM 2.0 for Windows 11.
- Download Windows ISO
From the official Microsoft website.
- Create a bootable USB
Using Rufus or Media Creation Tool.
- Enter BIOS or boot menu
Using F2, F12, Esc or Delete, depending on the manufacturer.
- Boot from USB
Select the USB as the boot device.
- Install Windows
Select Custom Installation and the appropriate disk partition. Format only if authorised.
- Complete initial configuration
Configure region, network and user account.
- Post-installation activities
Drivers, updates, activation, applications and testing.

### 9.What is the difference between a Workgroup and a Domain?

In a workgroup, each computer independently manages its own user accounts, passwords and security settings. It follows a peer-to-peer model and does not require a domain controller.

In a domain, computers and users are centrally managed through Active Directory on a domain controller. It provides centralized authentication, security management and Group Policy implementation.

However, nowadays, many organizations are moving towards **cloud-based modern workplace management using Microsoft Entra ID, formerly known and Microsoft Intune.**

Microsoft Entra ID provides **cloud-based identity and access management, while Microsoft Intune provides centralized device management, application deployment, security policies and compliance management** over the internet.

Organizations can also use a hybrid model, which integrates traditional on-premises Active Directory with Microsoft Entra ID

Note
```
What is Active Directory (AD)?
Active Directory is a Microsoft directory service used to centrally manage users, computers, groups, permissions and security policies within a domain network.

What is a Domain Controller (DC)?
A Domain Controller is a server that runs Active Directory Domain Services (AD DS). It is responsible for authenticating users, authorizing access to network resources and enforcing domain security policies.
```

### 10. What is the difference between FAT and NTFS?

**FAT (File Allocation Table) and NTFS (New Technology File System)** are file systems used to organize, store and retrieve data on storage devices.

FAT is an older file system that provides wider compatibility but has limited security features. 

NTFS is a more advanced file system that supports file permissions, encryption, compression, journaling and larger files.

- FAT32 supports individual files only up to approximately 4 GB

- NTFS is an advanced file system that supports larger files, file-level permissions, encryption, compression and journaling

- **NTFS is the preferred file system for Windows OS installation.** 

- What is exFAT?
exFAT stands for Extended File Allocation Table. It is designed primarily for flash storage devices, supports files larger than 4 GB and provides good compatibility across Windows and macOS.

- Microsoft introduced a newer file system called ReFS, which stands for Resilient File System. It is designed to provide improved data integrity, corruption detection, reliability and scalability. It is primarily used in server environments, enterprise storage and Windows Dev Drives.

- In Linux, ext4 (Fourth Extended File System) is one of the most widely used file systems. 

### 11. What is the difference between MBR and GPT Partitions?

MBR and GPT are two different disk partitioning schemes. MBR is an older partitioning standard that supports disks up to 2 TB with standard 512-byte sectors and a maximum of four primary partitions. It is commonly associated with Legacy BIOS.

GPT is a modern partitioning standard that supports much larger disks and up to 128 partitions in Windows. GPT is more reliable because it maintains backup partition information and uses CRC32 checks to detect corruption. It is commonly associated with UEFI firmware.

note:
`
For modern operating systems and enterprise environments, GPT is generally preferred because of its scalability and reliability.
`

Q: How do you check whether a disk is MBR or GPT? Open Command Prompt as administrator and run:

diskpart

list disk

### 12. What is UEFI?

UEFI stands for Unified Extensible Firmware Interface. It is a modern firmware interface that acts as a bridge between the computer's hardware and the operating system. It is the successor to traditional Legacy BIOS.

When you turn on a computer, UEFI initializes the hardware, performs hardware checks and loads the operating system through a bootloader.

## Difference between BIOS and UEFI

| Feature | Legacy BIOS | UEFI |
|---|---|---|
| Full Form | Basic Input/Output System | Unified Extensible Firmware Interface |
| Technology | Older technology | Modern technology |
| Partition Scheme | MBR | GPT |
| Boot Disk Size | Up to 2 TB with standard MBR | Supports more than 2 TB with GPT |
| Boot Speed | Generally slower | Generally faster |
| User Interface | Typically text-based | Supports graphical interface and mouse |
| Secure Boot | Not supported | Supported |
| Security | Basic security | Enhanced security features |
| Bootloader Location | Master Boot Record (MBR) | EFI System Partition (ESP) |
| Partition Limit | 4 primary partitions with MBR | 128 partitions with GPT in Windows |
| Hardware Support | Older hardware | Modern hardware |
| Windows 11 Support | Not officially supported | Supported |


### 13. What is the difference between 32 bit and 64 bit ver of windows?

| Feature | 32-bit Windows (x86) | 64-bit Windows (x64) |
|---|---|---|
| Architecture | 32-bit | 64-bit |
| Maximum RAM | Generally 4 GB | Depends on Windows edition |
| Register Size | 32 bits | 64 bits |
| Memory Address Space | 2^32 bytes (4 GB) | 2^64 bytes theoretically (16 EB) |
| Performance | Suitable for basic workloads | Better for memory-intensive workloads |
| Application Support | 32-bit applications | Both 32-bit and 64-bit applications |
| Driver Support | 32-bit drivers | 64-bit drivers |
| Processor Requirement | 32-bit or compatible 64-bit CPU | 64-bit CPU |
| Security | Fewer architecture-specific protections | Enhanced security protections |
| Multitasking | Limited by available memory | Better with larger RAM capacity |
| Windows 11 Support | Not supported | Supported |
| Usage | Older computers | Modern computers |

### 14. What are security patches and Different types of patches and updates?

| Patch Type | Description |
|---|---|
| Security Update | Fixes known security vulnerabilities in software or operating systems. |
| Critical Update | Fixes a critical non-security-related issue. |
| Cumulative Update (CU) | Includes previous applicable fixes along with new security and quality fixes. |
| Quality Update | Improves security, reliability, stability and performance. |
| Feature Update | Introduces new features and upgrades the operating system version. |
| Hotfix | Fixes a specific software issue or defect. |
| Out-of-Band (OOB) Update | Released outside the regular patch schedule to address urgent issues. |
| Zero-Day Patch | Addresses a vulnerability disclosed or exploited before a fix was available. |
| Definition Update | Updates antivirus and malware detection signatures. |
| Servicing Stack Update (SSU) | Improves the Windows update installation mechanism. |
| Driver Update | Fixes hardware driver issues, including security vulnerabilities. |
| Firmware Update | Fixes vulnerabilities and issues in hardware firmware. |
| Update Rollup | A collection of multiple fixes packaged into a single update. |
| Service Pack | A collection of updates, fixes and enhancements used primarily in older Windows versions. |

### 15. What is a Service Pack (SP)?

A Service Pack (SP) is a collection of previously released software updates, security patches, bug fixes, performance improvements and sometimes new features bundled into a single installation package.

### 16. What are Critical Patches?

Critical patches are high-priority software updates released by vendors to address severe vulnerabilities or major software issues that could compromise system security, stability or availability.

### 17. How do you see the IP address in system?

ipconfig

### 18. How do you see the MAC address in system?

MAC stands for Media Access Control. A MAC address is a hardware or software-assigned identifier associated with a network interface card (NIC). It operates at Layer 2 (Data Link Layer) of the OSI model.

A standard MAC address is 48 bits long and represented by 12 hexadecimal characters.

Example: 00-1A-2B-3C-4D-5E

Commands:

``` 
getmac  

getmac /v

ipconfig /all
```

