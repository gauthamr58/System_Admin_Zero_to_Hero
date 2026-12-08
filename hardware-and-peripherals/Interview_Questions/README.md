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
