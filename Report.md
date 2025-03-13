# Lab 6 -- Moving with Purpose: Sensing and Mobility
***

By: Zachary Lloyd, Andrew Meade, Z Uruakpa

***
## Summary
***

The goal of this lab was to introduce the use of an ultrasonic sensor for object detection and distance measurement, as well as to develop a program to control the movement of a robot using motors and a motor driver. The lab focused on integrating the ultrasonic sensor with the RedBoard (Arduino Uno) to measure distances and prevent the robot from colliding with obstacles. Additionally, the lab explored the use of an H-Bridge motor driver to control the direction and speed of two motors, simulating basic robotic mobility.

The work performed included connecting the ultrasonic sensor to the RedBoard, programming it to measure distances, and testing its resolution and precision. Next, the motors and motor driver were connected, and a program was written to control the motors at different speeds (slow, medium, fast) and directions (forward, backward, left, right). Finally, the ultrasonic sensor was integrated into the motor control program to stop the motors when an obstacle was detected within 10 cm. The outcome was a circuit that could measure distances, move in various directions and speeds, and avoid collisions.


***
## Materials
***

•	A Computer running Arduino IDE

•	SparkFun Inventor’s kit

&nbsp; o	RedBoard

&nbsp; o	Ultrasonic sensor

&nbsp; o	Two motors

&nbsp; o	Motor Driver


***
## Assembly Procedures
***

&nbsp; To test our code's ability to read and respond to the ultrasonic sensor, we placed a ruler parallel to the board and the direction of the sensor. Along this ruler we moved a solid object. First, holding the object, produced too much variability in the readings, likely due to the natural shaking of a hand. Second, moving an object with multiple protrusions yielded different results based on how close it was to those protrusions, which were more than a millimeter in depth from the Ultrasonic reader, so could be detected. Finally, simply using a stable object with a flat surface perpendicular to the lab counter, the algorithm was able to attain a stable reading. This object was then used for all tests that yielded results for the lab.

***
## Test Equipment
***

1.) Arduino IDE


***
## Test Procedures and Results
***

### Part 1: Ultrasonic Sensor Testing

**PRocedure:**

1. **Setup:**  
   - Connected the HC-SR04 ultrasonic sensor to the Red Board as shown in Figure 2 of the lab instructions.  
   - Connected the RedBoard to the computer and opened the Arduino IDE.  

2. **Code:**  
   - Programmed the Red Board to read distance measurements from the ultrasonic sensor and send the values in the serial port.  
   - Used the provided ruler to test the accuracy and resolution of the sensor.  
Below is our code for the Ultrasonic Sensor:

```cpp
const int trigPin = 6;  
const int echoPin = 7;

float duration, distance;
void setup() {  
	pinMode(trigPin, OUTPUT);  
	pinMode(echoPin, INPUT);  
	Serial.begin(9600);  
}  
void loop() {  
	digitalWrite(trigPin, LOW);  
	delayMicroseconds(2);  
	digitalWrite(trigPin, HIGH);  
	delayMicroseconds(10);  
	digitalWrite(trigPin, LOW); 
duration = pulseIn(echoPin, HIGH); 
distance = (duration*.0343)/2; 
Serial.print("Distance: ");  
	Serial.println(distance);  
	delay(100);  
}  
const int PWMB = 10; //speed control pin on the motor driver for the left motor
const int BIN2 = 9; //control pin 2 on the motor driver for the left motor
const int BIN1 = 8; //control pin 1 on the motor driver for the left motor


```

3. **Testing:**  
   - Placed an object at known distances on a ruler and compared to the sensor's output.  
   - Moved the object forward and backward in small increments (about 1 mm) to qualitatively assess the sensor's precision.  

**Results:**  
- The ultrasonic sensor measured distances with a resolution of hundredths of a centimeter, though this level of precision was not always reliable.  
- When adjusting the distance by moving the object forward and backward, the sensor readings were occasionally off by approximately 1 mm.  
- The sensor's accuracy improved at distances greater than 10 cm, where the readings became more consistent and reliable.  

