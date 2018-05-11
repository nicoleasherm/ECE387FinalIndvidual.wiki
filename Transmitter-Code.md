#include <SPI.h>

#include <nRF24L01.h>

#include <RF24.h>

#include <dht.h> 

#define DHT11_PIN 7 

RF24 radio(9, 10); // CE, CSN

const byte address[6] = "00001";

int values[3];
int watersensor = A0;
dht DHT;

void setup() {

  radio.begin();

  radio.openWritingPipe(address);

  radio.setPALevel(RF24_PA_MIN);

  radio.stopListening();
}

void loop() {
  
  int chk = DHT.read11(DHT11_PIN);

  int temperature = DHT.temperature;

  int  humidity = DHT.humidity; 

   values[0] = temperature;

   values[1] = humidity;

   values[2] = analogRead(watersensor);

   
  radio.write(&values, sizeof(values));
 
  delay(1000);
}
