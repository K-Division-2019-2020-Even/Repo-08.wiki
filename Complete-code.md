#include <Servo.h>

Servo myservo1;  // create servo object to control a servo

Servo myservo2;  // twelve servo objects can be created on most boards

Servo myservo3;

Servo myservo4;

int pos = 0;    // variable to store the servo position

int trigpin=2;  // attach pin D2 of Arduino to Echo pin

int echopin=3;  // attach pin D3 of Arduino to Trigger pin 

long time;    // variable for the time of sound wave travel

int distance; // variable for the distance measurement

void setup() {

  Serial.begin(9600);

  pinMode(trigpin,OUTPUT);   // Sets the trigPin as an OUTPUT

  pinMode(echopin,INPUT);    // Sets the echoPin as an INPUT

  myservo1.attach(4);        // attaches the servo on pin 4,5,6,7 to the servo object

  myservo2.attach(5);

  myservo3.attach(6);

  myservo4.attach(7);

}

void loop() 

{

  digitalWrite(trigpin,HIGH);

  delayMicroseconds(10);            // Sets the trigPin HIGH (ACTIVE) for 10 microseconds

  digitalWrite(trigpin,LOW);

  time = pulseIn(echopin , HIGH);    // Reads the echoPin, returns the sound wave travel time in microseconds

  distance=(time*0.034)/2;            // Calculating the distance
  
  if( distance >= 30){              // If distance from the obstacle is greater than 30cm 

    for (pos = 0; pos <= 90; pos++) { // Two servo goes from 0 degrees to 90 degrees
   
    // in steps of 1 degree
    
    myservo1.write(pos);             // tell servo to go to position in variable 'pos'
    
    myservo2.write(pos);

    delay(15);                      // waits 15ms for the servo to reach the position

  }

  for (pos = 0; pos <= 90; pos++) { // Other two also goes from 0 degrees to 90 degrees

    // in steps of 1 degree

    myservo3.write(pos);             // tell servo to go to position in variable 'pos'

    myservo4.write(pos);

    delay(15);                       // waits 15ms for the servo to reach the position

  }

  for (pos = 90; pos >= 0; pos--) { // Two servo goes from 90 degrees to 0 degrees

    myservo1.write(pos);             // tell servo to go to position in variable 'pos'

    myservo2.write(pos);

    delay(15);                       // waits 15ms for the servo to reach the position

  }

   for (pos = 90; pos >= 0; pos--) { // Two servo goes from 90 degrees to 0 degrees

   myservo3.write(pos);             // tell servo to go to position in variable 'pos'

    myservo4.write(pos);

    delay(15);                       // waits 15ms for the servo to reach the position

  }

  }

  
}