***

### Part 2: Motor Control 

**Procedure:**

1. **Setup:**  
   - Moved the ultrasonic sensor connections to pins 7 and 6 on the RedBoard.  
   - Connected the RedBoard, motor driver (TB6612FNG), and two motors as shown in Figure 3 of the lab instructions.  

2. **Code:**  
   - Wrote a program to control the movement of both motors with serial commands for forward, backward, left, right(f,b,l,r)
   - Used serial commands to enter any speed from 0-255.  
   - Created additional code that integrated the ultrasonic sensor code to stop the motors when an obstacle was detected within 10 cm. 
Below is our final code combining the ultrasonic sensor and motor speed code with a function for stopping at 10cm: 
```cpp
const int trigPin = 6;  
const int echoPin = 7;

float duration, distance;


//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String Distance;
String speed;

void setup() {  
	
     //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  pinMode(trigPin, OUTPUT);  
	pinMode(echoPin, INPUT); 
  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
 
}  
void loop() {  
	 digitalWrite(trigPin, LOW);  
	delayMicroseconds(2);  
	digitalWrite(trigPin, HIGH);  
	delayMicroseconds(10);  
	digitalWrite(trigPin, LOW); 
duration = pulseIn(echoPin, HIGH); 
distance = (duration*.0343)/2; 
Serial.print("Distance: ");  
	Serial.println(distance);  
	delay(100);  
if (distance<10)
{
rightMotor(0);
leftMotor(0);
}
  if (digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      Distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space
      int speed=Distance.toInt();


      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(speed);

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(speed);                                //drive the right wheel forward
        leftMotor(speed);                                 //drive the left wheel forward
                                 //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-speed);                               //drive the right wheel forward
        leftMotor(-speed);                                //drive the left wheel forward
                                          //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-speed);                               //drive the right wheel forward
        leftMotor(speed);                                 //drive the left wheel forward
                                          //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(speed);                                //drive the right wheel forward
        leftMotor(-speed);                                //drive the left wheel forward
       ;                                   //turn the left motor off
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }

}  

/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}
```

3. **Testing:**  
   - Tested the motor control program by sending serial commands to move the robot forward, backward, and turn left/right at different speeds.  
   - Verified that the motors stopped when the ultrasonic sensor detected an obstacle within 10 cm.  

**Results:**  
- The motors successfully moved forward, backward, and turned left/right at the specified speeds.  
- The minimum speed required for the motors to move forward was **23**.  
- The collision avoidance system worked as expected: the motors stopped immediately when an obstacle was detected within 10 cm.  

***
***
## Discussion
***

What is the resolution of this sensing system? 

-Values up to the resolution of hundredths of a centimeter(2 decimal points) are displayed. 

***

Try to move your obstacle by a millimeter and determine qualitatively how precise it is. 

-A stable object can be fairly accurately measured at a particular distance, approximately within one millimeter. However, when the object is moved away, and then back to its original distance, the reading is not exactly the same. We noticed the variance was probably about a millimeter in either direction, so it's as imprecise as it could be within the bounds of its accuracy.

***

What is the minimum speed number for the motors to move forward? 

-23


***
## Conclusion
***
This lab provided valuable hands-on experience with ultrasonic sensors and motor control using the Arduino platform. Key takeaways include understanding how ultrasonic sensors work to measure distances using echolocation, as well as how to program and control motors using an H-Bridge motor driver. The integration of the ultrasonic sensor with motor control demonstrated the importance of integrating inputs and outputs in software in order to create systems that can respond to their environment, such as avoiding collisions.

Additionally, the lab highlighted the practical challenges of working with sensors and actuators, such as ensuring accurate distance measurements and calibrating motor speeds. The successful implementation of the collision avoidance code reinforced the concept of combining hardware (sensors, motors) and software (Arduino code) to achieve a functional system. Overall, this lab deepened my understanding of robotics fundamentals, including sensing, mobility, and software integration.