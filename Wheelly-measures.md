The `WheellyMeasures32` sketch measures the speed of the wheels at a given engine power.
Communication with the outside takes place through the WiFi module on telnet port 22.

There are two tests:

## Power test

The test consists of an increasing ramp of motor power from zero to the set value for the first half of the test followed by a decreasing ramp in the second half.

The commands to start the test is:

```
pw <duration> <max left power> <max right power>
```

`duration` is the duration of test in ms in the range between 1 and 60000

`max left power` and `max right power` are the maximum powers applied to the left and rightmotors respectively in the range between -255 and 255.

## Friction Test

The test consists of an increasing ramp of motor power from zero until the wheel sensors activate for a thresold pulses number and than ramp down to zero

The commands to start the test is:

```
fr <stepInterval> <pulseThreshold> <left direction> <right direction>
```

`stepInterval` is the interval (ms) between each increment/decrement of power in the range 1 and 1000.

`pulseThreshold` is the number of pulses above which the test ramp down the power in the range between 1 and 1000

`left direction` and `right direction` are the direction of the left and right motors respectively in the range between -1 and 1.

## Response

In response, the robot sends the `started`, `completed` signals and the report of the wheel movement sensor measurements.

the signal report contains the sequence of start, data and end records:

```
ls <number of right sensor samples>
ld <sample index> <elapsed time> <number of pulses>
...
le
rs <number of right sensor samples>
rd <sample index> <elapsed time> <number of pulses>
...
re
```

Each data record `ld `and `rd` contains the sample index starting from 0, the time elapsed since the start of the test, the number of pulses received and the applied motor power.

E.g.
```
start 1000 255 255
started
completed
ls 3
ld 0 10 1 1
ld 1 15 1 10
ld 2 23 1 1
le
rs 4
rd 0 9 1 1
rd 1 13 1 10
rd 2 19 1 10
rd 3 25 1 1
re
```

## Interruptions

If the robot comes into contact with an obstacle the test is interrupted with the signal

```
!! Stopped for <rear>, <front> contacts
```

If the signal buffers robot comes into contact with an obstacle the test is interrupted with the signal

```
!! Stopped for <rear>, <front> contacts
```

if the signal buffers overflow the test is aborted with the signal

```
!! <Right | Left> buffer overflow
```

In case of interruption no report is sent.

## Halt Command

```
ha
```

Halts the current test.

In response, the robot sends the `stopped` signals and no report is sent.

---
_Release 0.7.0_