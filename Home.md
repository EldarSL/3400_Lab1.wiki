Welcome to the 3400_Lab1 wiki!



/*
  Blink
  Turns on an LED on for one second, then off for one second, repeatedly.

  Most Arduinos have an on-board LED you can control. On the Uno and
  Leonardo, it is attached to digital pin 13. If you're unsure what
  pin the on-board LED is connected to on your Arduino model, check
  the documentation at http://www.arduino.cc

  This example code is in the public domain.

  modified 8 May 2014
  by Scott Fitzgerald
 */
 #include <Servo.h>;

int val = 0;
int pinawesome = A0;
Servo Jonah;

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin 13 as an output.
  //pinMode(3, OUTPUT);
  //Serial.begin(9600);
  Jonah.attach(3);
    
}

// the loop function runs over and over again forever
void loop() {

  //delay(1000);
  //analogWrite(3, 200);
  //delay(200);
  //analogWrite(3, 10);
  delay(2000);
  Jonah.write(180);
  delay(2000);
  Jonah.write(0);
//    delay(500);
// digitalWrite(1, HIGH);   // turn the LED on (HIGH is the voltage level)
//  delay(1000);              // wait for a second
//  digitalWrite(1, LOW);    // turn the LED off by making the voltage LOW
//  delay(1000);              // wait for a second
}