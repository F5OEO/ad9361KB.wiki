# Hardware

|      |   Pluto Revb |   Pluto Revc |Pluto Revc clone|   Pluto+ |   Pluto+ (3.3v) | Antsdr e200 | LibreSdr/ZynqSdr |PynqSDR|
|---       |:-:           |:-:           |:-:       |:-: |:-:            |:-:          |:-:|:-:|
|Manufacturer       |Analog Device             |Analog Device     |  PIAASDR  |Justin Peng/Howard Su| clone            |AntSDR            |? |regymm|
|Common price       |Replaced by Rev C             |280Euros     |170Euros |replaced by 3.3v ?    |234Euros            |430Euros           |190Euros |239Euros |
|RF Chipset       |AD9363             |AD9363     |AD9363 |AD9363    |AD9363            |AD9363            |AD9363 |AD9363 |
|USB OTG      |Yes             |Yes     |Yes |Yes    |Yes            |No            |yes |yes |
|USB debug      |No             |Yes|Yes     |No    |No            |Yes            |yes |yes |
|FPGA      |7010             |7010  |7010     |7010    |7010            |7020            |7020 |7020 |
|GigaEthernet  |no             |no|no     |yes    |yes            |yes            |yes |yes |
|RX/TX Channels   |1             |2 (pigtail->sma) |2 (pigtail->sma)    |2    |2(pigtail->sma)         |2(pigtail->sma)            |2 |2 |
|Ref Clock   |TCXO 40MHZ 20ppm   |TCXO 40MHZ 20ppm |TCXO 40MHZ 20ppm ?   |VCTCXO 40MHZ 0.5ppm    |VCTCXO 40MHZ 0.5ppm         |  VCTCXO 40MHZ 2ppm          |?         |
|Ext Clock   | No : soldering needed    |Yes |Yes but BUG    |Yes by jumper   |Yes         |  Yes          | Yes |Yes |
|Transmit Power|6dbm   |6dbm |6dbm    |    |        |10dbm          |? |? |
|Flash protection|yes   |yes |yes    |no    |no        |no          |? |? |
|SD Boot|no   |no |no    |yes    |yes       |yes          |yes |yes |
|Max Rx Bandwidth USB |8Mhz  |8Mhz|8Mhz    | 8Mhz |  8Mhz      |x          | | |
|Max Rx Bandwidth IP/USB rndis |7.5Mhz/6.25   |7.5Mhz/6.257.5Mhz/6.25    | 7.25Mhz   | 7.25Mhz        |   x       | | |
|Max Rx Bandwidth IP/USB ncm |4.25Mhz   |4.25Mhz|4.25Mhz    |  NA  |  NA      |   x       | | |
|Max Rx Bandwidth IP/USB ecm | 7.5Mhz  |7.5Mhz  |7.5Mhz   |  NA  |   NA     |   x       | | |
|Max Rx Bandwidth IP (otg adapter) |3.25Mhz   |3.25Mhz|3.25Mhz    | NA   | NA       | x         | | |
|Max Rx Bandwidth IP Gbe |x   |x|x    | 20Mhz   | 20Mhz       |          | |



# Software

|      |   Pluto Revb |   Pluto Revc |Pluto Revc clone|   Pluto+ |   Pluto+ Rev2 | Antsdr e200 | LibreSdr/ZynqSdr |PynqSDR|
|---       |:-:           |:-:           |:-:   |:-:       |:-:            |:-:          |:-:|:-:|
|Official Firmware base   |0.39           |0.39|0.37           |0.33       |0.33            |0.37          |||
|Latest Firmware date   |Oct 15, 2024            |Sep 20, 2023           |Jun 18, 2021       |           |          |||
|Linux Kernel version   |6.1           |6.1          |5.10  |5.4       |5.4            |          |||
|[Tezuka Firmware support](https://github.com/F5OEO/tezuka_fw)  |yes           |yes          |yes  |yes      |yes            |yes          |in progress|No|

