When I tried to rebuild the project to write up the documents, I had trouble “claiming” the Particle Core.  I had a couple of other Wi-Fi and Bluetooth enabled boards around, so I played around with some of the other options. I didn’t have the resources to explore all of these options, but here are my initial thoughts.
 
### LoRa
This probably wouldn’t work from sinker to float, see here: https://www.thethingsnetwork.org/forum/t/underwater-range-of-lora/599/4
But it could be a good communication strategy from float back to home or data collection station
 
### Adafruit Bluefruit Feather
Adafruit Tutorial for 32u4 version: https://learn.adafruit.com/adafruit-feather-32u4-bluefruit-le/overview
Adafruit Tutorial for M0 version: https://learn.adafruit.com/adafruit-feather-m0-bluefruit-le/overview

This was wicked easy to get set up and communicating with my phone
Has accelerometer
If you were doing a floating sensor within bluetooth range of your phone, this could be a good option
Having a data logging option would be better though, because it’s streaming data.  It would be better to collect a lot of data and then download a big chunk all at once when in range of phone
 
### Adalogger Feather
Adafruit Tutorial here: https://learn.adafruit.com/adafruit-feather-32u4-adalogger/overview

Has a SD card for data collection.  This is nice, because it could collect a lot unsupervised.  But it would mean container must be openable
 
### Adafruit WIFI Feathers
Could try with either the HUZZAH or the [M0](https://www.adafruit.com/product/3010) version - haven't tried yet. 

 
### Adafruit GPS Shield
This is compatible with Feather M0 - I got this working really quickly, and having GPS and acceleration data along might be interesting.  I’m curious if you can stack the GPS shield and Adalogger.  Probably, haven’t tried it.
 
### Pi Zero with WiFi (Released after Hackathon)
 
### Tethered Sensors
Long cable back to land-based data collection system
