## 1 - What is **CMOS**

**CMOS (Complementary Metal-Oxide-Semiconductor)** commonly refers to the, small battery-backed memory traditionally used to store the BIOS settings.Its installed on the motherboard.
It stores,
* System date and time
* Boot device priority (SSD, HDD, USB)
* Hardware configuration settings
* BIOS settings

**In modern computers, most UEFI/BIOS settings are stored in non-volatile flash memory NVRAM(Non-Volatile Random Access Memory) rather than traditional CMOS memory.**

```
+----------------------------------+
|          SPI Flash Chip          |
|                                  |
|  +----------------------------+  |
|  |       UEFI Firmware        |  |
|  +----------------------------+  |
|                                  |
|  +----------------------------+  |
|  |      NVRAM Settings        |  |
|  +----------------------------+  |
|                                  |
|  Non-volatile (No battery needed)|
+----------------------------------+


+----------------------------------+
|      Real-Time Clock (RTC)       |
|         Date and Time            |
+----------------------------------+
                 ^
                 |
             RTC Power
                 |
+----------------------------------+
|           CMOS Battery           |
|               OR                 |
|       Main Laptop Battery        |
+----------------------------------+
```



So, for modern laptops and PCs, its primary job is to keep the **Real-Time Clock (RTC)** running even when the computer is switched off or disconnected from power..

## 2 - What is BIOS?

BIOS stands for Basic Input/Output System.

It is firmware stored on a chip on the computer's motherboard. It is responsible for initializing and checking hardware components when you turn on your computer and starting the process of loading the operating system.
It performs POST(power-on-self-test)

## 3 - What is the difference between DDR3 and DDR4 RAM?

DDR3 and DDR4 are different generations of RAM (Random Access Memory). DDR stands for Double Data Rate. DDR4 is the successor to DDR3, offering higher speed, lower power consumption and greater memory capacity.

| Feature | DDR3 | DDR4 | DDR5 |
|---|---|---|---|
| Introduced | 2007 | 2014 | 2020 |
| Speed | 800–2133 MT/s | 1600–3200 MT/s | 3200–8800 MT/s |
| Voltage | 1.5 V | 1.2 V | 1.1 V |
| Desktop RAM Pins | 240 | 288 | 288 |
| Laptop RAM Pins | 204 | 260 | 262 |
| Common Capacity per Stick | 1–8 GB | 4–32 GB | 8–64 GB |
| Power Efficiency | Low | Better | Higher |
| Bandwidth | Low | Higher | Highest |
| Performance | Slower | Faster | Generally fastest |
| On-die ECC | No | No | Yes |
| Backward Compatibility | No | No | No |

### Notes
- MT/s (Mega Transfers per Second): Measures the number of data transfers per second.
- Although DDR4 and DDR5 desktop RAM both have 288 pins, they have different notch positions and electrical      specifications. Therefore, they are not interchangeable.
- **Bandwidth** refers to the maximum amount of data that can be transferred between the RAM and the processor per second. It is measured in GB/s.

Example:
How to calculate RAM bandwidth
Bandwidth = Transfer rate × Bus width in bytes

For DDR4-3200:
- Transfer rate = 3200 MT/s
- Bus width = 64 bits = 8 bytes
- Bandwidth = 3200 × 8 = 25,600 MB/s = 25.6 GB/s
  

## 4 - What are the different types of Motherboards?

 - **E-ATX (Extended Advanced Technology Extended)** : Larger motherboard used in high-end gaming computers and workstations. Offers more space for expansion and additional components.
 
 - **ATX (Advanced Technology Extended)** : A common standard desktop motherboard. Provides multiple RAM slots, **PCIe slots** and connectivity options. (PCIe - Peripheral Component Interconnect Express) 
 
 - **Micro-ATX (mATX)** : Smaller than ATX, with fewer expansion slots. Commonly used in office computers and budget gaming PCs.
 
 - **Mini-ITX (Information Technology Extended)** : Compact motherboard designed for small-form-factor computers. Usually has two RAM slots and one PCIe expansion slot.

### **Notes**

1. Motherboards are classified based on their form factors. They differ in physical size, expansion slots, connectivity and case compatibility.

2. laptop motherboards generally do not follow standard form factors such as ATX, Micro-ATX or Mini-ITX.


## 5 - What is HDD, SSD and SATA ?

1. **HDD (Hard Disk Drive)** : A storage device that stores data on spinning magnetic disks.

2. **SSD (Solid State Drive)** : A storage device that uses flash memory to store data without moving parts.

3. **SATA (Serial Advanced Technology Attachment)**: An interface used to connect HDDs and SSDs to the motherboard.

