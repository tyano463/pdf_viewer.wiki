| part no | name | 要否  | bland | price  | 備考 |
|-|-|-|-|-|-|
| RK3399-T | CPU | o | [瑞芯微电子](https://www.rockchip.fr/Rockchip%20RK3399%20TRM%20V1.3%20Part1.pdf) [(2)](https://www.rockchip.fr/Rockchip%20RK3399%20TRM%20V1.3%20Part2.pdf) |  | |
| - | 24MHz SMD Xtal | o | - |  | |
| PT5108E23E-18 | regulator | o | [powtech](http://www.sunnyqi.com/upLoad/product/month_1306/PT5108.pdf) | 700 | 3V3 -> 1V8 |
| UM3204H | level shefter | ? | [union semiconductor](http://www.union-ic.com/Upload/Datasheet/Datasheet_UM3204_Rev15.pdf) |  | GPIOのレベル変換なので要らない？<br>2箇所で使用されている |
| H9HCNNNBKUMLHR-NME | LPDDR4 2Gx2 | o | sk hynix | 2000 | organization: x16<br>データシートが見当たらないので代替品が望ましい<br>[Winbond](https://www.winbond.com/hq/support/documentation/downloadV2022.jsp?__locale=en&xmlPath=/support/resources/.content/item/DA00-W66AP6NBU.html&level=1)とか<br>その場合、caribrationやtraningは既存のままで動作するか不明 |
| NC/W25Q64FWZPIG | SPI NOR flash | ? | [Winbond](https://www.winbond.com/hq/support/documentation/downloadV2022.jsp?__locale=ja&xmlPath=/support/resources/.content/item/DA00-W25Q64FW.html&level=1) |  | ブートローダが格納されていると思われるが、何が入っているかわからない。<br>NCとあるので多分未接続 |
| AP6255/AP6335/AP6330/XZ3660V | Wifi + BT | ? | [ampak](https://rockchip.fr/ampak/AP6335_datasheet_V1.3_02102013.pdf) |  | |
| SWPA3012S4R7MT/1A | 4.7uH Power Inductor | ↑| [顺络电子](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/5341/SWPA_Series_DS.pdf) | | Wifiチップ用 |
|TF-CKT01-009D | TFカードスロット | o |  | | 代替品でもSDカードスロットでも問題なし |
| M.2 NGFF MKEY SOCKET | SSDコネクタ | - |  | | 不要 |
| ETA3521 | regulator | o |  |  | 5V0 -> 3V3<br>多分SSD用 |
| ESD5451N | ツェナーダイオード | | | | 音用なのでとりあえず不要 | 
| PJ322 | オーディオジャック | | | | 音用なのでとりあえず不要 |
| 2SK3018 | Power MOSFET | | | |  |
| AO3416 | Power MOSFET | | | | |
| RT9293B/TCS5527/MP3302 | LED Driver |  | [RICHTEK](https://www.richtek.com/assets/product_file/RT9293/DS9293-04.pdf) |  | |
| RK809-3 | PMIC | o | [瑞芯微电子](https://rockchip.fr/RK809%20datasheet%20V1.01.pdf) |  |  |
| BL24C016A-RRRC | EEPROM | | [上海贝岭](https://www.belling.com.cn/media/file_object/bel_product_en/BL24C16A/datasheet/BL24C02A04A08A16A_V1.95_en.pdf) | |これがBL1だと製造は難しい |
| RTL8211F-CG | イーサネット |  ||||
| CRY4_3R20X2R50X0R80 | 25MHz |  | ||イーサIC用|
| RK620-1 | eDP -> HDMI |  | ||||