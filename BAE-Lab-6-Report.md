# Lab 6 – Moving with Purpose: Sensing and Mobility for Basic Robot Applications

**Group Members:** Bailey DiOrio, Eva Collins  
**Date Submitted:** March 6th, 2026

---

# Introduction

The goal of this laboratory experiment was to learn how sensors and actuators can be used together to control the motion of a robotic system. In this lab we used an ultrasonic sensor to measure the distance between the robot and nearby objects and a motor driver to control two motors attached to the robot wheels. These components allowed the robot to detect obstacles and adjust its movement accordingly.

During the lab, the ultrasonic sensor was programmed to send a pulse of sound and measure the time required for the signal to return. This time was used to calculate distance. The motors were then controlled through serial commands to move forward, backward, left and right at different speeds. Finally, the programs were combined so that the robot would automatically stop when an obstacle was detected within 10 cm. The results demonstrated how sensors and actuators can work together to create a simple collision-avoidance robotic system.

---

# Methods / Tests

## Equipment

- Arduino RedBoard  
- Computer with Arduino IDE  
- SparkFun Inventor’s Kit  
- HC-SR04 Ultrasonic Sensor  
- TB6612FNG Motor Driver  
- Two DC motors  
- Jumper wires  

---

# Part 1 – Ultrasonic Sensor Distance Measurement

We connected the ultrasonic sensor HC-SR04 to the RedBoard microcontroller according to the provided circuit diagram. The trigger and echo pins were connected to digital pins on the board, and we used the Arduino IDE to write code that sent ultrasonic pulses and measured the time required for the echo to return after bouncing off an object. The program calculated the distance to an object and transmitted the values through the serial monitor. We used a ruler to place objects and known distances to verify the accuracy and precision of the sensor readings.

## Provided Sensor Code

```cpp
// HC-SR04 example sketch

// define the pin that triggers the ultrasonic pulse
const int trigPin = 9;

// define the pin that receives the echo signal
const int echoPin = 10;

// variables used to store the pulse duration and distance
float duration, distance;

void setup()
{
  // configure the trigger pin as an output so it can send a signal
  pinMode(trigPin, OUTPUT);

  // configure the echo pin as an input so it can read the returning signal
  pinMode(echoPin, INPUT);

  // start serial communication so the Arduino can send distance values to the computer
  Serial.begin(9600);
}

void loop()
{
  // ensure the trigger pin starts LOW
  digitalWrite(trigPin, LOW);

  // short delay to stabilize the signal
  delayMicroseconds(2);

  // send ultrasonic pulse by setting trigger pin HIGH
  digitalWrite(trigPin, HIGH);

  // maintain pulse for 10 microseconds
  delayMicroseconds(10);

  // stop the pulse
  digitalWrite(trigPin, LOW);

  // measure the time required for the echo signal to return
  duration = pulseIn(echoPin, HIGH);

  // calculate distance using the speed of sound
  distance = (duration * .0343) / 2;

  // print the word Distance to the serial monitor
  Serial.print("Distance: ");

  // print the calculated distance value
  Serial.println(distance);

  // wait before taking the next measurement
  delay(100);
}
```

---

# Part 2 – Motor Control

The motors were connected to the TB6612FNG motor driver. The driver allows the Arduino to control both the speed and direction of each motor using PWM signals. Serial commands were used to move the robot forward, backward, left, and right. 

## Provided Motor Code

```cpp
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/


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
String distance;               //the distance to travel in each direction

/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
}

/********************************************************************************/
void loop()
{
  if (digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(200);                                //drive the right wheel forward
        leftMotor(200);                                 //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(255);                                 //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(255);                                //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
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

---

# Results

## Part 1 – Ultrasonic Sensor Code Modifications

<img width="500" height="250" alt="Screenshot 2026-03-06 111526" src="https://github.com/user-attachments/assets/29324d9f-28a3-4d93-8f41-cb131d287074" />

_Figure 1: Schematic of Circuit for Part 1 (Figure from Sparkfun Inventor's Kit Manual)_

The provided ultrasonic sensor code was modified by changing the pin assignments used to connect the HC-SR04 sensor to the Arduino. In the original example code, the trigger and echo pins were set to pins 9 and 10. In the modified version, the trigger pin was reassigned to pin 11 and the echo pin was reassigned to pin 12 so that the wiring would be compatible with the rest of the robot circuitry. Other than the pin changes, the logic of the program remained the same. The sensor still sends an ultrasonic pulse, measures the return time using pulseIn(), calculates the distance using the speed of sound, and prints the measured distance to the serial monitor.

```cpp
// modified ultrasonic sensor code

