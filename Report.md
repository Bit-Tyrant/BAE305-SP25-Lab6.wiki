# Lab 6 -- Moving with Purpose: Sensing and Mobility
***

By: Zachary Lloyd, Andrew Meade, Z Uruakpa

***
## Summary
***

The goal of this lab was to introduce the use of an ultrasonic sensor for object detection and distance measurement, as well as to develop a program to control the movement of a robot using motors and a motor driver. The lab focused on integrating the ultrasonic sensor with the RedBoard (Arduino Uno) to measure distances and prevent the robot from colliding with obstacles. Additionally, the lab explored the use of an H-Bridge motor driver to control the direction and speed of two motors, simulating basic robotic mobility.

The work performed included connecting the ultrasonic sensor to the RedBoard, programming it to measure distances, and testing its resolution and precision. Next, the motors and motor driver were connected, and a program was written to control the motors at different speeds (slow, medium, fast) and directions (forward, backward, left, right). Finally, the ultrasonic sensor was integrated into the motor control program to stop the motors when an obstacle was detected within 10 cm. The outcome was a functional robot capable of measuring distances, moving in various directions, and avoiding collisions autonomously.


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
This lab provided valuable hands-on experience with ultrasonic sensors and motor control using the Arduino platform. Key takeaways include understanding how ultrasonic sensors work to measure distances using echolocation, as well as how to program and control motors using an H-Bridge motor driver. The integration of the ultrasonic sensor with motor control demonstrated the importance of real-time sensing and decision-making in robotics, particularly for avoiding collisions.

Additionally, the lab highlighted the practical challenges of working with sensors and actuators, such as ensuring accurate distance measurements and calibrating motor speeds. The successful implementation of the collision avoidance algorithm reinforced the concept of combining hardware (sensors, motors) and software (Arduino code) to achieve a functional robotic system. Overall, this lab deepened my understanding of robotics fundamentals, including sensing, mobility, and autonomous decision-making.