4. **NVMe SSD (Non-Volatile Memory Express)** : NVMe SSD is a modern high-speed storage device that uses the PCIe interface and NVMe protocol. Compared to traditional HDDs and SATA SSDs, NVMe SSDs provide higher bandwidth, faster data transfer rates and lower latency


## 6 -  What are the types of Memory in computers?

## Types of Computer Memory

Computer memory is mainly classified into two types:

### 1. Primary Memory

Primary memory stores data and instructions required by the CPU
for processing. It is generally faster than secondary memory.

| Type | Description | Volatile |
|---|---|---|
| Registers | Smallest and fastest memory inside the CPU | Yes |
| Cache | Stores frequently accessed data and instructions | Yes |
| RAM | Temporarily stores running programs and data | Yes |
| ROM | Stores firmware and permanent instructions | No |

### 2. Secondary Memory

Secondary memory is used for long-term data storage.
It retains data even when the computer is powered off.

Examples:
- HDD (Hard Disk Drive)
- SSD (Solid State Drive)
- USB Flash Drive
- Memory Card
- CD and DVD

### Difference Between Primary and Secondary Memory

| Feature | Primary Memory | Secondary Memory |
|---|---|---|
| Speed | Faster | Slower |
| Capacity | Generally lower | Generally higher |
| Cost per GB | Higher | Lower |
| Volatility | Volatile or non-volatile | Non-volatile |
| Purpose | Processing and immediate access | Long-term data storage |
| Examples | Registers, Cache, RAM, ROM | HDD, SSD, USB Drive |


## 7 - What is SMPS , Its wire colors and Voltages ?

**SMPS stands for Switched-Mode Power Supply**. It converts AC power from the electrical outlet into regulated DC power required by computer components such as the motherboard, CPU, HDD and SSD.

| Voltage / Signal | Wire Colour |
|---|---|
| +5 V | 🔴 Red |
| -5 V | ⚪ White (Obsolete) |
| +12 V | 🟡 Yellow |
| -12 V | 🔵 Blue |
| +3.3 V | 🟠 Orange |
| Ground (0 V) | ⚫ Black |
| +5 V Standby | 🟣 Purple |
| Power ON (PS_ON) | 🟢 Green |
| Power Good (PWR_OK) | 🩶 Grey |


## 8 - How do you check the SMPS is faulty or not ?

1. **Check the basic symptoms**

- Computer does not turn on.
- Computer shuts down or restarts randomly.
- Burning smell from the SMPS.
- SMPS produces unusual noises.
- Computer shuts down under heavy load.

These symptoms can also be caused by other faulty components.

2. **Paperclip test (jumper test)**

- The paperclip test checks whether the SMPS can turn on independently of the motherboard.

- It works by connecting the **green wire (PS_ON) to a black wire (GND)** on a conventional ATX connector.

- However, a dedicated **PSU jumper or tester** is safer than using a paperclip. 

- Disconnect the computer components and AC power before fitting the tester.

Note: A spinning SMPS fan does not guarantee that the SMPS is working correctly. Some modern SMPS fans also remain stationary under low load.

3. **Multimeter test**

- A multimeter can be used to measure the DC output voltages and compare them with the acceptable ATX voltage ranges.

4. **Using an SMPS Tester**

5. **Replacement method** : Replace the suspected SMPS with a compatible, known-good SMPS. If the computer works normally, the original SMPS is likely faulty. This method can also help identify faults that occur only under load.


---

## 🖥️ 9. What is the difference between Intel Core i3, i5 and i7?

Intel Core i3, i5 and i7 are different processor performance tiers developed by Intel.

| Feature | Core i3 | Core i5 | Core i7 |
|---|---|---|---|
| Category | Entry-level | Mid-range | High-performance |
| Performance | Basic | Moderate to high | High |
| Multitasking | Basic | Good | Heavy multitasking |
| Cache Memory | Generally smaller | Medium | Generally larger |
| Usage | Browsing and MS Office | Business applications | Virtualization and demanding applications |
| Cost | Low | Moderate | High |

The main differences are in the number of cores, threads, clock speed, cache memory and processing capabilities.

> 💡 **Important:** The number of cores, threads and overall performance depend on the processor generation and specific model. A newer-generation Core i5 can outperform an older-generation Core i7.

---

## 🔵 10. What is a Blue Screen problem, and how do you solve it?

**BSOD stands for Blue Screen of Death.**

It occurs when the Windows operating system encounters a critical error from which it cannot safely recover. Windows stops its operations and displays a blue screen with a stop code.

### ⚠️ Common Causes

- Faulty RAM or HDD/SSD.
- Corrupted or incompatible device drivers.
- Corrupted Windows system files.
- CPU overheating.
- Hardware failure.
- Incompatible Windows updates or software.

