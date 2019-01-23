|Partition|Type   |Size   |Contents|
|---------|-------|-------|--------|
|1|Ext4| 4 MB |**Bootloader:** u-boot-sunxi-with-spl.bin|
|2|FAT| 220 MB |**frimware_selected:** text file determine which firmware will be loaded <br> **frimware_0:** firmware #0 (<=100MB) <br> **frimware_1:** firmware #1 (<=100MB)|
|3|Ext4|Remaining of SD card|Config data|