## Halt

```
ha
```
Halts the robot

## Move the proximity sensor

```
sc <DEG>
```
Moves the proximity sensor to a specified direction
The direction is expressed in degrees to the right side of robot relative the frontal direction.

E.g.
```
sc -90
```
Moves the proximity sensor to left side
```
sc 90
```
Moves the proximity sensor to right side
```
sc 0
```
Moves the proximity to the ahead

## Move the robot

```
mv <DEG> <PPS>
```
Moves the robot to a specific direction with a specific speed

The direction is expressed in degree to the right side relative to the offset direction (the initial direction of robot).
The speed is expressed in pulse per seconds of speed sensors, limited up to the maximum of 20 pps.

A positive speed moves the robot forward in the specified direction.

A negative speed moves the robot backwards from the specified direction.

A zero speed rotates the robot in the specified direction.

E.g.
```
mv 0 10
```
Moves the robot forward to 0 DEG at 10 pps
```
mv 90 0
```
Rotates the robot to 0 DEG.
```
mv -180 -5
```
Moves the robot backward the -180 DEG direction at 5 pps

## Reset the robot

```
rs
```
Resets the robot setting the offset direction to the current robot direction

## Configuration of motor controller

```
cl <muForward> <muBackward> <ax> <p0Forward> <p1Forward> <p0Backward> <p1Backward> 
cr <muForward> <muBackward> <ax> <p0Forward> <p1Forward> <p0Backward> <p1Backward> 
```

Configures the left `cl` or right `cr` motor controller.

The values of `p0Forward`, `p1Forward` should be in range 0 ... 255
The values of `p0Backward`, `p1Backword` should be in range -255 ... 0

The values of `muForward`, `muBackward` should be in range 0 ... 16383 (default 64 = 6.4 mU/pps/s)

The value of `ax` should be in range 0 ... 16383 (default 1270 ~= 127 U/s)

See [Motor Controller](https://github.com/m-marini/wheellino/wiki/Motor-Controller)

Default:
```
cl 64 64 1270 27 73 -27 -73
cr 64 64 1270 27 73 -27 -73
```

## Configuration of motion controller

```
cc <moveRotThreshold> <minRotRange> <maxRotRange> <maxRotPps>
```
Configures the motion controller.

The value of `moveRotThreshold` should be in range 0 ... 180, it expresses the threshold of
the direction difference under which the robot moves forward.

The value of `minRotRange` should be in range 0 ... 180, it expresses the threshold of direction difference under wich the robot does not turn.

The value of `maxRotRange` should be in range 0 ... 180, it expresses the direction difference above which the robot turn to the maximum angular speed.

The value of `maxRotPos` should be in range 1 ... 20, it expresses the maximum motor speed (pps) during rotation.

Default:
```
cc 30 3 30 10
```

## Configuration of motion sensors

```
cs <time>
```
Configures the low pass filter of motion sensor

The `time` should be in 1 ... 10000 range.

It expresses the decay time factor of low pass filters (ms).

See [Motor Sensor](https://github.com/m-marini/wheellino/wiki/Motor-Sensor)

Defaults:
```
cs 300
```

## Configuration of intervals

```
ci <send_interval> <scan_interval>
```
Configures the send interval and scan interval

The `send_interval` and `scan_interval` should be in 1 ... 60000 range.

they express the send status interval  (ms) and the scan interval (ms)

Defaults:
```
ci 500 1000
```

## ~~Configuration of contact sensors~~ (no more available from 0.6.0)

```
ct <frontThreshold> <rearThreshold>
```
~~Configures the threshold of contact sensors~~

~~The `frontThreshold` and `rearThreshold` should be in 0 ... 1023 range.~~

~~They express the threshold values of the contact signals above which the ro~~bot signals the obstacle status~~

~~Defaults:~~
```
ct 160 160
```

## Clock sync

```
ck <originateTimestamp >
```

The robot replies with

```
ck <originateTimestamp > <receiveTimestamp> <transmitTimestamp>
```

The `receiveTimestamp` and `transmitTimestamp` are the local robot timestamp when command received and transmitted back.

By measuring the instant of receipt of the response `destinationTimestamp` it is possible to estimate the latency period due to the communication and therefore synchronize the clocks

```
latency = (destinationTimestamp - originateTimestamp - transmitTimestamp + receiveTimestamp + 1) / 2
```

## Version

```
vr
```

The robot replies with

```
// vr 0.6.1

```

---
_Release 0.6.1_