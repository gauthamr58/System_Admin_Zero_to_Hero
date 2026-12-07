1 What is **CMOS**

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