// trigger pin moved to pin 11
const int trigPin = 11;

// echo pin moved to pin 12
const int echoPin = 12;

// variables used to store timing and distance
float duration, distance;

void setup()
{
  // configure trigger pin as output
  pinMode(trigPin, OUTPUT);

  // configure echo pin as input
  pinMode(echoPin, INPUT);

  // start serial communication
  Serial.begin(9600);
}

void loop()
{
  // ensure trigger pin starts LOW
  digitalWrite(trigPin, LOW);

  // delay for signal stability
  delayMicroseconds(2);

  // send ultrasonic burst
  digitalWrite(trigPin, HIGH);

  // maintain pulse
  delayMicroseconds(10);

  // stop trigger signal
  digitalWrite(trigPin, LOW);

  // measure return echo time
  duration = pulseIn(echoPin, HIGH);

  // calculate distance from time measurement
  distance = (duration * .0343) / 2;

  // print label to serial monitor
  Serial.print("Distance: ");

  // print calculated distance
  Serial.println(distance);

  // short delay before repeating measurement
  delay(100);
}
```

---

## Part 2 – Motor Control Code Modifications

<img width="500" height="370" alt="Screenshot 2026-03-06 112720" src="https://github.com/user-attachments/assets/cfc11615-41de-43e0-8462-bb05ab3d31d2" />
<img width="400" height="370" alt=IMG_0564" src="https://github.com/user-attachments/assets/5a94720f-540c-439a-b305-da2ad65a6e16" />

_Figures 2 & 3: Schematic and Built circuit for Part 2 (Schematic from Sparkfun Inventor's Kit Manual)_

We modified the provided motor control program from the SparkFun Inventor’s Kit to integrate the ultrasonic distance sensor and implement obstacle detection. We added additional variables for the ultrasonic trigger and echo pins, as well as variables to store the measured duration and calculated distance. We added code inside the main loop to continuously trigger the ultrasonic sensor, measure the return echo time, and calculate the distance to nearby objects. We then introduced a safety condition that checks whether the measured distance is less than 10 cm. If this condition is met, the program calls the stopMotors() function, which sets both motors to zero speed and immediately stops the robot. The modified code also introduced three selectable motor speed levels (slow, medium, and fast) controlled through serial commands. These modifications allow the robot to move using serial input while also automatically stopping when an obstacle is detected.

```cpp
//*
  Serial Controlled Robot WITH Obstacle Detection
  Motors stop automatically if object is closer than 10 cm
*/

// ---------------- Motor Pins ----------------

// Right Motor (Motor A)
const int AIN1 = 13;   // Control pin 1 for the right motor (sets direction)
const int AIN2 = 12;   // Control pin 2 for the right motor (sets direction)
const int PWMA = 11;   // PWM pin controlling speed of the right motor

// Left Motor (Motor B)
const int BIN1 = 8;    // Control pin 1 for the left motor (sets direction)
const int BIN2 = 9;    // Control pin 2 for the left motor (sets direction)
const int PWMB = 10;   // PWM pin controlling speed of the left motor

// ---------------- Ultrasonic Pins ----------------
const int trigPin = 6; // Pin used to trigger the ultrasonic sensor pulse
const int echoPin = 7; // Pin used to receive the echo signal from the sensor

// ---------------- Speed Levels ----------------
const int slowSpeed   = 80;   // PWM value representing slow motor speed
const int mediumSpeed = 150;  // PWM value representing medium motor speed
const int fastSpeed   = 255;  // PWM value representing maximum motor speed

String direction;   // Variable to store direction command received from serial
String speedLevel;  // Variable to store speed level command received from serial

float duration, distance; // Variables used to store echo time and calculated distance

