The table below list all (known) TM16xx LED driver chips, their main features and their level of support (S1-S5) by the TM16xx library. 

Type   |Segments x digits|CC|CA| Buttons      | Interface   |S1|S2|S3|S4|S5| Notes
------ | --------------- |--|--| ------------ | ------------|--|--|--|--|--|-------------
TM1616 | 7 x 4           | x|  | n/a          | DIN/CLK/STB | x| x|  |  |  | 
TM1617 | 8 x 2 - 7 x 3   | x|  | 6 x 1        | DIN/CLK/STB?|  |  |  |  | x| No datasheet found
TM1618 | 5 x 7 - 8 x 4   | x| x| 5 x 1 multi  | DIO/CLK/STB | x| x|  |  |  | Anode*
TM1620 | 8 x 6 - 10 x 4  | x|  | n/a          | DIN/CLK/STB | x|  |  |  |  |
TM1620B| 6 x 7 - 9 x 4   | x| x| 6 x 1        | DIN/CLK/STB |  |  | x|  |  |
TM1623 | 11 x 7 - 14 x 4 | x| x| 10 x 3     | DI/DO/CLK/STB |  |  |  |  | x|
TM1624 | 11 x 7 - 14 x 4 | x| x| n/a          | DIN/CLK/STB | x| x|  |  |  |
TM1626A| 10 x 7 - 13 x 4 | x| x| 10 x 1       | DIO/CLK/STB |  |  |  |  |  |
TM1626B| 11 x 7 - 14 x 4 | x| x| 10 x 3       | DIO/CLK/STB |  |  |  |  |  |
TM1628 | 10 x 7 - 13 x 4 | x| x| 10 x 2 multi | DIO/CLK/STB | x|  |  |  |  |
TM1628A| 10 x 7 - 13 x 4 | x| x| 10 x 2 multi | DIO/CLK/STB |  |  | x|  |  | same as TM1628, but with internal pull-up/down resistors
TM1629 | 16 x 8          | x| x| 8 x 4      | DI/DO/CLK/STB |  |  |  |  | x|
TM1629A| 16 x 8          | x| x| n/a          | DIO/CLK/STB |  |  | x|  |  |
TM1629B| 14 x 8          | x| x| 8 x 2        | DIO/CLK/STB |  |  | x|  |  |
TM1629C| 15 x 8          | x| x| 8 x 1        | DIO/CLK/STB |  |  | x|  |  |
TM1629D| 12 x 8          | x| x| 8 x 4        | DIO/CLK/STB |  |  | x|  |  |
TM1630 | 7 x 5 - 8 x 4   | x|  | 7 x 1 multi  | DIO/CLK/STB | x|  |  |  |  |
TM1636 | 8 x 4           |  | x| 8 x 2        | DIO/CLK     | x| x|  |  |  |
TM1637 | 8 x 6           |  | x| 8 x 2 single | DIO/CLK     | x| x|  |  |  |
TM1638 | 10 x 8          | x| x| 8 x 3 multi  | DIO/CLK/STB | x|  |  |  |  | Anode/Inverted/QYF*
TM1639 | 8 x 8           | x| x| 4 x 2        | DIO/CLK/STB |  |  | x|  |  |
TM1640 | 8 x 16          | x| x| n/a          | DIN/CLK     | x|  |  |  |  | Anode*
TM1640B| 8 x 16          | x| x| n/a          | DIN/CLK     |  |  | x|  |  | No datasheet found?
TM1642 | 10 x 7 - 13 x 4 | x| x| 10 x 2       | DIO/CLK/STB |  |  | x|  |  | 
TM1643 | 8 x 16          | x| x| n/a          | DIN/CLK     |  |  | x|  |  | 
TM1648A| 10 x 7 - 13 x 4 | x| x| Touch        | I2C:SDA/SCK |  |  |  |  | x| 10Px4Nx3M CC I2C@0x50/touch/buzzer
TM1649 | 15 x 8          | x| x| 8 x 1        | 5-wire-SPI  |  |  |  |  | x| No datasheet found
TM1650 | 8 x 4           | x|  | 7 x 4 multi  | DIO/CLK     | x|  |  |  |  | 2-wire with ack
TM1651 | 7 x 4           |  | x| 7 x 1        | DIO/CLK     |  |  |  |  | x| 2-wire with ack
TM1652 | 8 x 5 - 7 x 6   | x| x| n/a          | DIN         | x|  |  |  |  | Single data line
TM1665 | 11 x 7 - 14 x 4 | x| x| 10 x 1       | DIO/CLK/STB |  |  | x|  |  | No datasheet found
TM1667 | 10 x 7 - 13 x 4 | x| x| 10 x 2       | DIO/CLK/STB |  |  | x|  |  | 
TM1668 | 10 x 7 - 13 x 4 | x| x| 10 x 2 multi | DIO/CLK/STB | x| x|  |  |  |
TM1680 | 32 x 8 - 24 x 16| x| x| n/a          | I2C:SDA/SCK |  |  |  | x|  | 24Px8Nx8M CC/CA, A0 must be wired low for 7-bit I2C address 0x73, see issue #2
TM1681 | 32 x 8 - 24 x 16| x| x| n/a          | 4-wire-ser  |  |  |  |  | x| like TM1680, but 4-wire serial interface: DATA/WR/RD/CS
TA6932 | 8 x 16          | x| x| n/a          | DIN/CLK/STB |  |  | x|  |  | similar to TM1640, but 3-wire interface

Display configuration:
- CC - main configuration is Common Cathode, alternative configuration is not possible
- CA - main configuration is Common Anode, alternative configuration is not possible
- CC+CA - main configuration is Common Cathode, alternative Common Anode is possible (support level S2/S3) 

Support levels:
- S1 - Tested to work using base class
- S2 - Tested to work using (derived) TM16xxIC class (slightly larger)
- S3 - Untested, but has experimental support via TM16xxIC class
- S4 - Not supported, under investigation
- S5 - Not supported (yet)

Notes:
- \* Alternative configurations TM1638QYF/TM1638Anode/InvertedTM1638, TM1618Anode and TM1640Anode are also supported.
