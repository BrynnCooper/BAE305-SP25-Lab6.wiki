# BAE305-SP25-Lab6
Elizabeth’s and Brynn's Lab 6 Report
# Laboratory Report for Lab 6 of BAE305 Spring 2024
# Lab 6 – Sensing and Mobility for Basic Robot Applications
* By: Brynn Cooper and Elizabeth Frericks
* Date Submitted: March 12, 2025

# Summary

The goal of this lab is to learn about the ultrasonic sensor and how to control the movement of the robot's wheels. We developed a program for object detection, distance measurement, and to avoid collisions. 

# Materials

* Ultrasonic Sensor
* 2 Motors
* Motor Driver
* RedBoard
* A computer running Arduino IDE

# Methods/Tests

**Part 1 - Learn to listen**

1. First, we created the circuit shown below to connect the ultrasonic sensor to the redboard which we connected to the computer running Arduino IDE. A picture of our circuit is shown below the figure of the diagram. 

![image](https://github.com/user-attachments/assets/6c9afc54-02bc-44ed-9c8b-453b8f07c66c)

Figure 1: Image of connection of the ultrasonic sensor HC-SR04 to the RedBoard from lab instructions

![image](https://github.com/user-attachments/assets/e77c940b-2cf1-4e4c-afd9-ab4ddd83ec8c)

Figure 2: Our circuit connecting the ultrasonic sensor to the redboard. This sensor works by using the time it takes for an ultrasonic pulse that it sends out to hit a barrier and come back. 

2. Next, we programed an algorithm to the read the distance of an object from the sensor over serial communications and display it in the serial moniter. This code includes a setup section that begins the the program and a loop section that tells the sensor to read the distance over specific periods of time. The code we were provided by the website in the lab instructions is shown below: 

```c++ 

 * by Isaac100
 

const int trigPin = 9;
const int echoPin = 10;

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
```
**Part 2: Move it**
 
1. For the next part of this lab, we assembled a new circuit. We moved the ultrasonic connections on the redboard to pins 7 and 6 and assembled the circuit below. We did not include the sliding switch at the bottom of the figure. Below the graphic of the circuit, there is an image of our circuit setup, which includes the ultrasonic sensor. 

![image](https://github.com/user-attachments/assets/93b147b3-1d6b-4d29-aac5-c1aaa14eec7b)

Figure 3: Two Motor Connection Circuit from lab instructions. 

![image](https://github.com/user-attachments/assets/48412c38-ba92-4a8b-851d-e5473d3e5eff)

Figure 4: Circuit Set Up For Motor/ Ultrasonic Sensor Integration

2. Next, we wrote a program to control the movement of both motors. We modified the code below, which we retrieved from Sparkfun Inventor Kit's website. This code controls the two motors through direction and distance. We changed it to control the motors through direction and speed. These changes are shown in the Results section of this report. 

```c++
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
 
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

# Results

**Part 1 - Learn to Listen**

1. The code below is the code we retrieved from Arduino Project Hub with the pins modified to fit our circuit. 

```c++
* by Isaac100
 

const int trigPin = 11;
const int echoPin = 12;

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
```
2. After changing the code to the pins to match our circuit, we spent a few minutes testing if the sensor was correctly displaying the distance that objects were from it on the serial monitor using a ruler. We tested our hands, a sheet of paper, and our ipads, and the serial monitor correctly sensed the distance of every object. 

3. Next, we used the ruler to find the resolution of the sensing system, which is the minimum value the sensor can sense. We found that the resolution was 1.02 mm. Using the ruler, we determined how qualitatively precise the sensor was by slowly moving Brynn's hand closer and closer to the sensor. The sensor could sense every small minuscule change in the distance between her hand and the sensor. However, we found that the sensor could not sense the distance of foam. This is because foam absorbs all of the sound released from the sensor. 

**Part 2 - Move it**

4. For this part of the lab, we modified the code from the Sparkfun site so we could control the direction and the speed of the two motors. As shown in the code below, we changed the user input to a direction and a value for the speed (slow, medium, or high). We did this by adding an if/then statement that set the motor speed to specific values when the user entered the speed they wanted. We kept the direction section of the code so the motors were still able to go forward, backward, left, and right. 

```c++
/ Motor A (Right Motor) Pins
const int AIN1 = 13;
const int AIN2 = 12;
const int PWMA = 11;

// Motor B (Left Motor) Pins
const int PWMB = 10;
const int BIN2 = 9;
const int BIN1 = 8;

const int driveTime = 20;  // Time (ms) per inch
const int turnTime = 8;    // Time (ms) per degree

String botDirection;  // Stores direction command
String speedNumber;    // Stores speed level (slow, medium, fast)
int motorSpeed;       // Stores corresponding speed value



/********************************************************************************/
void setup() {
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);
  Serial.println("Enter a direction and speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Speed options: slow, medium, fast");
  Serial.println("Example: f slow");
}

/********************************************************************************/
void loop() {
  if (digitalRead(7) == LOW) {  // If switch is ON
    if (Serial.available() > 0) {
      botDirection = Serial.readStringUntil(' ');  // Read direction command
      speedNumber = Serial.readStringUntil('\n');  // Read speed level

      // Convert speed level to corresponding speed value
      if (speedNumber == "slow") {
        motorSpeed = 50;
      } else if (speedNumber == "medium") {
        motorSpeed = 150;
      } else if (speedNumber == "fast") {
        motorSpeed = 250;
      } else {
        Serial.println("Invalid speed. Use 'slow', 'medium', or 'fast'.");
        return;  // Exit the loop and wait for a valid input
      }

      Serial.print("Direction: ");
      Serial.print(botDirection);
      Serial.print(" | Speed: ");
      Serial.println(speedNumber);

      if (botDirection == "f") {  // Forward
        rightMotor(motorSpeed);
        leftMotor(motorSpeed);
      }
      else if (botDirection == "b") {  // Backward
        rightMotor(motorSpeed);
        leftMotor(motorSpeed);
      }
      else if (botDirection == "r") {  // Turn Right
        rightMotor(-motorSpeed);
        leftMotor(motorSpeed);
      }
      else if (botDirection == "l") {  // Turn Left
        rightMotor(-motorSpeed);
        leftMotor(motorSpeed);
      }
    }
  } else {
    stopMotors();
  }
}



/********************************************************************************/
void rightMotor(int speed) {
  if (speed > 0) {  // Forward
    digitalWrite(AIN1, HIGH);
    digitalWrite(AIN2, LOW);
  } else if (speed < 0) {  // Backward
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, HIGH);
    speed = -speed;  // Convert to positive for PWM
  } else {  // Stop
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, LOW);
  }
  analogWrite(PWMA, speed);
}

/********************************************************************************/
void leftMotor(int speed) {
  if (speed > 0) {  // Forward
    digitalWrite(BIN1, HIGH);
    digitalWrite(BIN2, LOW);
  } else if (speed < 0) {  // Backward
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, HIGH);
    speed = -speed;  // Convert to positive for PWM
  } else {  // Stop
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, LOW);
  }
  analogWrite(PWMB, speed);
}

