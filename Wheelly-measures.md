The `WheellyMeasures32` sketch measures the speed of the wheels at a given engine power.
Communication with the outside takes place through the Mqtt protocol.

## Queues

Communication with Wheelly occurs via MQTT queues.
The device identifier dependos on ESP32 mac address, in my board is `e05a1b66f89c`

### Command queues

The command queue

`cmd/wheelly/e05a1b66f89c/v0/test`

is available for starting the test. The message is:

```
<left-max-power>,<left-step-up-interval>,<left-step-up-power>,<left-step-down-interval>,<left-step-down-power>,<right-max-power>,<right-step-up-interval>,<right-step-up-power>,<right-step-down-interval>,<right-step-down-power>
```
E.g.
```
255,10,1,10,-1,-255,10,-1,10,1
```
where parameters for left and right motors are

- `<*-max-power>` is the maximum test power (-255...255)
- `<*-step-up-interval>` is the interval between step power increment (ms)
- `<*-step-up-power>` is the step power increment change (0...255)
- `<*-step-down-interval>` is the interval between step power decrement(ms)
- `<*-step-down-power>` is the step power decrement change (0...255)

The test starts with power 0 and increments the power by step up increment at step up intervals till the power reaches the maximum test power.
Then the power is decremented by step down increment at step down intervals till the power reaches the 0 values.
The test are aborted if the contacts sensor is activate.

The command queue has two associated queues: one for the response

`cmd/wheelly/e05a1b66f89c/v0/resp`

the response message are the `ok` string.

and one for errors

`cmd/wheelly/e05a1b66f89c/v0/err`

with error description string.

### Data queue

The data queue

`sens/wheelly/e05a1b66f89c/v0/test`

is available to read the test report.

The robot sends the report message at each power changes or motor sensors changes or in case of test abort.
When test is not running the report messages are sent every 500 ms.

the report message are

```
<test-time>,<test-execution>,<left-power>,<right-power>,<left-pulses>>,<right-pulses>,<front-sensor>,<rear-sensor>,<front-distance>,<rear-distance>
```

- `<test-time>` the time since the start of test (0 if test is not running)
- `<test-execution>` 1 if test is running
- `<left-power>,<right-power>` left and right power
- `<left-pulses>>,<right-pulses>` left and right pulses since the start of test
- `<front-sensor>,<rear-sensor>` 0 if contact sensors are active
- `<front-distance>,<rear-distance>` the lidar front and rear measured distance (mm)

---
_Release 0.10.0_