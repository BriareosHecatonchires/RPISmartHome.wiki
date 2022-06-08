##  Set up Raspberry OS
https://www.pragmaticlinux.com/2021/08/raspberry-pi-headless-setup-with-the-raspberry-pi-imager/

## Connect the BME280 sensor
https://pypi.org/project/RPi.bme280/

## Set up I2C on your Raspberry PI
https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c

## Set up SQLite to record sensor data
https://linuxhint.com/install-set-up-sqlite-raspberry-pi/

## Set up Python
Download libraries using PIP
smbus2
bme280
sqlite3
asyncio
os
numpy
pandas
board
neopixel

## Connect the Adafruit NeoPixel
https://learn.adafruit.com/adafruit-neopixel-uberguide/basic-connections
The point of having NeoPixels is to quickly see the recent data range. Any other output can be used.

## Set up Bokeh to generate charts of data
https://docs.bokeh.org/en/latest/docs/first_steps/installation.html

## Solution used for connecting with the smart plug
https://github.com/albertogeniola/MerossIot/wiki