void setup()
{
  // Motor pins
  pinMode(AIN1, OUTPUT); // Set right motor direction pin 1 as an output
  pinMode(AIN2, OUTPUT); // Set right motor direction pin 2 as an output
  pinMode(PWMA, OUTPUT); // Set right motor PWM speed pin as an output
  pinMode(BIN1, OUTPUT); // Set left motor direction pin 1 as an output
  pinMode(BIN2, OUTPUT); // Set left motor direction pin 2 as an output
  pinMode(PWMB, OUTPUT); // Set left motor PWM speed pin as an output

  // Ultrasonic pins
  pinMode(trigPin, OUTPUT); // Set trigger pin of ultrasonic sensor as output
  pinMode(echoPin, INPUT);  // Set echo pin of ultrasonic sensor as input

  Serial.begin(9600); // Start serial communication with the computer at 9600 baud

  Serial.println("Robot Ready"); // Print startup message to serial monitor
  Serial.println("Stops automatically if object < 10 cm"); // Inform user of safety feature
}

void loop()
{
  digitalWrite(trigPin, LOW);        // Ensure trigger pin starts LOW
  delayMicroseconds(2);              // Short delay for sensor stabilization
  digitalWrite(trigPin, HIGH);       // Send ultrasonic pulse by setting trigger HIGH
  delayMicroseconds(10);             // Keep trigger HIGH for 10 microseconds
  digitalWrite(trigPin, LOW);        // Set trigger LOW to finish pulse

  duration = pulseIn(echoPin, HIGH); // Measure how long the echo pin stays HIGH
  distance = (duration*.0343)/2;     // Convert time measurement into distance in centimeters
  Serial.print("Distance: ");        // Print label for distance reading
  Serial.println(distance);          // Print calculated distance value
  delay(100);                        // Short delay before next reading

  // ----------- Safety Stop -----------
if (duration, distance > 0 && duration, distance < 10) // Check if detected distance is between 0 and 10 cm
  {
    stopMotors(); // Stop both motors immediately
    Serial.println("Obstacle detected! Motors stopped."); // Print warning message
    delay(100); // Small delay after stopping
    return;   // Skip rest of the loop and restart loop cycle
  }

  // ----------- Serial Motor Control -----------
if (Serial.available() > 0) // Check if a serial command has been received
  {
    direction = Serial.readStringUntil(' '); // Read direction command until space character
    speedLevel = Serial.readStringUntil('\n'); // Read speed command until newline character

    int motorSpeed = 0; // Variable to store final PWM motor speed value

    if (speedLevel == "s") motorSpeed = slowSpeed;   // If speed command is "s", use slow speed
    else if (speedLevel == "m") motorSpeed = mediumSpeed; // If speed command is "m", use medium speed
    else if (speedLevel == "f") motorSpeed = fastSpeed;   // If speed command is "f", use fast speed

    if (direction == "f") // If direction command is forward
    {
      rightMotor(motorSpeed); // Run right motor forward
      leftMotor(motorSpeed);  // Run left motor forward
    }
    else if (direction == "b") // If direction command is backward
    {
      rightMotor(-motorSpeed); // Run right motor backward
      leftMotor(-motorSpeed);  // Run left motor backward
    }
    else if (direction == "r") // If direction command is turn right
    {
      rightMotor(-motorSpeed); // Run right motor backward
      leftMotor(motorSpeed);   // Run left motor forward
    }
    else if (direction == "l") // If direction command is turn left
    {
      rightMotor(motorSpeed);  // Run right motor forward
      leftMotor(-motorSpeed);  // Run left motor backward
    }
  }

delay(100); // Delay before restarting loop
}

// ---------------- Motor Functions ----------------

void rightMotor(int motorSpeed) // Function controlling right motor behavior
{
  if (motorSpeed > 0) // If speed value is positive (forward motion)
  {
    digitalWrite(AIN1, HIGH); // Set motor direction forward
    digitalWrite(AIN2, LOW);  // Set motor direction forward
  }
  else if (motorSpeed < 0) // If speed value is negative (reverse motion)
  {
    digitalWrite(AIN1, LOW);  // Set motor direction reverse
    digitalWrite(AIN2, HIGH); // Set motor direction reverse
  }
  else // If speed value is zero
  {
    digitalWrite(AIN1, LOW); // Disable motor direction pins
    digitalWrite(AIN2, LOW); // Stop the motor
  }

  analogWrite(PWMA, abs(motorSpeed)); // Set motor speed using PWM (absolute value)
}

