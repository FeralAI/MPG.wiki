The heart of the library is the `MPG` class, and more specifically the virtual `MPG::setup()` and `MPG::read()` class methods that require implementation in your project. Use the `setup()` method for things like initializing microcontroller pins, performing analog calibration, etc., and the `read()` method to implement your platform-specific logic to fill the `MPG.state` member variable. That `state` variable is then used in other class methods for input processing (debouncing, SOCD cleaning, etc.) and to generate USB report data for the selected input type. Once implemented, typical usage of MPG will look kind of like this:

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
  if (mpg.pressedR3())
    mpg.inputMode = INPUT_MODE_HID;
  else if (mpg.pressedS1())
    mpg.inputMode = INPUT_MODE_SWITCH;
  else if (mpg.pressedS2())
    mpg.inputMode = INPUT_MODE_XINPUT;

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
