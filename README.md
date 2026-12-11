Launcher – Waveshare ESP32-P4-WIFI6-Touch-LCD-5 (v3.2)
Launcher firmware for the Waveshare ESP32-P4-WIFI6-Touch-LCD-5 board (ESP32-P4 + ESP32-C6 co-processor over SDIO, 720x1280 HX8394 MIPI-DSI touch panel).

Problem
The previously distributed binary was built for the older ESP32-P4 silicon (pre-rev.300 / ES). Waveshare is now shipping this board with the newer ESP32-P4 rev.300+ (v3.x) silicon, and that older binary does not work on the new units.

Changes in this firmware (v3.2)
Build target updated to the new silicon: in boards/waveshare-esp32-p4-wifi6-touch-lcd-5/platformio.ini, board was changed from esp32p4_es (ES, pre-rev.300) to esp32p4 (rev.300+ / v3.x).
Board note: “rev.300+ (v3.x) silicon; use esp32p4_es for pre-rev.300 ES chips.”
DSI compatibility for ESP32-P4 rev3+: lib/Arduino_GFX/src/databus/Arduino_ESP32DSIPanel.cpp was updated to select the correct DSI PHY PLL reference clock on chips rev >= 300 (prevents esp_lcd_new_dsi_bus() from failing on rev3.x silicon) and to turn the panel on (disp_on_off).
Binary rebuilt for rev.300+.
Code base: Launcher (bmorcelli/Launcher) @ 9ab8907 (main), with the changes above applied.

Compatibility / notes
This binary is for ESP32-P4 rev.300+ (v3.x) — the silicon currently shipped by Waveshare.
For older boards with ESP32-P4 pre-rev.300 (ES) silicon, build with board = esp32p4_es (see the comment in the board's platformio.ini).
Verified on hardware (rev v1.3): display, touch, microSD, WiFi (C6 bridge over SDIO), and app installs from SD all work. The audio codec is not used by this port.