### 🛠️ Troubleshooting Steps

1. Identify and note the BSOD stop code.
2. Check recently installed hardware, software and drivers.
3. Boot the system into Safe Mode.
4. Update or roll back problematic device drivers.
5. Check Event Viewer for system errors.
6. Run Windows Memory Diagnostic.
7. Check HDD/SSD health.
8. Check CPU temperature and cooling fan.
9. Repair corrupted Windows system files.
10. Perform System Restore or reinstall Windows if necessary, after backing up user data.

### 💻 Useful Commands

| Command | Purpose |
|---|---|
| `mdsched.exe` | Windows Memory Diagnostic |
| `eventvwr.msc` | Opens Event Viewer |
| `sfc /scannow` | Scans and repairs protected system files |
| `DISM /Online /Cleanup-Image /RestoreHealth` | Repairs the Windows component store |
| `chkdsk C: /scan` | Scans the file system for errors |

> 💡 **Interview Tip:** Always identify the stop code and root cause before replacing hardware or reinstalling the operating system.

---

## 💾 11. What is Virtual Memory?

Virtual memory is a memory management technique used by the operating system that allows applications to use virtual address space independently of physical RAM.

When physical RAM becomes insufficient, the operating system can temporarily move inactive memory pages to HDD or SSD storage.

In Windows, this is supported by a paging file called **pagefile.sys**.

### 📌 Advantages

- Helps prevent out-of-memory errors.
- Supports multitasking.
- Improves memory management.
- Allows applications to use more committed memory than physical RAM alone can support.

### ⚙️ How to Configure Virtual Memory in Windows

1. Press `Windows + R`.
2. Type `sysdm.cpl` and press Enter.
3. Navigate to the **Advanced** tab.
4. Under Performance, click **Settings**.
5. Select the **Advanced** tab.
6. Under Virtual Memory, click **Change**.
7. Select System managed size or configure a custom size.

> ⚠️ Virtual memory backed by disk storage is slower than physical RAM. Excessive paging can cause system performance issues. Windows should generally be allowed to manage the paging file automatically.

---

## ⚡ 12. What is Cache Memory?

Cache memory is a small, high-speed memory located inside or close to the CPU that temporarily stores frequently or recently accessed data and instructions.

It helps the CPU access data faster without repeatedly accessing RAM, thereby improving system performance.

### 📊 Types of Cache Memory

| Cache Level | Speed | Capacity |
|---|---|---|
| L1 Cache | Fastest | Smallest |
| L2 Cache | Slower than L1 | Larger than L1 |
| L3 Cache | Slower than L2 | Generally the largest |

### 🔄 Memory Speed Hierarchy

```text
CPU Cache → RAM → SSD → HDD
 Fastest               Slowest
```

### 📌 Advantages

- Reduces CPU data access time.
- Improves processing speed.
- Reduces frequent access to RAM.
- Improves overall system performance.

> 💡 **Cache Hit:** Required data is available in the cache.
>
> **Cache Miss:** Required data is unavailable in the cache and must be retrieved from a lower cache level or RAM.

---

## 🔌 13. What are the different types of SMPS in computers?

**SMPS stands for Switched-Mode Power Supply.**

It converts AC (Alternating Current) power into regulated DC (Direct Current) power required by computer components such as the motherboard, CPU, HDD, SSD and graphics card.

### 📊 Types of SMPS

| Type | Description |
|---|---|
| AT | Used in older desktop computers |
| ATX | Commonly used in modern desktop computers |
| SFX | Used in compact desktop computers |
| TFX | Used in slim desktop computers |
| Flex ATX | Used in certain compact computers and small servers |

### 🔧 Classification Based on Cable Management

- **Non-Modular:** All power cables are permanently attached.
- **Semi-Modular:** Some cables are fixed, while others are detachable.
- **Fully Modular:** All external component power cables are detachable.

### ⚡ Common SMPS Connectors

| Connector | Purpose |
|---|---|
| 20/24-pin ATX | Motherboard power |
| 4/8-pin CPU | Processor power |
| 6/8-pin PCIe | Graphics card power |
| 15-pin SATA | HDD and SSD power |
| 4-pin Molex | Older drives and accessories |

> 💡 ATX is one of the most commonly used power supply standards in desktop computers.

---

## 🔄 14. System continuously restarting – What could be the problem?

A computer may continuously restart due to hardware failure, overheating, unstable power supply, driver issues or operating system corruption.

### 🔍 Identifying the Problem

