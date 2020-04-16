# 1. Mobility unit

## a. 3D Model of the subsystem 1 - Seema Ager
### Click the link given below




[Mobility Unit](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/Mobility%20part.zip)












## b.  Flowchart of the Subsystem 1 - Seema Ager




![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/FLOWCHART%202.JPG?raw=true)





















## c. Circuit diagram for subsystem 1 - Manoj M






![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/Mobility.png?raw=true)































## Aurdino code for subsystem 1 - Manoj M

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

