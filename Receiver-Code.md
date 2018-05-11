# Receiver Code 


#include <SPI.h>

#include <nRF24L01.h>

#include <RF24.h>

#include <LiquidCrystal.h>

RF24 radio(9, 10); // CE, CSN

const byte address[6] = "00001";

const int rs = 5, en = 6, d4 = 7, d5 = 4, d6 = 3, d7 = 2;

LiquidCrystal lcd(rs, en, d4, d5, d6, d7);


void setup() {

  Serial.begin(9600);

  radio.begin();

  radio.openReadingPipe(0, address);

  radio.setPALevel(RF24_PA_MIN);

  radio.startListening();

}

void loop() {


  if (radio.available()) {

    int values[3];
    
    radio.read(&values, sizeof(values));
 
    Serial.println(values[0]);
    Serial.println(values[1]);
    Serial.println(values[2]);
    delay(3000);

    // set up the LCD's number of columns and rows:
    lcd.begin(16, 2);
    //Print a message to the LCD.
    lcd.print("W:"); //water value
    lcd.print(values[2]);
    lcd.print(" T:"); //temp in celcius 
    lcd.print(values[0]);
    lcd.print("C");
    lcd.print(" H:"); //humidity percent 
    lcd.print(values[1]);
    lcd.print("%");

  }
}