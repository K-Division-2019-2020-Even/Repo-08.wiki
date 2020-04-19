 #  Kavya Hegde
# 1104

## Circuit diagram of subsystem 2 (sensing unit)-



















![](https://github.com/K-Division-2019-2020-Even/Repo-08/blob/master/circuitultrasonic.JPG)




































## i. Ardunio Program  for subsystem 2 -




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




## Bill of material for subsystem 2
|S.NO|Part Name|Materials with which the part is made up of|Specification of the parts|Quantity required|Fabrication|
|----|---------|--------------------------------------------|-------------------------|-----------------|-----------|
|1| Sensor|     -|Ultrasonic sensor|1|-|
|2|connecting cables|-|-|20-30|-|


