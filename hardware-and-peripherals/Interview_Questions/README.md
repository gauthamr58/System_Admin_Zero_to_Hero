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

