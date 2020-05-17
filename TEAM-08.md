##  Kavya Hegde
## 1104

## Circuit diagram of subsystem 2 (sensing unit)-



















![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/circuitultrasonic.JPG)




































##  Ardunio Program  for subsystem 2 (SENSING UNIT)-




float time,distance; 




                  //declaration of variables for the duration of sound wave travel and for distance measurement.





 int trigpin=2;   



                  //attach pin D2 of Ardunio to pin trig of ultrasonic sensor.    




int echopin=3;         




                 //attach pin D3 of Ardunio to pin trig of ultrasonic sensor. 




void setup()


{



Serial.begin(9600);               




              // serial communication is starting.
 



pinMode(trigpin,OUTPUT);            




                 //set trigpin as an OUTPUT 




pinMode(echopin,INPUT);           




                 //set echopin as an INPUT
 




}
  





void loop()









{



digitalWrite(trigpin,LOW);  






                       //clears trigpin condition.



delayMicroseconds(5);






digitalWrite(trigpin,HIGH);







 
                       //sets trigpin active for 10 microseconds.





delayMicroseconds(10);




 

digitalWrite(trigpin,LOW);





time=pulseIn(echopin,HIGH); 









             //reads echo pin ,returns sound wave travel time in microseconds.









distance=(time*0.032)/2;                




                   //calculating distance








if(distance<=30)    





                     //checks  if condition,if distance is less than or equal to 30cm then prints as
                        obstacle detected else as No obstacle in serila monitor.












Serial.println("obstacle detected");









else










Serial.println("No obstacle");





}




## Bill of material for subsystem 2(SENSING UNIT)
|S.NO|Part Name|Materials with which the part is made up of|Specification of the parts|Quantity required|Fabrication|
|----|---------|--------------------------------------------|-------------------------|-----------------|-----------|
|1| Sensor|     -|Ultrasonic sensor|1|-|
|2|connecting cables|-|-|20-30|-|



## Bill of material for Notification unit
|S.NO|Part Name|Materials with which the part is made up of|Specification of the parts|Quantity required|Fabrication|
|----|---------|--------------------------------------------|-------------------------|-----------------|-----------|
|1.|  Buzzer|   - |  - |  1| |
|2.|connecting  cables| | | 05-10| |















## Manoj M
## 1145


##  Circuit diagram for subsystem 1 (MOBILITY UNIT)






![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/Mobility.png?raw=true)

















##  Aurdino code for subsystem 1 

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



##  Over all circuit diagram 





![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/Copy%20of%20Copy%20of%20Mobility.png)














## Arduino program for Notification Unit - Manoj M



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
  
  if( distance <= 30){              // If distance from the obstacle is less than 30cm 

      // Buzzer Code

    tone( 10, 600, 100);         // Send 600 Hz sound signal to buzzer for 100ms
    
    myservo1.write(0);            // servo returns to initial position.
    
    tone( 10, 600, 100);
    
    myservo2.write(0);
    
    tone( 10, 600, 100);
    
    myservo3.write(0);
    
    tone( 10, 600, 100);
    
    myservo4.write(0);
    
    tone( 10, 600, 100);
    
    for (pos = 0; pos <= 90 ; pos++) { // Two servo goes from 0 degrees to 90 degrees
    
    // in steps of 1 degree
    
    myservo1.write(pos);             // tell servo to go to position in variable 'pos'
    
    myservo2.write(pos);
    
    tone( 10, 600, 10);               // Send 600 Hz sound signal... for 10ms
    
    delay(15);				// waits 15ms for the servo to reach the position
    
  	}
  
    tone( 10, 400, 100);

    
    for (pos = 90; pos >= 0; pos--) { // Two servo goes from 90 degrees to 0 degrees
    
    myservo1.write(pos);             // tell servo to go to position in variable 'pos'
    
    myservo2.write(pos);
    
    tone( 10, 600, 10);
    
    delay(15);                       // waits 15ms for the servo to reach the position
    
  	}
  
    tone( 10, 400, 100);               
  
  }
            
}




## Seema Ager
## 1105



#  Mobility unit

## a. 3D Model of the subsystem 1 
### Click the link given below




