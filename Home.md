# Welcome to the AlexaRFController-esp8266 wiki!
This page contains the basic information about the modifications that I've made to the starting example that you can find here: https://github.com/kakopappa/sinric

## Electronics
For this, your required to have some form of esp8266 device such as a wemos D1 mini etc.

To control the RF devices you need an RF transmitter module and I also needed a receiver module that let me get the codes required to control the devices. 

Youll have to connect the GND pin to ground, the VCC pin to the 3.3v pin and the data pin to pin to D2

## Setup
You need to sign up to Sinric on their website that is found here: https://sinric.com

You then need to add a device with the device type set to switch

Copy the API pin to the variable in the code called MyApiKey

Next, put the device code in the correct place as labeled in the code

Finaly fill in the information about your SSID and Password