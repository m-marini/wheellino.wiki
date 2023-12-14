## Motion

```
mv <ts> <x> <y> <dir> <lpps> <rpps> <imuError> <halt> <requestedDir> <requestedSpeed> <targetLPps> <targetRPps> <leftPower> <rightPower> 
```

The motion signal is sent every configured interval or query status request

|             Signal |   Unit |        Range | Description |
|-------------------:|-------:|-------------:|-------------|
|                 ts |     ms |          >=0 | the message local timestamp |
|                  x | pulses |              | the x robot position $(x > 0 \implies right, x < 0 \implies left)$ |
|                  y | pulses |              | the y robot position $(y > 0 \implies front, y < 0 \implies rear)$ |
|                dir |    DEG | -180 ... 179 | the robot direction $(0 \implies front, 90 \implies right, -90 \implies left, -180 \implies rear)$ |
|               lpps |    pps | -120 ... 120 | the left motor speed |
|               rpps |    pps | -120 ... 120 | the right motor speed |
|               halt |      U |         0, 1 | the halt status (0 moving, 1 halt) |
|       requestedDir |    DEG | -180 ... 179 | the requested command robot direction |
|     requestedSpeed |    pps |   -40 ... 40 | the requested command robot speed |
|         targetLPps |    pps |   -40 ... 40 | the target left motor speed |
|         targetRPps |    pps |   -40 ... 40 | the target right motor speed |
|          leftPower |      U | -255 ... 255 | the left motor power |
|         rightPower |      U | -255 ... 255 | the right motor power |

## Proxy status

```
px <ts> <sensorDir> <echoTime> <x> <y> <dir>
```

The status of robot is sent every proxy sensor signal available (about 50 ms).

|             Signal |   Unit |        Range | Description |
|-------------------:|-------:|-------------:|-------------|
|                 ts |     ms |          >=0 | the echo local timestamp |
|          sensorDir |    DEG |   -90 ... 90 | the proxy sensor direction |
|           echoTime |     us |  0 ... 50000 | the proxy sensor echo time |
|                  x | pulses |              | the x robot position at echo ping $(x > 0 \implies right, x < 0 \implies left)$ |
|                  y | pulses |              | the y robot position at echo ping $(y > 0 \implies front, y < 0 \implies rear)$ |
|                dir |    DEG | -180 ... 179 | the robot direction at echo ping $(0 \implies front, 90 \implies right, -90 \implies left, -180 \implies rear)$ |

## Robot status

```
st <ts> <x> <y> <dir> <sensorDir> <echoTime> <lpps> <rpps> <frontSignals> <rearSignals> <powerSupplySignal> <canMoveForwad> <canMoveBackward> <halt> <reqestedDir> <reqestedSpeed> <requestedSensorDir>
```

The status of robot is sent every proxy sensor signal available (about 50 ms).

|             Signal |   Unit |        Range | Description |
|-------------------:|-------:|-------------:|-------------|
|                 ts |     ms |          >=0 | the message local timestamp |
|                  x | pulses |              | the x robot position $(x > 0 \implies right, x < 0 \implies left)$ |
|                  y | pulses |              | the y robot position $(y > 0 \implies front, y < 0 \implies rear)$ |
|                dir |    DEG | -180 ... 179 | the robot direction $(0 \implies front, 90 \implies right, -90 \implies left, -180 \implies rear)$ |
|          sensorDir |    DEG |   -90 ... 90 | the proxy sensor direction |
|           echoTime |     us |  0 ... 50000 | the proxy sensor echo time |
|               lpps |    pps | -120 ... 120 | the left motor speed |
|               rpps |    pps | -120 ... 120 | the right motor speed |
|       frontSignals |      U |   0 ... 1023 | the front contact signals () |
|        rearSignals |      U |   0 ... 1023 | the rear contat signals |
|  powerSupplySignal |      U |   0 ... 1023 | the power supply signal |
|      canMoveForwad |      U |         0, 1 | the forward move enable flag (0 cannot move / 1 can move) |
|    canMoveBackward |      U |         0, 1 | the backward move enable flag (0 cannot move / 1 can move) |
|               halt |      U |         0, 1 | the halt status (0 moving, 1 halt) |
|       requestedDir |    DEG | -180 ... 179 | the requested command robot direction |
|     requestedSpeed |    pps |   -20 ... 20 | the requested command robot speed |
| requestedSensorDir |    DEG |   -90 ... 90 | the requested command proxy sensor direction |

## Statistics

```
cs <ts> <tps>
```
The transition statistics is sent about every 10 seconds and contain the transitions per second performance.

| Signal |   Unit | Range | Description |
|-------:|-------:|------:|-------------|
|     ts |     ms |   >=0 | the message local timestamp |
|    tps |    tps |   >=0 | the transitions per second |

## Error messages

```
!! <text>
```
The signal is sent when an error occours in the robot.

The text contains the description of error

---
_Release 0.8.0_