| Situation | Possible Issue |
|---|---|
| Restarting before POST completes | RAM, SMPS, CPU or motherboard |
| Restarting inside BIOS | Hardware, power supply or overheating |
| Restarting while loading Windows | OS corruption, driver or storage issue |
| Working normally in Safe Mode | Driver, application or startup service issue |
| Restarting during heavy usage | Overheating or insufficient power supply |
| Restarting with a blue screen | Driver, RAM, hardware or OS issue |

### 🛠️ Troubleshooting Steps

1. Check whether the system restarts before or after loading Windows.
2. Check the power supply and SMPS.
3. Check CPU temperature and cooling fan.
4. Disconnect power, reseat the RAM and test individual RAM sticks.
5. Check whether the system is stable inside BIOS.
6. Boot Windows into Safe Mode.
7. Check recently installed drivers, applications and Windows updates.
8. Check Event Viewer for system errors.
9. Run memory and storage diagnostics.
10. Repair Windows system files.
11. Test with known-good compatible hardware components if necessary.

### 🛡️ What is Safe Mode?

Safe Mode is a diagnostic startup mode in Windows that starts the operating system with only essential drivers, files and services.

It is used to troubleshoot driver conflicts, software issues, startup failures, BSOD and continuous system restarts.

### ⚙️ How to Enter Safe Mode in Windows 10/11

1. Press and hold the **Shift** key and click **Restart**.
2. Select **Troubleshoot**.
3. Select **Advanced Options**.
4. Select **Startup Settings**.
5. Click **Restart**.
6. Select the required Safe Mode option.

| Function Key | Startup Option |
|---|---|
| F4 | Safe Mode |
| F5 | Safe Mode with Networking |
| F6 | Safe Mode with Command Prompt |

### 🔀 Normal Mode vs Safe Mode

| Normal Mode | Safe Mode |
|---|---|
| Loads normal drivers and services | Loads essential drivers and services |
| Startup applications are loaded | Most startup applications are disabled |
| Full graphics driver support | Basic display driver support |
| Used for daily activities | Used for troubleshooting |
| Networking is available | Networking requires Safe Mode with Networking |

> 💡 If the system works normally in Safe Mode but restarts in Normal Mode, the issue may be related to a driver, application or startup service. However, hardware faults cannot be completely ruled out.

---

## 🚫 15. Computer not powering on – How do you troubleshoot?

If a computer is not powering on, it could be due to a faulty power supply, power cable, power button, loose connection or motherboard failure.

### ⚠️ Possible Causes

- Faulty power socket.
- Damaged or loose power cable.
- Faulty UPS.
- Faulty SMPS.
- Damaged cabinet power button.
- Loose motherboard power connectors.
- Internal short circuit.
- Motherboard failure.

### 🛠️ Troubleshooting Steps

1. Check whether the power socket is working.
2. Check the UPS and power cable connections.
3. Test with a known-good power cable.
4. Check whether the SMPS power switch is ON.
5. Disconnect external peripheral devices.
6. Perform a power drain by unplugging the power cable and holding the power button for 15–30 seconds.
7. With power disconnected, check the motherboard 24-pin and CPU 4/8-pin power connectors.
8. Check the cabinet power button and front-panel connections.
9. Test with a known-good compatible SMPS.
10. If the issue persists, suspect a motherboard fault or internal short circuit and escalate or replace the faulty component.

### 📊 No Power vs No POST vs No Display vs No Boot

| Issue | Description |
|---|---|
| No Power | No lights, fan movement or signs of power |
| No POST | System powers on but fails the Power-On Self-Test |
| No Display | System powers on but nothing appears on the monitor |
| No Boot | System completes POST but fails to load the operating system |

> ⚠️ **Safety Precaution:** Always disconnect the power supply before handling internal hardware components. Never open the SMPS casing.

### 🎯 Interview Answer

If a computer is not powering on, I first check the power socket, UPS, power cable and SMPS. Then I perform a power drain and check the motherboard power connectors and cabinet power button.

If the issue persists, I test with a known-good compatible SMPS. If the system still does not power on, I suspect a motherboard fault or an internal short circuit and troubleshoot accordingly.

---

## 📝 Quick Revision

| Topic | Key Point |
|---|---|
| Intel Core i3 | Entry-level processor |
| Intel Core i5 | Mid-range processor |
| Intel Core i7 | High-performance processor |
| BSOD | Critical Windows system error |
| Virtual Memory | Virtual address space and paging file |
| Cache Memory | High-speed CPU memory |
| SMPS | Converts AC into regulated DC |
| POST | Power-On Self-Test |
| BIOS | Basic Input/Output System |
| Safe Mode | Diagnostic Windows startup mode |
| Power Drain | Discharges residual power |
| No Boot | Operating system fails to load |

---

> 🚀 **Troubleshooting Approach:** Identify → Diagnose → Isolate → Resolve → Verify → Document.

