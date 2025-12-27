
|Use|Function|
|---------------|------------|
Single display constructor | [`TM16xxDisplay(TM16xx *pTM16xx, byte nNumDigits)`](#constructor-tm16xxdisplaytm16xx-ptm16xx-byte-nnumdigits)
Combined display constructor | [`TM16xxDisplay(TM16xx *apTM16xx[], byte nNumModules, byte nNumDigitsTotal)`](#combined-display-constructor-tm16xxdisplaytm16xx-aptm16xx-byte-nnummodules-byte-nnumdigitstotal)
Change brightness | [`setIntensity(byte intensity)`](#setintensitybyte-intensity)
Clear display | [`clear()`](#clear)
Flip display | [`setDisplayFlipped(bool flipped)`](#setdisplayflippedbool-flipped)
Display char* | [`setDisplayToString(const char* string, const word dots=0, const byte pos=0, const byte font[] = TM16XX_FONT_DEFAULT)`](#setdisplaytostringconst-char-string-const-word-dots0-const-byte-pos0-const-byte-font--tm16xx_font_default)
Display String | [`setDisplayToString(String string, const word dots=0, const byte pos=0, const byte font[] = TM16XX_FONT_DEFAULT)`](#setdisplaytostringstring-string-const-word-dots0-const-byte-pos0-const-byte-font--tm16xx_font_default)
Display error | [`setDisplayToError()`](#setdisplaytoerror)
Display decimal number | [`setDisplayToDecNumber(unsigned long number, byte dots, bool leadingZeros = true, const byte numberFont[] = TM16XX_NUMBER_FONT)`](#setdisplaytodecnumberunsigned-long-number-byte-dots-bool-leadingzeros--true-const-byte-numberfont--tm16xx_number_font)
Display signed number | [`setDisplayToSignedDecNumber(signed long number, byte dots, bool leadingZeros = true, const byte numberFont[] = TM16XX_NUMBER_FONT)`](#setdisplaytosigneddecnumbersigned-long-number-byte-dots-bool-leadingzeros--true-const-byte-numberfont--tm16xx_number_font)
Display hex number | [`setDisplayToHexNumber(unsigned long number, byte dots, bool leadingZeros = true, const byte numberFont[] = TM16XX_NUMBER_FONT)`](#setdisplaytohexnumberunsigned-long-number-byte-dots-bool-leadingzeros--true-const-byte-numberfont--tm16xx_number_font)
Display binary number | [`setDisplayToBinNumber(byte number, byte dots, const byte numberFont[] = TM16XX_NUMBER_FONT)`](#setdisplaytobinnumberbyte-number-byte-dots-const-byte-numberfont--tm16xx_number_font)
Set print cursor | [`setCursor(int8_t nPos)`](#setcursorint8_t-npos)
Print data| [`print()`](#print) [`println()`](#println)

Complete examples can be found [here](https://github.com/maxint-rd/TM16xx/tree/master/examples):
 - [TM16xxDisplay print](https://github.com/maxint-rd/TM16xx/tree/master/examples/TM16xxDisplay_Print)
 - [TM16xxDisplay scrolled print](https://github.com/maxint-rd/TM16xx/tree/master/examples/TM16xxDisplay_ScrolledPrint)


Interactive Wokwi examples for [`display.println()`](#println) on a TM1637 4-digit display: 
 - [Arduino Uno simulation](https://wokwi.com/projects/361918908322950145)
 - [ESP32 simulation](https://wokwi.com/projects/421321782868516865)
 - [RP2024 PICO simulation](https://wokwi.com/projects/421338920000306177)
 - [STM32 simulation](https://wokwi.com/projects/421339344580361217)

---


### **TM16xxDisplay class functions**

#### **Constructor: `TM16xxDisplay(TM16xx *pTM16xx, byte nNumDigits)`** 
Using a pointer to a [TM16xx object](./TM16xx-base-class-reference), the TM16xxDisplay object can be created.
 - `TM16xx *pTM16xx` - pointer to a chip specific TM16xx object
 - `byte nNumDigits` - number of digits used in the display
After creating the TM16xxDisplay object, it gives access to additional functions to show text or numbers on a display; such as the familiar `print()` and `println()` functions.

Usage:
```C++
#include <TM1637.h>

TM1637 module(3, 4);   // dataPin: 3, clockPin: 4 (no strobePin on TM1637)
TM16xxDisplay display(&module, 4); // pointer to TM1637 object, 4 digits
```

#### **Combined display constructor: `TM16xxDisplay(TM16xx *apTM16xx[], byte nNumModules, byte nNumDigitsTotal)`**
Combine multiple displays into a single display, e.g. for printing larger text.
 - TM16xx *apTM16xx[] - array of TM16xx object pointers
 - byte nNumModules - number of TM16xx objects
 - byte nNumDigitsTotal - total number of digits

Usage:
```C++
#include <TM1638.h>
#include <TM1637.h>

TM1638 module1(8, 9, 7);   // dataPin: 8, clockPin: 9, strobePin: 7, using default of 8 digits for TM1638
TM1637 module2(3, 4);   // dataPin: 3, clockPin: 4 (no strobePin on TM1637)
TM16xx * arr[]={&module1, &module2};  // make array of object pointers
TM16xxDisplay display(arr, 2, 12); // use the array that points to 2 modules, total of 12 digits
```

#### **`setIntensity(byte intensity)`**
Set the brightness of the display or switch it off.
 - `byte intensity` - intensity 0-7, 0=off, 7=bright

#### **`clear()`**
Clear the entire display.

Usage:
```C++
display.clear();
```

[___[example]___](https://github.com/maxint-rd/TM16xx/tree/master/examples/TM16xxDisplay_ScrolledPrint)

#### **`setDisplayFlipped(bool flipped)`**
Sets flipped state of the entire display (every digit is rotated 180 degrees)
 - `bool flipped` - flip the display: true, false. 

Note: when the display consists of multiple individual displays, all displays are flipped. 

#### **`setDisplayToString(const char* string, const word dots=0, const byte pos=0, const byte font[] = TM16XX_FONT_DEFAULT)`**
Set the display to show a C-string or char array.
 - `const char* string` - the C-string or char array to be displayed
 - `const word dots` - bitwise representation of the decimal point state between each digit (up to max 16 digits)
 - `const byte pos` - position to start displaying text. Default position is 0
 - `const byte font[]` - font used to display the text. Defaults to using the built-in 7-segment font

#### **`setDisplayToString(String string, const word dots=0, const byte pos=0, const byte font[] = TM16XX_FONT_DEFAULT)`**
Set the display to show a String object. Defaults to using the built-in 7-segment font.
 - `String string` - the String object to be displayed
 - `const word dots` - bitwise representation of the decimal point state between each digit (up to max 16 digits)
 - `const byte pos` - position to start displaying text. Default position is 0
 - `const byte font[]` - font used to display the text. Defaults to using the built-in 7-segment font

#### **`setDisplayToError()`**
Show the text "error". (Implemented for historic reasons. May become deprecated in later releases).

#### **`setDisplayToDecNumber(unsigned long number, byte dots, bool leadingZeros = true, const byte numberFont[] = TM16XX_NUMBER_FONT)`**
Set the display to a unsigned decimal number (with or without leading zeros).
 - `unsigned long number` - the multi-digit number to be displayed. Will be right aligned according the number of digits specified in the constructor
 - `byte dots` - bitwise representation of the decimal point state between each digit
 - `bool leadingZeros` - show or hide leading zeros. Default value is true
 - `const byte numberFont[]` - font used to display the numbers. Defaults to the hexadecimal 7-segment font

Usage:
```C++
display.setDisplayToDecNumber(1234, bit(2));  // show number 1234 with dot on position 2: 123.4
```

#### **`setDisplayToSignedDecNumber(signed long number, byte dots, bool leadingZeros = true, const byte numberFont[] = TM16XX_NUMBER_FONT)`**
Set the display to a signed decimal number (with or without leading zeros). Minus sign will be shown as needed on position 0 with the number right aligned.

 - `signed long number` - the multi-digit number to be displayed. Will be right aligned according the number of digits specified in the constructor
 - `byte dots` - bitwise representation of the decimal point state between each digit
 - `bool leadingZeros` - show or hide leading zeros. Default value is true
 - `const byte numberFont[]` - font used to display the numbers. Defaults to the hexadecimal 7-segment font

Usage:
```C++
display.setDisplayToSignedDecNumber(-1234, bit(2));  // show number -1234 with dot on position 2: -123.4
```

#### **`setDisplayToHexNumber(unsigned long number, byte dots, bool leadingZeros = true, const byte numberFont[] = TM16XX_NUMBER_FONT)`**
Set the display to a unsigned hexadecimal number (with or without leading zeros).

#### **`setDisplayToBinNumber(byte number, byte dots, const byte numberFont[] = TM16XX_NUMBER_FONT)`**
Set the display to a unsigned binary number.

#### **`setCursor(int8_t nPos)`**
Set the position for print() and println() to start printing.
 - int8_t nPos - print position. Can be negative to support scrolled printing. First position is 0.

[___[example]___](https://github.com/maxint-rd/TM16xx/tree/master/examples/TM16xxDisplay_ScrolledPrint)

#### **`print()`**
Prints data to display as human-readable ASCII text. Continue subsequent print()/println() at end of printed text.

[___[example]___](https://github.com/maxint-rd/TM16xx/tree/master/examples/TM16xxDisplay_ScrolledPrint)

#### **`println()`**
Prints data to display as human-readable ASCII text. Continue subsequent print()/println() at start of line.

[___[example]___](https://github.com/maxint-rd/TM16xx/tree/master/examples/TM16xxDisplay_ScrolledPrint)

The `print()`/`println()` functions can take many forms. Numbers are printed using an ASCII character for each digit. Floats are similarly printed as ASCII digits, defaulting to two decimal places. Bytes are printed as a single character. Characters and strings are printed as is. All numbers are printed left-aligned. See the [Arduino print reference](https://docs.arduino.cc/language-reference/en/functions/communication/serial/print/) for more details.

Examples:
 - `display.print(78, BIN);` displays "1001110"
 - `display.print(78, OCT);` displays "116"
 - `display.print(78, DEC);` displays "78"
 - `display.print(78, HEX);` displays "4E"
 - `display.print(1.23456, 0);` displays "1"
 - `display.print(1.23456, 2);` displays "1.23"
 - `display.print(1.23456, 4);` displays "1.2346"
 - `display.print("x="); display.print(123);` displays "x=123"

You can pass flash-memory based strings to display.print() by wrapping them with [F()](https://docs.arduino.cc/language-reference/en/variables/utilities/PROGMEM). For example:
 - `display.print(F("Hello World"));`  displays "Hell" on a four digit display. Multiple displays can be [combined](#combined-display-constructor-tm16xxdisplaytm16xx-aptm16xx-byte-nnummodules-byte-nnumdigitstotal) to form a larger display.