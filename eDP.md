![edp_30pin](https://github.com/user-attachments/assets/78665c85-5a39-4847-9f96-0794541eab23)

|    | eDP   |              |                | LVDS         |                   |                    |                    |                        |                        |                      |                    |
|----|-------|--------------|----------------|--------------|-------------------|--------------------|--------------------|------------------------|------------------------|----------------------|--------------------|
| #  | 20pin | 30pin(2lane) | 40pin(w touch) | 40pin(4lane) | FI-X30pin 1L 6bit | FI-X 30pin 2L 6bit | FI-X 30pin 2L 8bit | IPEX 40pin 1L LED 6bit | IPEX 40pin 2L LED 6bit | DF14 20pin 1L 6/8bit | FI-X 30pin 1L 8bit |
| 1  | VLCD  | NC           | NC             | NC           | GND               | GND                | LVDS_O0-           | GND                    | GND                    | VCC                  | NC                 |
| 2  | VLCD  | HGND         | HGND           | HGND         | VCC               | VCC                | LVDS_O0+           | VCC                    | VCC                    | VCC                  | NC                 |
| 3  | GND   | EDP1_N       | EDP1_N         | EDP3_N       | VCC               | VCC                | LVDS_O1-           | VCC                    | VCC                    | GND                  | NC                 |
| 4  | GND   | EDP1_P       | EDP1_P         | EDP3_P       | NC/VCC_EDID       | NC/VCC_EDID        | LVDS_O1+           | NC/VCC_EDID            | NC/VCC_EDID            | GND                  | GND                |
| 5  | TX0-  | HGND         | HGND           | HGND         | NC/RESERVE        | NC/RESERVE         | LVDS_O2-           | NC/RESERVE             | NC/RESERVE             | LVDS_O0-             | LVDS_O0-           |
| 6  | TX0+  | EDP0_N       | EDP0_N         | EDP2_N       | NC/SCA_EDID       | NC/SCA_EDID        | LVDS_O2+           | NC/SCA_EDID            | NC/SCA_EDID            | LVDS_O0+             | LVDS_O0+           |
| 7  | TX1-  | EDP0_P       | EDP0_P         | EDP2_P       | NC/SCL_EDID       | NC/SCL_EDID        | GND                | NC/SCL_EDID            | NC/SCL_EDID            | GND                  | GND                |
| 8  | TX1+  | HGND         | HGND           | HGND         | LVDS_O0-          | LVDS_O0-           | LVDS_OC-           | LVDS_O0-               | LVDS_O0-               | LVDS_O1-             | LVDS_O1-           |
| 9  | TX2-  | AUX_P        | AUX_P          | EDP1_N       | LVDS_O0+          | LVDS_O0+           | LVDS_OC+           | LVDS_O0+               | LVDS_O0+               | LVDS_O1+             | LVDS_O1+           |
| 10 | TX2+  | AUX_N        | AUX_N          | EDP1_P       | GND               | GND                | LVDS_O3-           | GND                    | GND                    | GND                  | GND                |
| 11 | TX3-  | HGND         | HGND           | HGND         | LVDS_O1-          | LVDS_O1-           | LVDS_O3+           | LVDS_O1-               | LVDS_O1-               | LVDS_O2-             | LVDS_O2-           |
| 12 | TX3+  | LCD_VCC      | LCD_VCC        | EDP0_N       | LVDS_O1+          | LVDS_O1+           | LVDS_E0-           | LVDS_O1+               | LVDS_O1+               | LVDS_O2+             | LVDS_O2+           |
| 13 | GND   | LCD_VCC      | LCD_VCC        | EDP0_P       | GND               | GND                | LVDS_E0+           | GND                    | GND                    | GND                  | GND                |
| 14 | GND   | Selftest/NC  | Selftest/NC    | HGND         | LVDS_O2-          | LVDS_O2-           | GND                | LVDS_O2-               | LVDS_O2-               | LVDS_OC-             | LVDS_OC-           |
| 15 | AUX-  | LCD_GND      | LCD_GND        | AUX_P        | LVDS_O2+          | LVDS_O2+           | LVDS_E1-           | LVDS_O2+               | LVDS_O2+               | LVDS_OC+             | LVDS_OC+           |
| 16 | AUX+  | LCD_GND      | LCD_GND        | AUX_N        | GND               | GND                | LVDS_E1+           | GND                    | GND                    | GND                  | GND                |
| 17 | GND   | HPD          | HPD            | HGND         | LVDS_OC-          | LVDS_OC-           | GND                | LVDS_OC-               | LVDS_OC-               | LVDS_O3-             | LVDS_O3-           |
| 18 | GND   | BL_GND       | BL_GND         | LCD_VCC      | LVDS_OC+          | LVDS_OC+           | LVDS_E2-           | LVDS_OC+               | LVDS_OC+               | LVDS_O3+             | LVDS_O3+           |
| 19 | 3.3V  | BL_GND       | BL_GND         | LCD_VCC      | GND               | GND                | LVDS_E2+           | GND                    | GND                    | NC/GND               | GND                |
| 20 | NC    | BL_GND       | BL_GND         | LCD_VCC      | NC                | LVDS_E0-           | LVDS_EC-           | NC                     | LVDS_E0-               | NC                   | NC                 |
| 21 |       | BL_GND       | BL_GND         | LCD_VCC      | NC                | LVDS_E0+           | LVDS_EC+           | NC                     | LVDS_E0+               |                      | NC                 |
| 22 |       | BL_EN        | BL_EN          | Selftest/NC  | NC/GND            | GND                | LVDS_E3-           | NC/GND                 | GND                    |                      | NC                 |
| 23 |       | BL_PWM       | BL_PWM         | LCD_GND      | NC                | LVDS_E1-           | LVDS_E3+           | NC                     | LVDS_E1-               |                      | GND                |
| 24 |       | NC           | NC             | LCD_GND      | NC                | LVDS_E1+           | GND                | NC                     | LVDS_E1+               |                      | GND                |
| 25 |       | NC           | NC             | LCD_GND      | NC/GND            | GND                | NC                 | NC/GND                 | GND                    |                      | GND                |
| 26 |       | BL_PWR       | BL_PWR         | LCD_GND      | NC                | LVDS_E2-           | NC                 | NC                     | LVDS_E2-               |                      | VCC                |
| 27 |       | BL_PWR       | BL_PWR         | HPD          | NC                | LVDS_E2+           | NC                 | NC                     | LVDS_E2+               |                      | VCC                |
| 28 |       | BL_PWR       | BL_PWR         | BL_GND       | NC/GND            | GND                | VCC                | NC/GND                 | GND                    |                      | VCC                |
| 29 |       | BL_PWR       | BL_PWR         | BL_GND       | NC                | LVDS_EC-           | VCC                | NC                     | LVDS_EC-               |                      | VCC                |
| 30 |       | NC           | NC             | BL_GND       | NC                | LVDS_EC+           | VCC                | NC                     | LVDS_EC+               |                      | VCC                |
| 31 |       |              | TP_D-          | BL_GND       |                   |                    |                    | LED_GND                | LED_GND                |                      |                    |
| 32 |       |              | TP_D+          | BL_EN        |                   |                    |                    | LED_GND                | LED_GND                |                      |                    |
| 33 |       |              | GND            | BL_PWM       |                   |                    |                    | LED_GND                | LED_GND                |                      |                    |
| 34 |       |              | VSTP           | NC           |                   |                    |                    | NC                     | NC                     |                      |                    |
| 35 |       |              | VSTP           | NC           |                   |                    |                    | BL_PWM                 | BL_PWM                 |                      |                    |
| 36 |       |              | NC/TP_EN       | BL_PWR       |                   |                    |                    | BL_EN                  | BL_EN                  |                      |                    |
| 37 |       |              | TP_CLK         | BL_PWR       |                   |                    |                    | NC                     | NC                     |                      |                    |
| 38 |       |              | TP_DAT         | BL_PWR       |                   |                    |                    | LED_VCC                | LED_VCC                |                      |                    |
| 39 |       |              | TP_INT         | BL_PWR       |                   |                    |                    | LED_VCC                | LED_VCC                |                      |                    |
| 40 |       |              | TP_RST         | NC           |                   |                    |                    | LED_VCC                | LED_VCC                |                      |                    |


20pinは産業用標準というのがあるらしい  
[Liontronのページ](http://www.liontron.cn/d/file/Products/03/2022-10-09/68c36c25cf48d4528770e11b1af5ef2e.pdf)

上のコピー  
[px-3399_mainboard.pdf](https://github.com/user-attachments/files/18447744/px-3399_mainboard.pdf)

20pin -> 30pin  
https://flogbook.wordpress.com/2018/09/30/passive-displayport-to-edp-adapter/

![dp_to_edp](https://github.com/user-attachments/assets/9ceeaf5d-2a66-49b7-8767-650f596dc15f)

