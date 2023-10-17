The `WheellyMeasures32` sketch measures the speed of the wheels at a given engine power.
Communication with the outside takes place through the WiFi module on telnet port 22.

The commands to manage the tests are:

## Start Command

```
start <duration> <left power> <right power>
```

`duration` is the duration of test in ms in the range between 1 and 60000

`left power` and `right power` are the powers applied to the right and left motors respectively in the range between -255 and 255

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

Each data record `ld `and `rd` contains the sample index starting from 0, the time elapsed since the start of the test and the number of pulses received

E.g.
```
start 1000 255 255
started
completed
ls 3
ld 0 10 1
ld 1 15 1
ld 2 23 1
le
rs 4
rd 0 9 1
rd 1 13 1 
rd 2 19 1
rd 3 25 1
re
```

### Interruptions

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

## Stop Command

```
stop
```

Stops the current test.

In response, the robot sends the `stopped` signals and no report is sent.

---
_Release 0.6.1_