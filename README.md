# Adafruit_FreeTouch [![Build Status](https://github.com/adafruit/Adafruit_FreeTouch/workflows/Arduino%20Library%20CI/badge.svg)](https://github.com/adafruit/Adafruit_FreeTouch/actions)

A QTouch-compatible library

## Fork changes: non-blocking measurement

`measure()` and `measureRaw()` spin until the PTC finishes a conversion, which stalls the CPU for up to ~1 ms. This fork adds two methods that let you start a conversion and collect the result later, so the CPU stays free in between.

```cpp
void startMeasure();          // start a conversion and return immediately
bool poll(uint16_t* out);     // returns true and writes the normalized result when done; false if still converting
```

The result from `poll()` is normalized by the oversampling setting, the same as `measure()`.

Example:

```cpp
Adafruit_FreeTouch qt(A0, OVERSAMPLE_4, RESISTOR_50K, FREQ_MODE_NONE);

void setup() { qt.begin(); qt.startMeasure(); }

void loop() {
  uint16_t v;
  if (qt.poll(&v)) {
    // use v
    qt.startMeasure();   // start the next one
  }
}
```

Notes:
- The PTC performs one conversion at a time. With several pads, start them one after another, not in parallel.
- Don't call `startMeasure()` again before `poll()` returns true.
- `measure()` and `measureRaw()` behave as before.