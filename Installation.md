##  Set up Raspberry OS
https://www.pragmaticlinux.com/2021/08/raspberry-pi-headless-setup-with-the-raspberry-pi-imager/

install
* libatlas-base-dev
* python3-pyaudio

## Connect the BME280 sensor
https://pypi.org/project/RPi.bme280/

Currenly relies on Screen sessions
(apt-get install screen)

## Set up your Meross smart plug
www.meross.com
Here the model used is MSS310 due to higher amp tolerance.
https://www.meross.com/Detail/128/Smart%20Wi-Fi%20Plug%20with%20Energy%20Monitor

Solution used for connecting with the smart plug
https://github.com/albertogeniola/MerossIot/wiki

## Set up I2C on your Raspberry PI
https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c

## Set up SQLite to record sensor data
https://linuxhint.com/install-set-up-sqlite-raspberry-pi/

Create a database, eg. bme280sqlite.db

table eg. weather

with columns
id, date, temp, hpa, power, voltage, current


## Set up Python
Download libraries using PIP
* smbus2
* RPi.bme280
* sqlite3
* meross_iot
* asyncio
* os
* bokeh
* numpy
* pandas
* board
* rpi_ws281x 
* adafruit-circuitpython-neopixel
* blinka

## Connect the Adafruit NeoPixel
https://learn.adafruit.com/adafruit-neopixel-uberguide/basic-connections

Setup CircuitPython
https://learn.adafruit.com/circuitpython-on-raspberrypi-linux/installing-circuitpython-on-raspberry-pi

https://learn.adafruit.com/neopixels-on-raspberry-pi/python-usage
The point of having two NeoPixels is to quickly see the recent data range. Any other output can be used.

## Set up Bokeh to generate charts of data
https://docs.bokeh.org/en/latest/docs/first_steps/installation.html


