The heart of the library is the `MPG` class, and more specifically the virtual `MPG.setup()` and `MPG.read()` class methods which require implementation in your project. Use the `setup()` method for things like initializing microcontroller pins, performing analog calibration, etc., and the `read()` method to implement your platform-specific logic to fill the `MPG.state` member variable. The `state` variable is then used in other class methods for input processing (debouncing, SOCD cleaning, etc.) and to generate USB report data for the selected input type. A typical implementation will look something like this:

```c++
/*
 * MyAwesomeGamepad.ino
 */

#define GAMEPAD_DEBOUNCE_MILLIS 5

#include <MPG.h>

MPG mpg;

void setup() {
  mpg.setup(); // Runs your custom setup logic
  mpg.load();  // Get saved options if enabled
  mpg.read();  // Perform an initial button read so we can set input mode

  // Use the inlined `pressed` convenience methods
  InputMode lastInputMode = mpg.inputMode;
  if (mpg.pressedR3())
    mpg.inputMode = INPUT_MODE_HID;
  else if (mpg.pressedS1())
    mpg.inputMode = INPUT_MODE_SWITCH;
  else if (mpg.pressedS2())
    mpg.inputMode = INPUT_MODE_XINPUT;

  if (lastInputMode != mpg.inputMode)
    mpg.save(); // Input mode changed, better save it

  // TODO: Add your USB initialization logic here, something like:
  // setupHardware(mpg.inputMode);
}

void loop() {
  // Cache report pointer and size value
  static uint8_t *report;
  static const uint8_t reportSize = mpg.getReportSize();

  mpg.read();               // Read inputs
  mpg.debounce();           // Run debouncing if required
  mpg.hotkey();             // Check for hotkey changes, can react to returned hotkey action
  mpg.process();            // Process the raw inputs into a usable state
  report = mpg.getReport(); // Convert state to USB report for the selected input mode
  
  // TODO: Add your USB report sending logic here, something like:
  // sendReport(report, reportSize);
}

```

## Class Methods

For a basic implementation, only the `MPG.setup()` and `MPG.read()` methods will require implementation. For more control you should create an MPG subclass which overrides the necessary virtual methods.

### Core Methods

* `virtual void MPG::setup()` - **(Required)** Run setup logic like pin configuration, analog calibration, etc.
* `virtual void MPG::read()` - **(Required)** Read inputs and save them into `MPG.state`
* `virtual void MPG::load()` - Load the current gamepad options from persistent storage.
* `virtual void MPG::save()` - Save the current gamepad options to persistent storage.
* `void MPG::debounce()` - Run debouncing algorithm against gamepad inputs.
* `virtual GamepadHotkey MPG::hotkey()` - Check for hotkey presses.
* `void MPG::process()` - Run any "post-processing" on the inputs, like SOCD cleaning.
* `uint8_t *getReport()` - Converts the current state to a report of the selected input type. Returns pointer to report data.
* `uint8_t getReportSize()` - Get the report data size for the current input mode.

### Helper Methods

* `HIDReport *getHIDReport()` - Converts gamepad state into a HID report.
* `SwitchReport *getSwitchReport()` - Converts gamepad state into a Switch report.
* `XInputReport *getXInputReport()` - Converts gamepad state into an XInput report.
* `inline bool pressedButton(uint32_t buttonMask)` - Check if a button has been pressed. Called by other button helper methods:
  * `inline bool pressedUp()`
  * `inline bool pressedDown()`
  * `inline bool pressedLeft()`
  * `inline bool pressedRight()`
  * `inline bool pressedB1()`
  * `inline bool pressedB2()`
  * `inline bool pressedB3()`
  * `inline bool pressedB4()`
  * `inline bool pressedL1()`
  * `inline bool pressedR1()`
  * `inline bool pressedL2()`
  * `inline bool pressedR2()`
  * `inline bool pressedS1()`
  * `inline bool pressedS2()`
  * `inline bool pressedL3()`
  * `inline bool pressedR3()`
  * `inline bool pressedA1()`
  * `inline bool pressedA2()`
  * `inline bool pressedF1()`
  * `inline bool pressedF2()`
