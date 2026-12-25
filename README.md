# Stock Display firmware

Ready-made firmware for the 5 inch Stock Display (ESP32-8048S050C). The display
reads `latest.json` here to find new versions.

## Update from your phone

1. Open the display's settings page (tap the gear on the display and scan the code, or open `http://stockdisplay.local`).
2. Under **Firmware**, tap **Check for update**, then **Install**.
3. Keep the display plugged in. It restarts by itself when it's done. Your pages and Wi-Fi stay.

**Install from a file** on the same page takes a `StockDisplay-app-*.bin` (or `StockDisplay-firmware-*.bin`) file from your phone.

## If the display won't start

Connect it to a computer with a USB-C data cable. In Chrome or Edge open
https://espressif.github.io/esptool-js/, set 460800 baud, **Connect**, pick the port,
write `StockDisplay-firmware-<version>.bin` at `0x0`, **Program**, then press **RST**.
This erases its settings; set it up again from your phone.
