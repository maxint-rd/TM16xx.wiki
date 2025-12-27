
|Use|Function|
|---------------|------------|
Constructor | [`TM16xxButtons(TM16xx *pTM16xx, byte nMaxButtons=TM16XX_BUTTONS_MAXBUTTONSLOTS)`](#constructor-tm16xxbuttonstm16xx-ptm16xx-byte-nmaxbuttonstm16xx_buttons_maxbuttonslots)
Set click timing | [`void setClickTicks(int ticks)`](#void-setclickticksint-ticks)
Set long press timing | [`void setLongPressTicks(int ticks)`](#void-setlongpressticksint-ticks)
Attach event callback | [`void attachEventHandler(callbackTM16xxButtonsEvent newFunction)`](#void-attacheventhandlercallbacktm16xxbuttonsevent-newfunction)
Attach release callback | [`void attachRelease(callbackTM16xxButtons newFunction)`](#void-attachreleasecallbacktm16xxbuttons-newfunction)
Attach click callback | [`void attachClick(callbackTM16xxButtons newFunction)`](#void-attachclickcallbacktm16xxbuttons-newfunction)
Attach double click callback | [`void attachDoubleClick(callbackTM16xxButtons newFunction)`](#void-attachdoubleclickcallbacktm16xxbuttons-newfunction)
Attach long press start callback | [`void attachLongPressStart(callbackTM16xxButtons newFunction)`](#void-attachlongpressstartcallbacktm16xxbuttons-newfunction)
Attach long press stop callback | [`void attachLongPressStop(callbackTM16xxButtons newFunction)`](#void-attachlongpressstopcallbacktm16xxbuttons-newfunction)
Attach long press callback | [`void attachDuringLongPress(callbackTM16xxButtons newFunction)`](#void-attachduringlongpresscallbacktm16xxbuttons-newfunction)
Update button states | [`uint32_t tick(void)`](#uint32_t-tickvoid)
Simulate button event| [`void tick(byte nButton, bool level)`](#void-tickbyte-nbutton-bool-level)
Check if button is pressed | [`bool isPressed(byte nButton)`](#bool-ispressedbyte-nbutton)
Check if button is long pressed | [`bool isLongPressed(byte nButton)`](#bool-islongpressedbyte-nbutton)
Check how long button is pressed | [`int getPressedTicks(byte nButton)`](#int-getpressedticksbyte-nbutton)
Reset state of all buttons | [`void reset(void)`](#void-resetvoid)

A complete example can be found [here](https://github.com/maxint-rd/TM16xx/tree/master/examples):
 - [TM16xxButtons_clicks](https://github.com/maxint-rd/TM16xx/tree/master/examples/TM16xxButtons_clicks)

------------------------

### **TM16xxButtons class functions**
The TM16xxButtons class supports the key-scanning features found in many TM16xx chips. The implementation is similar to the [OneButton library](https://github.com/mathertel/OneButton) by Matthias Hertel. It extends the [`getButtons()`](https://github.com/maxint-rd/TM16xx/wiki/TM16xx-base-class-reference#uint32_t-getbuttons) function of the base class and provides these features:
 - setting callback functions
 - multi-state keys: Press, LongPress, Click, Doubleclick
 - tracking button state of combined key presses

These are some TM16xx chips that support key-scanning:
chip | buttons
|---------------|------------|
TM1628  | 10 x 2 multi
TM1630  | 7 x 1 multi
TM1637  | 8 x 2 single
TM1638  |  8 x 3 multi
TM1650  | 7 x 4 single
TM1668  | 10 x 2 multi

A full overview of all the TM16xx chips and their support for key scanning can be found [here](https://github.com/maxint-rd/TM16xx/wiki/TM16xx-chips-features-and-support).

------------------------

#### **Constructor: `TM16xxButtons(TM16xx *pTM16xx, byte nMaxButtons=TM16XX_BUTTONS_MAXBUTTONSLOTS)`** 
Using a pointer to a [TM16xx object](./TM16xx-base-class-reference), the TM16xxButtons object can be created.
 - `TM16xx *pTM16xx` - pointer to a chip specific TM16xx object
 - `byte nMaxButtons` - number of slots to reserve for storing button events. Normally not specified.

After creating the TM16xxButtons object, it gives access to additional functions to process buttons being pressed.

Example:
```C++
#include <TM1638.h>
#include <TM16xxButtons.h>

TM1638 module(8, 9, 7);   // DIO=8, CLK=9, STB=7
TM16xxButtons buttons(&module);    // specify TM16xx module object

void fnClick(byte nButton)
{ // Handle the click event by printing the number of the button that was clicked.
  // byte nButton is the button-number (first button is number 0)
  Serial.print(F("Button "));
  Serial.print(nButton);
  Serial.println(F(" click."));
}

void setup()
{
  buttons.attachClick(fnClick); // attach a handling function to the click event
  // do your other things
}

void loop()
{
  buttons.tick(); // check for button events
  // do your other things
}
```

Notes: 
- The value TM16XX_BUTTONS_MAXBUTTONSLOTS is used to reserve memory for storing button state information. It determines how many buttons can be tracked simultaneously. It is defined as 2 for small processors and 4 for larger processors.
- To use dynamic memory allocation TM16XX_OPT_BUTTONS_MALLOC can be set to 1 in TM16xxButtons.h.

#### **`void setClickTicks(int ticks)`**
Set the number of milliseconds after which a single click is assumed.
 - `int ticks` - the number of milliseconds. Default value is 500 ms.

#### **`void setLongPressTicks(int ticks)`**
Set the number of milliseconds after which a long press is assumed.
 - `int ticks` - the number of milliseconds. Default value is 1000 ms.

#### **`void attachEventHandler(callbackTM16xxButtonsEvent newFunction)`**
Attach a single event handling callback function that will be called when a button event (such as a button press) occurred.

Note: To use this way of handling events `TM16XX_OPT_BUTTONS_EVENT` needs to be set to 1 in TM16xxButtons.h.
By default the library uses calling separate callback functions (see [here](#void-attachreleasecallbacktm16xxbuttons-newfunction)).

Callback function definition:
```void fnCallback(byte btEvent, byte nButton)```
 - `byte btEvent` - the number of the the event that occurred. See list below.
 - `byte nButton` - the number of the button for which the event occurred. First button has number 0.

When used the following events can occur:
 - `TM16XX_BUTTONS_EVENT_RELEASE` - button is released
 - `TM16XX_BUTTONS_EVENT_CLICK` - button is clicked
 - `TM16XX_BUTTONS_EVENT_DOUBLECLICK` - button is double-clicked
 - `TM16XX_BUTTONS_EVENT_LONGPRESSSTART` - button is long pressed
 - `TM16XX_BUTTONS_EVENT_LONGPRESSSTOP` - long pressed button is released
 - `TM16XX_BUTTONS_EVENT_LONGPRESSBUSY` - button is still long pressed

#### **`void attachRelease(callbackTM16xxButtons newFunction)`**
#### **`void attachClick(callbackTM16xxButtons newFunction)`**
#### **`void attachDoubleClick(callbackTM16xxButtons newFunction)`**
#### **`void attachLongPressStart(callbackTM16xxButtons newFunction)`**
#### **`void attachLongPressStop(callbackTM16xxButtons newFunction)`**
#### **`void attachDuringLongPress(callbackTM16xxButtons newFunction)`**
Attach a function that will be called when a specific button event occurred. 

Callback function definition:
```void fnCallback(byte nButton)```
 - `byte nButton` - the number of the button for which the event occurred. First button has number 0.

Example callback function:
```
void fnClick(byte nButton)
{ // Handle the click event
  Serial.print(F("Button "));
  Serial.print(nButton);
  Serial.println(F(" click."));
}
```

Usually the callback function is registered in the `setup()` function using its attach method: 
```
void setup()
{
  buttons.attachClick(fnClick); // attach a handling function to the click event
  // do your other things
}
```

#### **`uint32_t tick(void)`**
Check input of the configured pin and then advance the finite state machine (FSM).
Updates the state of each button and calls callback functions as needed.
The return value is a 32-bit value, containing the pressed state of each button. It is the value that was returned by [`getButtons()`](https://github.com/maxint-rd/TM16xx/wiki/TM16xx-base-class-reference#uint32_t-getbuttons).

Note: to properly handle buttons in a timely fashion, the `loop()` needs to be as tight as possible. Preferably it should _not_ contain calls to the `delay()` function. Instead of using `delay()` to time things, it is better to use `millis()` to track how much time has passed and act accordingly.

#### **`void tick(byte nButton, bool level)`**
Simulate button event. Advance the finite state machine (FSM) using the given level.
 - `byte nButton` - the number of the button simulate.
 - `bool level` - the new level (true means pressed, false means released).

This function is not used for normal button event processing, but it can be called to simulate button presses based on other input, such as the changing values of a motion detector or another sensor. Using this function no digital input pin is checked because the current level is given by the parameter.

#### **`bool isPressed(byte nButton)`**
Get the current pressed state for a specific button. 
 - `byte nButton` - the number of the button to check.

Returns false when not pressed or true when still pressed.

#### **`bool isLongPressed(byte nButton)`**
Get the current long pressed state for a specific button.
 - `byte nButton` - the number of the button to check.

Returns false when not pressed or true when still pressed.

#### **`int getPressedTicks(byte nButton)`**
Get the time a specific button is currently being pressed.
 - `byte nButton` - the number of the button to check.

Returns 0 when not pressed or the time in milliseconds when still pressed.

#### **`void reset(void)`**
Reset the state of all buttons to their initial value.
