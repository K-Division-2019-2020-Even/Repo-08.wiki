 ### Ardunio Program  for sensing unit:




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











                                 