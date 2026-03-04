# Lab 6 – Moving with Purpose: Sensing and Mobility for Basic Robot Applications

**Group Members:** Bailey DiOrio, Eva Collins  
**Date Submitted:** March 6th, 2026

---

# Introduction

The goal of this laboratory experiment was to learn how sensors and actuators can be used together to control the motion of a robotic system. In this lab we used an ultrasonic sensor to measure the distance between the robot and nearby objects and a motor driver to control two motors attached to the robot wheels. These components allowed the robot to detect obstacles and adjust its movement accordingly.

During the lab, the ultrasonic sensor was programmed to send a pulse of sound and measure the time required for the signal to return. This time was used to calculate distance. The motors were then controlled through serial commands to move forward, backward, and turn at different speeds. Finally, the programs were combined so that the robot would automatically stop when an obstacle was detected within 10 cm. The results demonstrated how sensors and actuators can work together to create a simple collision-avoidance robotic system.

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

## Schematics

Images of the following schematics should be inserted in this section:

- Ultrasonic Sensor Wiring (Figure 2 from the lab manual)  
- Motor Driver and Motor Wiring (Figure 3 from the lab manual)

These diagrams were used to properly connect the ultrasonic sensor, motor driver, and motors to the RedBoard.

---

# Part 1 – Ultrasonic Sensor Distance Measurement

The ultrasonic sensor HC-SR04 was connected to the RedBoard. The sensor works by sending a short ultrasonic pulse and measuring how long it takes for the echo to return after bouncing off an object. The Arduino measures this time and converts it to distance using the speed of sound.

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

The motors were connected to the TB6612FNG motor driver. The driver allows the Arduino to control both the speed and direction of each motor using PWM signals. Serial commands were used to move the robot forward, backward, and turn.

## Provided Motor Code

```cpp
// define control pin 1 for right motor
const int AIN1 = 13;

// define control pin 2 for right motor
const int AIN2 = 12;

// define PWM pin controlling speed of right motor
const int PWMA = 11;

// define PWM pin controlling speed of left motor
const int PWMB = 10;

// define control pin for left motor
const int BIN2 = 9;

// define control pin for left motor
const int BIN1 = 8;

// define switch pin used to turn robot on or off
int switchPin = 7;

// time required for the robot to move one inch
const int driveTime = 20;

// time required for the robot to rotate one degree
const int turnTime = 8;

// string storing direction command
String botDirection;

// string storing travel distance command
String distance;
```

---

# Results

## Modified Ultrasonic Sensor Code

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

## Modified Motor Code

```cpp
// main loop controlling robot movement

void loop()
{
  // check if the robot switch is turned ON
  if (digitalRead(7) == LOW)
  {
    // check if a serial command has been received
    if (Serial.available() > 0)
    {
      // read direction command from serial input
      botDirection = Serial.readStringUntil(' ');

      // read distance value from serial input
      distance = Serial.readStringUntil(' ');

      // print received command
      Serial.print(botDirection);

      // print space
      Serial.print(" ");

      // print numeric distance value
      Serial.println(distance.toInt());

      // command robot to move forward
      if (botDirection == "f")
      {
        rightMotor(200);
        leftMotor(200);
        rightMotor(0);
        leftMotor(0);
      }

      // command robot to move backward
      else if (botDirection == "b")
      {
        rightMotor(-200);
        leftMotor(-200);
        rightMotor(0);
        leftMotor(0);
      }

      // command robot to turn right
      else if (botDirection == "r")
      {
        rightMotor(-200);
        leftMotor(255);
        rightMotor(0);
        leftMotor(0);
      }

      // command robot to turn left
      else if (botDirection == "l")
      {
        rightMotor(255);
        leftMotor(-200);
        rightMotor(0);
        leftMotor(0);
      }
    }
  }

  // if the switch is off, stop the motors
  else
  {
    rightMotor(0);
    leftMotor(0);
  }
}
```

---

# Discussion

# Discussion

### Question 1: What is the resolution of this sensing system?

The resolution of the sensing system is determined by the ultrasonic sensor timing and the Arduino’s ability to measure the echo pulse duration. The HC-SR04 calculates distance using the speed of sound and the measured time of the returning echo. Because the Arduino measures time in microseconds and the speed of sound used in the program is approximately 0.0343 cm/µs, the theoretical resolution of the system is on the order of a few millimeters. In practice, the effective resolution is slightly larger due to noise, environmental conditions, and sensor limitations. Therefore, the sensing system can reliably detect changes in distance on the scale of a few millimeters rather than fractions of a millimeter.

---

### Question 2: Try to move your obstacle by a millimeter and determine qualitatively how precise it is.

When the obstacle was moved by approximately one millimeter, the readings from the ultrasonic sensor did not consistently change. The values tended to fluctuate slightly or remain the same between measurements. This indicates that the sensor does not reliably detect changes as small as one millimeter. Instead, the sensor provides more stable readings when the distance changes by several millimeters or centimeters. Therefore, while the system can measure distance reasonably well for robotic navigation, it is not precise enough to detect extremely small movements at the millimeter level.

---

### Question 3: What is the minimum speed number for the motors to move forward?

During testing of the motor control program, several PWM speed values were attempted to determine the minimum value required for the motors to begin moving. It was observed that the motors did not rotate at very low speed values because the torque produced was not sufficient to overcome friction and inertia in the motor and drivetrain. The motors began to move reliably when the speed command was approximately in the range of 150–200. Below this value, the motors either moved inconsistently or did not move at all. Therefore, the minimum effective speed value for forward motion was determined to be approximately 150.

---

### System Performance and Integration

After testing the ultrasonic sensor and motor control independently, both systems were combined into a single program. The ultrasonic sensor continuously measured the distance to objects in front of the robot while the motors were controlled through serial commands. The code was modified so that if the measured distance became less than 10 cm, the motors would immediately stop. This created a basic collision-avoidance system.

The integration of sensing and motor control demonstrates a fundamental robotics concept: feedback control. The robot uses sensor data to make decisions about its movement. If an obstacle is detected within the defined threshold distance, the program overrides motor commands and stops the robot to prevent a collision. This type of control system is similar to those used in many real-world applications such as automated vehicles, robotic navigation systems, and industrial automation.

Overall, the experiment demonstrated how sensor measurements can be used to control actuator behavior and how combining multiple subsystems allows a robot to interact intelligently with its environment.

---

# Conclusion

This laboratory experiment demonstrated how sensors and actuators can be combined to create an intelligent robotic system. The HC-SR04 ultrasonic sensor was used to measure the distance to nearby objects, and the TB6612FNG motor driver allowed the Arduino to control the speed and direction of two motors. By combining these components, the robot was able to detect obstacles and stop before colliding with them.

The lab reinforced important concepts related to sensor operation, motor control using an H-Bridge, and serial communication between the Arduino and the computer. It also demonstrated how programming logic can be used to integrate sensor feedback with actuator control, which is a fundamental concept in robotics and embedded systems.