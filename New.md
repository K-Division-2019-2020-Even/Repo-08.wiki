## c. Circuit diagram for subsystem 1 - Manoj M






![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/Mobility.png?raw=true)

















## d. Aurdino code for subsystem 1 - Manoj M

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



## 6. Over all circuit diagram - Manoj M





![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/Brilliant%20Rottis-Juttuli.png)







































































# 7. Complete aurdino program - Vinod Indi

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
            





















## BILL OF MATERIALS-vinod Indi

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
|9|screws|-|-|25-30|-|
|10|Nuts|-|-|30-40|-|      





# 1. Mobility unit

## a. 3D Model of the subsystem 1 - Seema Ager
### Click the link given below




[Mobility Unit](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/Mobility%20part.zip)








 # 3. Casing
## k. 3D Model for subsystem 3 - Vinod Indi
### Click the link below

[Casing](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/Casing.zip)       





## b.  Flowchart of the Subsystem 1 - Seema Ager




![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/FLOWCHART%202.JPG?raw=true)




















































## e.Bill of material for subsystem 1-Siddalingeshwar 
|S.NO|Part Name|Materials with which the part is made up of|Specification of the parts|Quantity required|Fabrication|
|----|---------|--------------------------------------------|-------------------------|-----------------|-----------|
|1.|Micro controller|Ardunio Mega|AT2560|1|-|
|2.|Bread Broad|  -|  -|1| -|
|3.| Tower pro MG996 servo Motor|-|180' , 55gm, 4.8-7.2 volts|4|-|
|4.|Flippers|Acrylic sheets|9cm * 4cm  *  0.3cm|2|laser Cutting|
|5.|Adapter|-|5v|1|-|



















# 2. Sensing Unit
## f. 3D model for subsystem 2 - Siddalingeshwar 
###  Click the link given bellow

[Sensing unit](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/sensor%20assembly.zip)














## g. Flowchart for subsystem 2 - Siddalingeshwar
![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/flow%20chart.jpeg)

























## h. Circuit diagram of subsystem 2 - Kavya Hegde



















![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/circuitultrasonic.JPG)




































## i. Ardunio Program  for subsystem 2 - Kavya Hegde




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




## j.Bill of material for subsystem 2-kavya Hegde
|S.NO|Part Name|Materials with which the part is made up of|Specification of the parts|Quantity required|Fabrication|
|----|---------|--------------------------------------------|-------------------------|-----------------|-----------|
|1| Sensor|     -|Ultrasonic sensor|1|-|
|2|connecting cables|-|-|20-30|-|




















## l.bill of material for subsystem 3
|S.NO|Part Name|Materials with which the part is made up of|Specification of the parts|Quantity required|Fabrication|
|----|---------|--------------------------------------------|-------------------------|-----------------|-----------|
|1|Body|Acrylic sheet|30cm*15cm|1|laser Cutting and Bending |
|2|screws|-|-|25-30|-|
|3|Nuts|-|-|30-40|-|









# 4. The final assembly of 3D Model - Vinod Indi
### Click the link given bellow


[Final Model Assembly](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/Robot%20assembly.zip) 













# 5. Overall flowchart - Seema Ager








![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/FLOWCHART%20FULL.JPG)  






























    