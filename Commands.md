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

## fw - Go forward to position

```
fw <X> <Y>
```
Moves forward the robot to a specific position

The position is expressed in x, y pulses relative to the offset position (the initial position of robot).

E.g.
```
fw 0 10
```
Moves the robot to position (0, 10)

## bw - Go backward to position

```
bw <X> <Y>
```
Moves backward the robot to a specific position

The position is expressed in x, y pulses relative to the offset position (the initial position of robot).

E.g.
```
bw 0 10
```
Moves the robot to position (0, 10)

## ro - Rotate the robot

```
ro <DEG>
```
Rotate the robot to a specific direction

The direction is expressed in degree to the right side relative to the offset direction (the initial direction of robot).

E.g.
```
ro 90
```
Rotates the robot to 90 DEG.

## rs - Reset the robot

```
rs
```
Resets the robot setting the offset direction to the current robot direction

## cf - Configure

```
cf <jsonConfig>
```

Configures the robot.

See [Motor Controller](https://github.com/m-marini/wheellino/wiki/Motor-Controller), [Motor Sensor](https://github.com/m-marini/wheellino/wiki/Motor-Sensor)

`jsonConfig` has the json configuration parameters.

```json
{
  "asr": 200,
  "lambdaFactor": 10,
  "maxPulseInterval": 200,
  "delayedInterval": 10,
  "tau": 300,
  "minRotRange": 3,
  "maxRotRange": 30,
  "maxRotPps": 10,
  "maxSpeed": 60,
  "haltDistance": 20,
  "decelerateDistance": 200,
  "minHeadDir": -90,
  "maxHeadDir": 90,
  "sendInterval": 500,
  "scanInterval": 1000
}
```

- `asr` is the Anti-slip regulation parameter, it should be in range 0 ... 16383 (default 200 U/s)
- `lambdaFactor` is the EMA (exponetial moving average) for the pwm factor, it should be in range 0 ... 100 (default 10 %)
- `minRotRange` is the threshold of direction difference under wich the robot does not turn, it should be in range 0 ... 180 DEG.
- `maxRotRange` is the direction difference above which the robot turn to the maximum angular speed, it should be in range 0 ... 180 DEG.
- `maxRotPos` is the maximum motor speed during rotation, it should be in range 1 ... 20 pps.
- `maxSpeed` is the maximum motor speed during movement, it should be in range 1 ... 60 pps.
- `haltDistance` is the minimum distance from target position to stop the movement it should be in range 1 ... 1000 pulses.
- `decelerateDistance` is the distance from target position to decelerate the movement, it should be in range 1 ... 1000 pulses.
- `tau` is the decay time factor of motor sensors low pass filters, it should be in range 1 ... 10000 ms.
- `minHeadDir` is the minimum head rotation, it should be in range -90 .. 90 DEG.
- `maxHeadDir` is the minimum head rotation, it should be in range -90 .. 90 DEG.
- `send_interval` is the send status interval, it should be in range 1 ... 60000 ms.
- `scan_interval` is the scan interval, it should be in range 1 ... 60000 ms.

## qc - Query configuration

```
qc
```

The robot replies  with current configuration parameters

```json
{
  "asr": 200,
  "lambdaFactor": 10,
  "maxPulseInterval": 200,
  "delayedInterval": 10,
  "tau": 300,
  "minRotRange": 3,
  "maxRotRange": 30,
  "maxRotPps": 10,
  "maxSpeed": 60,
  "haltDistance": 20,
  "decelerateDistance": 200,
  "minHeadDir": -90,
  "maxheadDir": 90,
  "sendInterval": 500,
  "scanInterval": 1000
}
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