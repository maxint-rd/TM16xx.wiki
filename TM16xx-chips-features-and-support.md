The table below list all (known) TM16xx chips, their main features and their state of support by the TM16xx library. 

Type   | Segments x digits    | Buttons      | Interface   | Support state | Notes
------ | -------------------- | ------------ | ------------|---------------|-------------
TM1616 | 7 x 4                | n/a          | DIN/CLK/STB | 1)            | 
TM1617 | 8 x 2 - 7 x 3        | 6 x 1        | DIN/CLK/STB?| 5)            | No datasheet found
TM1618 | 5 x 7 - 8 x 4        | 5 x 1 multi  | DIO/CLK/STB |               | Anode*
TM1620 | 8 x 6 - 10 x 4       | n/a          | DIN/CLK/STB |               |
TM1620B| 6 x 7 - 9 x 4        | 6 x 1        | DIN/CLK/STB |               |
TM1628 | 10 x 7 - 13 x 4      | 10 x 2 multi | DIO/CLK/STB |               |
TM1630 | 7 x 5 - 8 x 4        | 7 x 1 multi  | DIO/CLK/STB |               |
TM1637 | 8 x 6 (CA)           | 8 x 2 single | DIO/CLK     |               |
TM1638 | 10 x 8               | 8 x 3 multi  | DIO/CLK/STB |               | Anode/Inverted/QYF*
TM1640 | 8 x 16               | n/a          | DIN/CLK     |               | Anode*
TM1650 | 8 x 4                | 7 x 4 multi  | DIO/CLK     |               | Not real I2C SDA/SCL
TM1652 | 8 x 5 - 7 x 6        | n/a          | DIN         |               | Single data line
TM1668 | 10 x 7 - 13 x 4      | 10 x 2 multi | DIO/CLK/STB |               |

1) Tested to work on all supported platforms
2) Tested to work using derived TM16xxIC class (slightly larger)
3) Untested/experimental support via TM16xxIC class
4) Not supported, under investigation
5) Not supported (yet)

\* Alternative configurations TM1638QYF/TM1638Anode/InvertedTM1638, TM1618Anode and TM1640Anode are also supported.
