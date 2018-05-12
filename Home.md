# Introduction
 This project is designed to be a weather system for a boat. On the boat would be the water sensor and humidity/ temperature detector which also would contain the Arduino and NRF24L01 transmitter. On land would be a NRF24L01 used as a receiver attached to LCD screen on another Arduino displaying the water level, temperature, and humidity percentage in the air. This would be helpful because the user would not need to go outside on the boat to learn all of this. Also if the boat is on the water and someone not on the boat would like to know this information the information would be available for them. 

# Description 

Attached to one of the Arduino's is the NRF24L01 chip, water sensor and the DHT11 sensor. The water sensor reads if any water is on it, while the DHT11 sensor detects the temperature (in celsius) and the percent of humidity that is in the air. This data then gets transmitted through the NRF24L01 chip to the other Arduino which contains an NRF24L01 chip being used as a receiver and an LCD screen which displays this data. The data is constantly being read and is updated on the screen every 3 seconds. 

# Parts
* Arduino Uno (2)
* Breadboard (2)
* Water Level Sensor 
* DHT11 Humidity Sensor 
* Liquid Crystal Display
* NRF24L01 chip (2)
* Wires 

# Added Values

 I looked at all of the references I have listed in a separate file and learned how each of the parts work separately and then referencing all of their codes created receiver and transmitter files. The code is adapted from each part but all together new. The code is written in Arduino. 



