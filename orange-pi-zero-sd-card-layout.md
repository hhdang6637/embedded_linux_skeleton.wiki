|Partition|Type   |Size   |Contents|
|---------|-------|-------|--------|
|1|RAW| 4 MB |**Boot loader:** u-boot.bin copied from _**build/orange_pi_zero/uboot/u-boot.bin**_ <br> **Clean disk:** dd if=/dev/zero of=/dev/name_device bs=1k count=1023 seek=1 <br> **Copy to disk:** dd if=build/orange_pi_zero/uboot/u-boot.bin of=/dev/name_device bs=1024 seek=8|
|2|FAT| 220 MB |**boot.scr:** U-boot start up script <br> **firmware_selected:** text file determine which firmware will be loaded <br> **firmware_0:** firmware #0 (<=100MB) <br> **firmware_1:** firmware #1 (<=100MB)|
|3|Ext4|Remaining of SD card|Config data|