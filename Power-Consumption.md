# Summary

As a battery operated device, power consumption is critical to extending battery life and usability.
The ESP32 has a history of fairly dismal power consumption issues. This is further exposed with `furble` where we only use the Bluetooth Low Energy component, but wear the cost of a shared WiFi system.

Previously, the Arduino framework was used to rapidly build a working system. However, improvements to the underlying ESP32 power management were unavailable due to a static Arduino configuration of the various ESP-IDF options. As of [#148](https://github.com/gkoh/furble/pull/148), we now have access to those power management options.

# Investigation

To determine the extent of if (or any) power consumption improvements, we assume the following:
* use 2 reference platforms
   * M5StickC Plus
   * M5Core2
* the M5Unified library provides a reasonable value of current throughput from the PMIC
* configure the ESP-IDF options sensibly
* run some comparable scenarios

## Scenarios

The following scenarios will be tested:
* using a different framework
   * with Arduino
   * with ESP-IDF and power management enabled
* with different backlight levels
   * minimum
   * 50%
   * maximum
* with maximum BLE transmit power
* with themes
   * dark
   * default (light)
* in the following modes
   * idle (eg. main menu)
   * with GPS attached
   * scanning
   * connected
   * connected and repeated focus input