void leftMotor(int motorSpeed) // Function controlling left motor behavior
{
  if (motorSpeed > 0) // If speed value is positive (forward motion)
  {
    digitalWrite(BIN1, HIGH); // Set motor direction forward
    digitalWrite(BIN2, LOW);  // Set motor direction forward
  }
  else if (motorSpeed < 0) // If speed value is negative (reverse motion)
  {
    digitalWrite(BIN1, LOW);  // Set motor direction reverse
    digitalWrite(BIN2, HIGH); // Set motor direction reverse
  }
  else // If speed value is zero
  {
    digitalWrite(BIN1, LOW); // Disable motor direction pins
    digitalWrite(BIN2, LOW); // Stop the motor
  }

  analogWrite(PWMB, abs(motorSpeed)); // Set motor speed using PWM (absolute value)
}

void stopMotors() // Function used to immediately stop both motors
{
  rightMotor(0); // Stop the right motor
  leftMotor(0);  // Stop the left motor
}
```

---

# Discussion

### Question 1: What is the resolution of this sensing system?

The resolution of the sensing system is the smallest change in distance that can be reliably detected by the ultrasonic sensor. It is determined by the ultrasonic sensor timing and the Arduino’s ability to measure the echo pulse duration. Based on the values given from the serial monitor, the resolution is 1/10th of a millimeter. However, factors such as sensor timing precision, surface reflectivity, and environmental conditions can affect the accuracy and repeatability of these measurements. When we were taking measurements, it was not as accurate, but it typically had a resolution of approximately 3-5 mm. This also could have been due to human error on our part.

---

### Question 2: Try to move your obstacle by a millimeter and determine qualitatively how precise it is.

When the obstacle was moved by approximately one millimeter, the readings from the ultrasonic sensor did not consistently change. The values tended to fluctuate slightly or remain the same between measurements. This indicates that the sensor does not reliably detect changes as small as one millimeter. Instead, the sensor provides more stable readings when the distance changes by several millimeters or centimeters. Therefore, while the system can measure distance reasonably well for robotic navigation, it is not precise enough to detect extremely small movements at the millimeter level. Our results were also likely skewed by human error. It was possible that the ruler was incorrectly placed or that we were holding our objects at an angle. This would explain why the sensor sometimes worked and sometimes was slightly inaccurate.

---

### Question 3: What is the minimum speed number for the motors to move forward?

During testing of the motor control program, several PWM speed values were attempted to determine the minimum value required for the motors to begin moving. It was observed that the motors did not rotate at very low speed values because the torque produced was not sufficient to overcome friction and inertia in the motor and drivetrain. The motors began to move reliably when the speed command was approximately in the range of 80–255. Below this value, the motors either moved inconsistently or did not move at all. Sometimes we could get the motors to move at a value of 60, but it was not consistent. Therefore, the minimum speed value for forward motion was determined to be approximately 60. Since it was inconsistent, we set our motor speed settings to 80 for the slow speed, 150 for the medium speed, and 255 for the fast speed.

---

# Conclusion

This laboratory experiment demonstrated how sensors and actuators can be combined to create an intelligent robotic system. The HC-SR04 ultrasonic sensor was used to measure the distance to nearby objects, and the TB6612FNG motor driver allowed the Arduino to control the speed and direction of two motors. By combining these components, the robot was able to detect obstacles and stop before colliding with them.

We successfully completed all components of this lab. Using the ultrasonic sensor HC-SR04, we were successfully able to measure the distance away from an object. We were also able to integrate our code to move the motors in four different directions (forward, backward, left, and right) and at three different speeds (fast [255], medium [150], and slow [80]). Finally, we were able to get the motors to stop when an object came within 10 cm of the sensor.

The lab reinforced important concepts related to sensor operation, motor control using an H-Bridge, and serial communication between the Arduino and the computer. It also demonstrated how programming logic can be used to integrate sensor feedback with actuator control, which is a fundamental concept in robotics and embedded systems.

