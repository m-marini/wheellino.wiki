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
cm <lx1> <ly1> <lx2> <ly2> <rx1> <ry1> <rx2> <ry2>
```

Configures the motor power correction function.

The values of `lx1` and `rx1` should be in range -254 .. -1

The values of `ly1` and `ry1` should be in range -255 .. 0

The values of `lx2` and `rx2` should be in range 1 ... 254

The values of `ly2` and `ry2` should be in range 0 ... 255

Default:
```
cm -127 -127 127 127 -127 -127 127 127
```

## Configuration of motion controller

```
cc <powerK> <signalK> <ppsK> <moveRotThreshold> <minRotRange> <maxRotRange>
```
Configures the motion controller.

The value of `powerK` should be in range -32767 ... 32768

The value of `signalK` should be in range -32767 ... 32768

The value of `ppsK` should be in range -32767 ... 32768

The value of `moveRotThreshold` should be in range 0 ... 180

The value of `minRotRange` should be in range 0 ... 180

The value of `maxRotRange` should be in range 0 ... 180

Default:
```
cc 230 464 -464 30 3 30
```

## Configuration of motion sensors

```
cs <time>
```
Configures the low pass filter of motion sensor

The `time` should be in 1 ... 10000 range.

It expresses the decay time factor of low pass filters (ms).

Defaults:
```
cs 300
```
## Configuration of max angular velocity

```
cr <pps>
```
Configures the maximum angular velocity of robot rotation.

The `pps` should be in 0 ... 20 range.

It expresses the maximum motor speed (pps) during rotation.

Defaults:
```
cr 10
```


## Configuration of contact sensors

```
ct <frontThreshold> <rearThreshold>
```
Configures the threshold of contact sensors

The `frontThreshold` and `rearThreshold` should be in 0 ... 1023 range.

They express the threshold values of the contact signals above which the robot signals the obstacle status

Defaults:
```
ct 160 160
```

---
_Release 0.4.1_