## ChiHai Servo Turning
In [`ChiHaiServo::SetAngle`](https://github.com/SJSURoboticsTeam/ControlSystems2020/blob/afcf9f8121ae6df886879fcc2581c50e09944217/library/L3_Application/Robotics/Common/ChiHaiServo.hpp#L35), we get an angle parameter and are expected to turn the servo until we read the angle value from the magnetic encoder. It would be really cool to figure out whether to turn the servo clockwise or counter clockwise based on the angle given and the current angle the magnetic encoder reads.

> Imagine we want to go to 90 degrees and we are currently at 100. If we don't do this math, we would potentially turn ALL the way around clockwise, while the other way when we could just go 10 degrees counter clockwise.

### How to handle this
1. Get some scratch paper and draw the problem out
1. Use geometry you learned in 9th grade to do the equivalent of
1. implement your solution in the function like:
```cpp
if (/* your math here */) {
  drv_.TurnBackward();
} else {
  drv_.TurnForward();
}
```

## Drive Steering
Ask Colin or another alumni to help with this. We need to figure out:
1. Coordinating the turning of the wheels in unison
1. Slowing the speed down on the inner wheel of the turn

> Khalil said something about turning the wheels like they are on their own concentric circles? See below.

<img src="https://etc.usf.edu/clipart/42600/42654/concircles_42654_lg.gif" width="250" height="250" />

## Parse JSON
We already can extract the JSON from a server's response. The problem is trying to extract values from the JSON as if it were an object.

### How to handle this
We have a few options:
1. Try to refine [#1](https://github.com/SJSURoboticsTeam/ControlSystems2020/pull/1), but it is giving us seg faults any time we try to use it
1. Try another library ([maybe this one?](https://www.codeproject.com/Articles/1102603/Accessing-JSON-Data-with-Cplusplus))
1. Write the parser out ourselves (REALLY don't want to do this option).

## Conduct HTTP GET Requests with ESP8266
On Khalil's [`esp8266-soft-ap` branch](https://github.com/SJSURoboticsTeam/ControlSystems2020/tree/esp8266-soft-ap), he was able to read responses from a Node server. When I tried this myself it didn't work.

### How to handle this
1. Use your phone hotspot to connect the ESP8266 and your laptop to it
1. Add your hotspot info so the ESP8266 can connect [here](https://github.com/SJSURoboticsTeam/ControlSystems2020/blob/f6870f941683bdca763ee82e3aa43cfacdc4409a/demos/sjtwo/esp8266/source/main.cpp#L28)
1. Change the host [here](https://github.com/SJSURoboticsTeam/ControlSystems2020/blob/f6870f941683bdca763ee82e3aa43cfacdc4409a/demos/sjtwo/esp8266/source/main.cpp#L10) to be your laptop's IP adress
1. Change `GET /` to `GET /get_command?subsystem=drive` [here](https://github.com/SJSURoboticsTeam/ControlSystems2020/blob/f6870f941683bdca763ee82e3aa43cfacdc4409a/demos/sjtwo/esp8266/source/main.cpp#L11)
1. Run the node server on your computer and enter this in your url `localhost:9000/set_command?subsystem=drive&command=Hello`
1. Now flash [this directory](https://github.com/SJSURoboticsTeam/ControlSystems2020/blob/esp8266-soft-ap/demos/sjtwo/esp8266/) to your ESP and see if it works.

Post any questions in Slack!!!

## Write Skeleton of Control Loop for Arm
The FreeRTOS tasks for Arm can be found [here](https://github.com/SJSURoboticsTeam/ControlSystems2020/blob/robotics-time/library/L3_Application/Robotics/Arm/RTOSTasks.hpp). A skeleton involves initializing `ArmController` and calling on the various functions it has. If you want to take this on we can discuss in Slack.
