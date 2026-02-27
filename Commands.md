## ha - Halt

```
ha
```
Halts the robot

## sc - Move the proximity sensor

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

## go - Go to position

```
mv <X> <Y>
```
Moves the robot to a specific position

The position is expressed in x, y pulses relative to the offset position (the initial position of robot).

E.g.
```
go 0 10
```
Moves the robot to position (0, 10)

## mv - Move the robot

```
mv <DEG> <PPS>
```
Moves the robot to a specific direction with a specific speed

The direction is expressed in degree to the right side relative to the offset direction (the initial direction of robot).
The speed is expressed in pulse per seconds of speed sensors, limited up to the maximum of 60 pps.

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

## rs - Reset the robot

```
rs
```
Resets the robot setting the offset direction to the current robot direction

## tcsl - tcsr - Configuration of motor controller

```
tcsl <p0Forward> <p1Forward> <pxForward> <p0Backward> <p1Backward> <pxBackward> <ax> <alpha>
tcsr <p0Forward> <p1Forward> <pxForward> <p0Backward> <p1Backward> <pxBackward> <ax> <alpha>
```

Configures the left `tcsl` or right `tcsr` motor controller.

The values of `p0Forward`, `p1Forward` should be in range 0 ... 1000

The values of `pxForward` should be in range 0 ... 1000

The values of `p0Backward`, `p1Backword` should be in range -1000 ... 0

The values of `pxBackward` should be in range -1000 ... 0

The value of `ax` should be in range 0 ... 16383 (default 200 U/s)

The value of `alpha` should be in range 0 ... 100 (default 25 %)

See [Motor Controller](https://github.com/m-marini/wheellino/wiki/Motor-Controller)

Default:
```
tcsl 59 73 255 -59 -73 -255 200 25
tcsr 59 73 255 -59 -73 -255 200 25
```

## fr - fl - Configuration of motor controller feedback

```
fr <muForward> <muBackward>
fl <muForward> <muBackward>
```

Configures the left `fl` or right `fr` motor controller feedback.

The values of `muForward`, `muBackward` should be in range 0 ... 200000 (default 20000 mU/pps/s)

See [Motor Controller](https://github.com/m-marini/wheellino/wiki/Motor-Controller)

Default:
```
fl 20000 20000
fr 20000 20000
```

## cc - Configuration of motion controller

```
cc <minRotRange> <maxRotRange> <maxRotPps>
```
Configures the motion controller.

The value of `minRotRange` should be in range 0 ... 180, it expresses the threshold of direction difference under wich the robot does not turn.

The value of `maxRotRange` should be in range 0 ... 180, it expresses the direction difference above which the robot turn to the maximum angular speed.

The value of `maxRotPos` should be in range 1 ... 20, it expresses the maximum motor speed (pps) during rotation.

Default:
```
cc 3 30 10
```

## cs - Configuration of motion sensors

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

## ch - Configuration of head servo

```
ch <min_direction> <max_directon>
```
Configures the limits of head rotation

The `min_direction` and `max_direction` should be in -90 ... 90 range.

they express the minimum and maximum rotation of head (DEG)

Defaults:
```
ch -90 90
```

## ci - Configuration of intervals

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

## qc - Query configuration

```
qc
```

The robot replies  with current configuration parameters

```
// ...
```


## qs - Query status

```
qs
```

The robot replies  with current status messages

```
mt ...
px ...
ct ...
sv ...
```

## ck - Clock sync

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

## vr - Version

```
vr
```

The robot replies with

```
// vr 0.11.0

```

---
_Release 0.11.0_