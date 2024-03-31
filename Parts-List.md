# Dual Clock Parts List

The clock can be adapted to suit different hardware options. Here is a list of the parts I used and some suggestions for alternatives.

## Microcontroller

I used a [Waveshare ESP32 S3 Zero](https://www.waveshare.com/wiki/ESP32-S3-Zero)
which is a useful little ESP32 board. Other smaller boards could be substituted. Larger ESP32 boards could be used but would probably require a larger case. Waveshare parts are widely available. An ESP32 S3 is probably significantly more powerful than necessary. It may be possible to
build the clock using a much cheaper ESP8266 such as a D1 Mini. Using a larger ESP32 development board would
require a larger case.

## Neo 7M GPS receiver

External antenna option useful to get a signal indoors. A compatible antenna will probably be available from eBay.

## HT16K33 4 digit LED display

Available from the usual suspects including eBay.

## 1.9", 170x320 pixel TFT display

Available from Aliexpress & eBay. Other similar sized displays might work. If you're not using the same part as me, you will need to edit User_Setup.h to suit.

## BH1750 light sensor

Available from Aliexpress & eBay.

## ClosedCube HDC1080 temperature & humidity sensor

**Update:** The HDC1080 returns a significantly different temperature to other sensors I have and I don't trust its accuracy. I am redesigning the clock to use a BME280.

Available from eBay in UK. Might be difficult to source outside UK and can be easily substituted with other I2C sensors. Just avoid the hopelessly inaccurate DHT11. Edit Sensors.cpp to suit your sensor.

## Adafruit Perma-Proto Small Mint Tin Size Breadboard PCB

Other solderable breadboards can be substituted.

## Female headers

## 10cm/4" Male to Female DuPont cables

## No2 x 13mm self tapping screws

6 off, to attach the case back & GPS module if you're using my case design.

## M2x10mm screws 

4 off, to attach the circuit board to the case if you're using my case design.