[Mobility Unit](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/Mobility%20part.zip)












##   Flowchart of the Subsystem 1 




![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/S%20mobility%20flow.PNG)





















##  Overall flowchart -








![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/S%20OVERAL%20FLOW.PNG)












## Circuit diagram for Notification unit.









![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/buzzer.JPG)













##  Siddalingeshwar 
## 1169

## Bill of material for subsystem 1(Mobility unit)
|S.NO|Part Name|Materials with which the part is made up of|Specification of the parts|Quantity required|Fabrication|
|----|---------|--------------------------------------------|-------------------------|-----------------|-----------|
|1.|Micro controller|Ardunio Mega|AT2560|1|-|
|2.|Bread Broad|  -|  -|1| -|
|3.| Tower pro MG996 servo Motor|-|180' , 55gm, 4.8-7.2 volts|4|-|
|4.|Flippers|Acrylic sheets|9cm * 4cm  *  0.3cm|2|laser Cutting|
|5.|Adapter|-|5v|1|-|




















##  3D model for subsystem 2 (sensing unit)
###  Click the link given bellow

[Sensing unit](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/sensor%20assembly.zip)














##  Flowchart for subsystem 2 (sensing unit)


















## Flow chart for Notification Unit











![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/S.BUZZER%20FLOW.PNG)















































![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/S%20SENSOR%20FLOW.PNG)

## Vinod Indi
## 1155

# Casing
## k. 3D Model for subsystem 3 
### Click the link below

[Casing](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/Casing.zip)       


## Casing
##  3D Model for subsystem 3 
### Click the link below

[Casing](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/Casing.zip)       



#  The final assembly of 3D Model 
### Click the link given bellow


[Final Model Assembly](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/Robot%20assembly.zip) 




















#  Complete aurdino program 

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

  else

  {

      // Buzzer Code

    tone( 10, 600, 100);         // Send 600 Hz sound signal to buzzer for 100ms
    
    myservo1.write(0);            // servo returns to initial position.
    
    tone( 10, 600, 100);
    
    myservo2.write(0);
    
    tone( 10, 600, 100);
    
    myservo3.write(0);
    
    tone( 10, 600, 100);
    
    myservo4.write(0);
    
    tone( 10, 600, 100);
    
    for (pos = 0; pos <= 90 ; pos++) { // Two servo goes from 0 degrees to 90 degrees
    
    // in steps of 1 degree
    
    myservo1.write(pos);             // tell servo to go to position in variable 'pos'
    
    myservo2.write(pos);
    
    tone( 10, 600, 10);               // Send 600 Hz sound signal... for 10ms
    
    delay(15);				// waits 15ms for the servo to reach the position
    
  	}
  
    tone( 10, 400, 100);

    
    for (pos = 90; pos >= 0; pos--) { // Two servo goes from 90 degrees to 0 degrees
    
    myservo1.write(pos);             // tell servo to go to position in variable 'pos'
    
    myservo2.write(pos);
    
    tone( 10, 600, 10);
    
    delay(15);                       // waits 15ms for the servo to reach the position
    
  	}
  
    tone( 10, 400, 100);               
  
}
            
}











## BILL OF MATERIALS

|S.NO|Part Name|Materials with which the part is made up of|Specification of the parts|Quantity required|Fabrication|
|----|---------|--------------------------------------------|-------------------------|-----------------|-----------|
|1|Micro controller|Ardunio Mega|AT2560|1|-|
|2|   Bread Broad  |      -     |   -  |1|-|
|3| Tower pro MG996 servo Motor|-|180' , 55gm, 4.8-7.2 volts|4|-|
|4|Flippers|acrylic sheets|9cm * 4cm * 0.3cm|2|laser Cutting|
|5|Adapter|-|5v|1|-|
|6| Sensor|     -|Ultrasonic sensor|1|-|
|7|connecting cables|-|-|20-30|-|
|8|Body|acrylic sheet|30cm*15cm|1|Bending,laser cutting |
|9|Nuts|-|-|25-30|-|
|10|Bolts|-|-|30-40|-| 
|11|Buzzer|-| -|1|-|    