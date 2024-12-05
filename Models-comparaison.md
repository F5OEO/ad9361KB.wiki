# Models comparaison

|   Name   |   Pluto Revb |   Pluto Revc |   Pluto+ |   Pluto+ Rev2 | Antsdr e200 | LibreSdr/ZynqSdr |
|---       |:-:           |:-:           |:-:       |:-:            |:-:          |:-:|
|Manufacturer       |Analog Device             |Analog Device     |  ?  |? clone            |AntSDR            |? |
|RF Chipset       |AD9363             |AD9363     |AD9363    |AD9363            |AD9363            |AD9363 |
|USB OTG      |Yes             |Yes     |Yes    |Yes            |No            |yes |
|USB debug      |No             |Yes     |No    |No            |Yes            |yes |
|FPGA      |7010             |7010     |7010    |7010            |7020            |7020 |
|GigaEthernet  |no             |no     |yes    |yes            |yes            |yes |
|RX/TX Channels   |1             |2 (pigtail->sma)    |2    |2(pigtail->sma)         |2(pigtail->sma)            |2 |
|Ref Clock   |TCXO 40MHZ 20ppm   |TCXO 40MHZ 20ppm    |VCTCXO 40MHZ 0.5ppm    |VCTCXO 40MHZ 0.5ppm         |  VCTCXO 40MHZ 2ppm          |
|[Transmit Power|6dbm   |6dbm    |    |        |10dbm          |? |
|Max Rx Bandwidth USB |8Mhz  |8Mhz    |  |        |x          | |
|Max Rx Bandwidth IP/USB rndis |7.5Mhz   |7.5Mhz    |    |        |   x       | |
|Max Rx Bandwidth IP/USB ncm |4.25Mhz   |4.25Mhz    |    |        |   x       | |
|Max Rx Bandwidth IP/USB ecm | 7.5Mhz  |7.5Mhz    |    |        |   x       | |
|Max Rx Bandwidth IP (otg adapter) |3.25Mhz   |3.25Mhz    |3.25Mhz    |        | x         | |
|Max Rx Bandwidth IP Gbe |x   |x    |    |        |          | |