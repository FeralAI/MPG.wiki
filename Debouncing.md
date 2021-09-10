If the `MPG.debounceMS` value is greater than 0, you will need to implement a function named `getMillis()` which returns a `uint32_t` value. Some common examples are:

```c++
// Arduino
uint32_t getMills() { return mills(); }
```

```c++
// Pico SDK
uint32_t getMillis() { return to_ms_since_boot(get_absolute_time()); }
```
