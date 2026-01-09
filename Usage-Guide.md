# Overview

## Menu System

### Menu Map

#### Main Screen

* [Connect](#Connect) (disabled if no saved connections)
* [Scan](#Scan)
* [Delete](#Delete) (disabled if no saved connections)
* [Settings](#Settings)
* [Off](#Off)

#### Connect

Displays a list of connectable targets. Once a target is connected, the following menu system is accessible:

* Remote
    * Shutter
    * Focus
    * Shutter Lock
* Interval
    * Start
    * Stop
      * Count
      * Delay
      * Shutter
* Disconnect

#### Scan

Requests a scan for target devices. Connectable targets will appear as a list.
If target successfully connects, the entry is saved and the 'Connected' menu system is displayed.

#### Delete

Saved entries are displayed for deletion.

#### Settings

A variety of options for customising `furble`.
The settings menu contains the following menu system:

* Backlight
   * Backlight brightness
   * Inactivity timeout
* [Features](#Features)
   * Faux-NY
   * Infinite-Reconnect
   * Multi-Connect
* GPS
   * GPS
   * GPS baud 115200 (if GPS enabled)
   * GPS Data (if GPS enabled)
* Timer
   * Count
   * Delay
   * Shutter
* Theme
* TX Power
* About

#### Off

Power off the device.

# Navigation

## Touch Screen

## Physical Buttons

### M5StickC Devices

### M5Stack Devices

## Features

Individual features are enabled under `Settings->Features`. Features modify the system behaviour in subtle ways with specific purpose.

## Descriptions

### Faux-NY

A pun on 'Sony' and 'phony', this is primarily a debug tool for testing.
`Faux-NY` is a fully virtual target camera that will:
* always appear when scanning
* always connect

It has proven incredibly useful for testing changes to the user interface without requiring an actual camera.

### Infinite-ReConnect

This is useful for using `furble` as a passive, always on GPS data source.
With this, `furble` will attempt to reconnect to the camera indefinitely.
You don't need to turn on this setting if you are actively using the remote.

> [!WARNING]
> This will not be kind to battery life

### Multi-Connect

Multi-Connect enables simultaneous connection to multiple cameras to synchronise
remote shutter control. Up to 9 (ESP32 hardware limit) cameras can be
simultaneously controlled.

To use:
* Pair with one or more cameras
* Enable `Settings->Features->Multi-Connect`
* In `Connect` select one or more cameras
* Select `Multi-Connect`
   * Selected cameras will be connected in sequence
* If all cameras are connected, the standard remote control is shown