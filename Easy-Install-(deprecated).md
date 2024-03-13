# Deprecated
`esphome-flasher` has been deprecated, the project has been archived since July 2023.
Please see the even simpler install method [here](https://github.com/gkoh/furble/wiki/Easy-Web-Install).

# Summary
This guide is for users that _just want to make it work_.

Please be aware, `esphome-flasher` will wipe any and all settings from the M5StickC each time it is programmed.
This means that all settings and Bluetooth pairings will need to be reset and repeated when you flash the M5StickC with new firmware.

# Download `esphome-flasher`
Go here https://github.com/esphome/esphome-flasher/releases and download the latest release (1.4.0 at time of writing).

# Download `furble`
Go here https://github.com/gkoh/furble/releases and download the latest release for your device (v1.0.0 at time of writing).

# Install `furble` Firmware to the M5StickC

## Run `esphome-flasher`
Run the `esphome-flasher` application previously downloaded, it should look like this:
![image](https://user-images.githubusercontent.com/5484552/202888843-066a3fdf-2cee-42c5-a716-e3479e12caba.png)

## Connect the M5StickC
Plug the M5StickC into your computer with the right cable, hit the refresh button and it should appear in the `Serial port` drop down list (here it is COM4):
![image](https://user-images.githubusercontent.com/5484552/202888888-bda2c48f-646b-4223-9e52-c50b14d9db91.png)

## Select the Firmware
Hit `Browse` and select the `furble` firmware previously downloaded, like thus:
![image](https://user-images.githubusercontent.com/5484552/202888923-60f86ce6-09e3-41af-ad90-c2b9981579e1.png)

## Flash `furble` to the M5StickC
Now click `Flash ESP` and it should start detecting, erasing and writing:
![image](https://user-images.githubusercontent.com/5484552/202888975-030b7b55-d5c5-4cbd-9c47-4302162764a6.png)

## Finished!
Success is usually indicated with "Done! Flashing is complete!":

![image](https://user-images.githubusercontent.com/5484552/202888993-5434e66f-3c68-4b7a-94dd-4934d43bf12e.png)

You may now disconnect the M5StickC and use it.