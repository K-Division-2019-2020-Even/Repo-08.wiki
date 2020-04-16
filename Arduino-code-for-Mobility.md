## Mobility code

#include <Servo.h>

Servo myservo1;     // create servo object to control a servo 

Servo myservo2;     // twelve servo objects can be created on most boards 

Servo myservo3;

Servo myservo4;

int pos = 0;        // variable to store the servo position

void setup() 

{

  myservo1.attach(4);  // attaches the servo on pin 4,5,6,7 to the servo object

  myservo2.attach(5);

  myservo3.attach(6);

  myservo4.attach(7);

}

void loop()

 {

  for (pos = 0; pos <= 90; pos++)     // Two servo goes from 0 degrees to 90 degrees

{ 

    // in steps of 1 degree

    myservo1.write(pos);             // tell servo to go to position in variable 'pos'

    myservo2.write(pos);

    delay(15);                      // waits 15ms for the servo to reach the position

  }

  for (pos = 0; pos <= 90; pos++) // Other two also goes from 0 degrees to 90 degrees

 {

    // in steps of 1 degree

    myservo3.write(pos);             // tell servo to go to position in variable 'pos'

    myservo4.write(pos);

    delay(15);                       // waits 15ms for the servo to reach the position

  }

  for (pos = 90; pos >= 0; pos--)   // Two servo goes from 90 degrees to 0 degrees

{

    myservo1.write(pos);             // tell servo to go to position in variable 'pos'

    myservo2.write(pos);

    delay(15);                       // waits 15ms for the servo to reach the position

 }

   for (pos = 90; pos >= 0; pos--)      // Two servo goes from 90 degrees to 0 degrees

{

    myservo3.write(pos);             // tell servo to go to position in variable 'pos'

    myservo4.write(pos);

    delay(15);                       // waits 15ms for the servo to reach the position

  }
  
}