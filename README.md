# Sensor Book Atlas

Interactive electronics demonstrations based on **Sensor ProjectBook v2.0**.

- 63 topics organized into 10 categories.
- Hebrew by default; Russian and English are available in the language menu.
- Sensor responses, serial protocol timing, displays, motors and audio models.
- Self-contained `index.html`: open it directly, or serve it with GitHub Pages.
- Original device photographs and source diagrams, with 237 views across all topics.
- Exterior photos or official package views; cutaways, construction, circuit and functional diagrams are identified separately.
- Click an image to enlarge it. Original image labels are preserved; captions and controls are available in all three languages.

Choose a category or search for a component, open its demonstration, then adjust the controls. The photographs and source diagrams are static; controls change the teaching readouts and waveform rather than animating the photograph. Protocol demonstrations also support single stepping. The Run button starts a slowed teaching demonstration; reduced-motion preferences disable automatic playback.

PDF page references follow the original 273-page book. The original book is **not included**. You may choose a local PDF through the book button; it stays in your browser and is never uploaded.

These are simplified teaching models. Relative gas, dust, moisture, force and optical responses are not sensor calibration. Pulse waveforms are synthetic and do not provide medical measurements. There is no hardware connection.

## Schematics, parts and pins

Original book figures and manufacturer reference schematics are available through additional image tabs. 57 of the 58 physical-device topics include a circuit or wiring diagram; 53 include explicitly labelled parts, pinouts or construction views. Existing labelled images may already be under Exterior or Internal structure. All 58 retain their original two views.

Manufacturer examples are named as reference designs when they differ from the pictured board. New original documentation includes Texas Instruments, Analog Devices, Waveshare, SparkFun, Seeed Studio, Handson Technology and Philips. Three photographs have additional translated labels and matching text legends. Original image pixels are retained. The LDR divider calculation follows the displayed orientation, using a 3.3 V supply versus the source schematic’s 5 V.

## Communication frames

22 topics use explicit signal lines and a byte decoder. I2C shows SCL/SDA, START, repeated START, 7-bit addresses, R/W, ACK/NACK and STOP. SPI shows the actual device pin names, select/latch, clock, MOSI/MISO where present, and device-specific bit order. BMP280, BME280 and SSD1306 allow selecting I2C or SPI. TM1637, UART, Dallas 1-Wire, DHT, WS2812B, parallel LCD and TRIG/ECHO use their own framing.

Select a byte to jump to its bits, or use previous/single step. The table shows hex and bits in transmission order. Device examples state the register, assumptions and initialization conditions; chip ID reads are not sensor measurements. Long single-wire pauses are shortened with //; phase duration is shown numerically. There is no hardware connection.

## GitHub Pages

Publish the root of the `main` branch. No build step, API key or installation is needed. Keep `.nojekyll` next to `index.html`.

## Attribution

Original images are selected from the user-provided Sensor ProjectBook and official documentation from Texas Instruments, Pololu, Kingbright, KEC and Toshiba. Each view names its source; `ASSET_SOURCES.json` records all topic-to-image references. Manufacturer package images are labelled as package views, not claimed to be photographs. A functional diagram is not labelled as a physical cutaway.

The full PDF is not redistributed. Selected source images retain their original labels and attribution. See `THIRD_PARTY_NOTICES.txt` for attribution and the Anatomy license used in the earlier version of this project. No generated device artwork remains in the published page.

## עברית

63 הדגמות לימודיות ב־10 קטגוריות. עברית היא שפת ברירת המחדל; אפשר לבחור רוסית או אנגלית. פתחו נושא, שנו את המחוונים ועקבו אחר המנגנון והאותות. החישובים הם מודלים להמחשה ואינם מדידות מחומרה אמיתית.
