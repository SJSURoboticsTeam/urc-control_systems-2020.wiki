Hello and welcome! Let's take a look at what we have so far.

# Standards Across Classes
Every class has a `Stop()` method. This will be called on in case things go terribly wrong and the rover becomes sentient.

# Higher Level

## DriveController
`DriveController` is in charge of managing the steering and speed of each wheel (a, b & c). For each wheel, `DriveController` has an instance of `HubMotor` and `ChiHaiServo` to control it. `DriveController` has a method `SetWheelXSpeedAndDirection` to control the forward and back motion of a given wheel and a `SetWheelXAngle` to set the steering of the wheel.

## ArmController
`ArmController` is in charge of controlling the shoulder, wrist and rotunda of the rover. To control the shouder and wrist, we must make use of the `ChiHaiServo` class to do so, and then the rotunda uses some servo that starts with "asemxa", but to make it simpler I call it `RotundaServo`.

# Mid Tier Level
These classes are called on by the higher level classes to get things done. These classes sit in the middle of other classes I made so they are Mid Tier.

## ChihaiServo
This class is in charge of moving the [Chihai motor](https://ae01.alicdn.com/kf/HTB1u9Q1aURIWKJjSZFgq6zoxXXax.jpg_q50.jpg) as a servo. To get this done it calls on the `MagneticEncoder` class to keep track of the orientation of the motor, and when to stop it. `ChihaiServo` also makes use of the `Drv8801` class to control the Chihai motor.

## RotundaServo
This class Inherits the `Servo` class, and the only differences changes are frequency and angle bounds so we can accurately turn the servo to an angle that we specify.

# Lowest Level Classes
These classes are the building blocks of the classes above. Any lower and we jump into `L1_Peripheral` classes in SJSU_Dev2

## HubMotor
HubMotor interfaces the board with the BLDC Loche M2 controller to turn the wheel. We will build this out to further control the fan and read the tachomoter. For now it uses a Gpio pin and a Pwm pin to act as direction and brake pin respectively.

## MagneticEncoder
MagneticEncoder talks to the...well...magnetic encoder. It uses I2C to do so and I don't know the registers to get it working properly so I'll read the datasheet.

## Drv8801
This class interfaces the board with the DRV8801 motor controller to properly control the Chihai motor. It only needs a pwm pin to turn the motor on and off and a Gpio pin to set the direction.