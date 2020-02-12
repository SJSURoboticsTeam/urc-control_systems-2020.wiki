By now we have seen how helpful the SJSU-Dev2 framework is to our project. Let's create some classes that we can make use of when it comes time to integrate our boards with the rover.

## Drive
We need two main things:
1. Steering of the Wheels
2. Movement of the hub motor

For steering, lets write a class that reads from the magnetic encoder. We can start with an `Initialize`, `getAngle` and `setZero` function
```cpp
import "utility/log.hpp"

class MagneticEncoder {
 public:
  explicit constexpr MagneticEncoder() {
    LOG_INFO("You initialized me!");
    current_angle = 0;
  }
  void getAngle() const {
    // use i2c to read from the magnetic encoder later
    return current_angle;
  }
 private:
  int16_t current_angle;
};
```
We also need a class to write to the wheels. We can start with a `BrushlessMotor` class.

```cpp
#pragma once

#include <cstdint>
#include "utility/units.hpp"

class BrushlessMotor
{
 public:
  enum Direction : uint8_t
  {
    kForward  = 0,
    kBackward = 1
  };
  virtual void Initialize() const                              = 0;
  virtual void Start() const                                   = 0;
  virtual void Stop() const                                    = 0;
  virtual void SetSpeedAndDirection(units::frequency::hertz_t frequency_hz,
                                    Direction direction) const = 0;

  void SetForwardSpeed(units::frequency::hertz_t frequency_hz) const
  {
    SetSpeedAndDirection(frequency_hz, Direction::kForward);
  }

  void SetBackwardSpeed(units::frequency::hertz_t frequency_hz) const
  {
    SetSpeedAndDirection(frequency_hz, Direction::kBackward);
  }
};
```
The above snippet is an interface. Implement this in a class titled the part number.

## Arm
We need to move 3 main things:
1. Claw
2. Shoulder/wrist
3. Rotunda

Hold off on the claw code for now. Evan will check in with Colin for that.
For shoulder and wrist we are using the same motor as drive for steering. Evan will work with Nate for that.

For rotunda, let's ensure that we can write to specific angles for what we write code to.
```cpp
#pragma once
#include "L2_HAL/actuators/servo/servo.hpp"

namespace sjsu
{
class asmemxa : public Servo
{
 public:
  explicit constexpr asmemxa(const Pwm & pwm) : Servo(pwm) {}

  void Initialize(
      units::frequency::hertz_t frequency = 50_Hz) override
  {
    Servo::Initialize(frequency);
    Servo::SetPulseBounds(500us, 2500us);
    Servo::SetAngleBounds(-90_deg, 90_deg);
  }
};
}  // namespace sjsu
```
The key here is to mess with the pulse bounds so when we set an angle the servo turns to it precisely. Hook the servo up to a function generator to see the bounds.

## GPS
We need to be able to read and reset the GPS as a base functionality. Please let me know if you had figured out the UART commands.