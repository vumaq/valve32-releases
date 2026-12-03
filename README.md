# valve32 releases

Firmware builds of valve32, a garden valve controller for the Seeed XIAO ESP32-S3. Boards check here for updates
and offer to install a newer release from their admin page.

Each release has:

- `valve32.bin`: the firmware, as boards install it over Wi-Fi
- `valve32-full.bin`: bootloader, partitions and firmware in one, for flashing a new board over USB at 0x0
  (`esptool --chip esp32s3 write-flash 0x0 valve32-full.bin`)

The source is kept elsewhere; this repository only holds the builds.