/********************************************************************************/
void stopMotors() {
  rightMotor(0);
  leftMotor(0);
}
```

5. After doing some testing, we found that the minimum speed the motors could move forward was 20. 

# Discussion

**Part 1- Learn to listen**

**4a. What was the resolution of the sensing system?**

The resolution of the sensing system (the minimum value the sensor can sense) was 1.02mm. This sensor had a limitation on its resolution most likely due to the sensor and the way it processes echoes. Therefore, there is a minimum time requirement for the ultrasonic sensor to emit a sound wave and measure how long the echo returns.

**4b. Try to move your obstacle by a millimeter and determine qualitatively how precise it is.**

Using the ruler provided, we slowly moved Brynn’s hand closer and closer to the sensor. The sensor was able to sense every minute change in the distance between her hand and the sensor. (Using time it takes for ultrasonic pulse to hit a barrier and come back). We also found out that the sensor can't detect foam (it’s magical and absorbs all of the sound released from the sensor.)

**Part 2- Move It**

**3a. What is the minimum speed number for the motors to move forward?**

The minimum speed for the motors to move forward is 20. We discussed why there might be a minimum speed requirement for motors to move and we thought maybe its to ensure that the motor is efficiently operating or maybe to prevent overheating. Also, it could be due to design characteristics like a motor being designed to operate within a specific speed range.

One design decision that had an impact on our results was constructing our 'if-else' statement within the Part 2 code of this assignment. We originally were thinking of editing the digitalWrite codes within the leftMotor and rightMotor to where fast would be digitalWrite 'high, high'. Furthermore, medium speed would be 'high, slow', and slow speed would be 'slow, slow'. We quickly found out that this was faulty logic because the digitalWrite codes control which was the motor turns. Therefore, we found out the correct way was to establish the Speed level as slow when the motorSpeed was a specific number. Through this decision, we better realized what to do for an if-else statement.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we created two separate circuits with an ultrasonic sensor and used this sensor with applied code to detect objects and measure the distance from the sensor to various objects. We also worked with two motors, editing code to make them move at certain speeds 