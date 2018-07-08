|Partition|Type   |Size   |Contents|
|---------|-------|-------|--------|
|1|FAT|220 MB |**start.elf, bootcode.bin, fixup.dat, start.elf, LICENCE.broadcom, LICENSE.oracle**: copied from https://github.com/raspberrypi/firmware <br>**kernel.img**: U-boot<br>**boot.scr**: U-boot start up script<br>**recovery_frimware**: recovery firmware (<= 20MB)<br>**frimware_selected**: text file determine which firmware will be loaded<br>**frimware_0**: firmware #0 (<=100MB)<br>**frimware_1**: firmware #1 (<=100MB)|
|2|Ext4|Remaining of SD card|Config data|

if U-boot cannot start the normal boot proccess, it will load the **recovery_frimware** to let user recovery the system