# Wheelly Robot Commands

**Release: 0.12.0**

## ha - Halt
* **Syntax:** `ha`
* **Description:** Instantly halts the robot and isolates motor power.
* **Example:**
  ```
  ha
  ```

---

## ht - Head tracking
* **Syntax:** `ht <d>,<x>,<y>`
* **Description:** Dynamically steers the sensor head towards the target coordinates.
* **Parameters:**
  * `d` (direction): `0` = Front tracking mode (locks ahead), `1` = Rear tracking mode (optimises for reverse).
  * `x` (targetX): Absolute X coordinate of the target (in encoder pulses - Integer).
  * `y` (targetY): Absolute Y coordinate of the target (in encoder pulses - Integer).
* **Protection:** If the robot is within the `antiGimbalRadius` from the target, head rotation freezes instantly to prevent violent servo oscillations.
* **Example** (Enabling front tracking mode for target coordinates 12, -8):
  ```
  ht 0,12,-8
  ```

---

## sc - Move proximity sensor
* **Syntax:** `sc <DEG>`
* **Description:** Moves the sensor head to a fixed specified angle.
* **Parameters:**
  * `DEG`: Angle in degrees relative to the frontal direction (from -90 to 90).
* **Examples:**
  ```
  sc -90
  sc 90
  sc 0
  ```

---

## mv - Move to target
* **Syntax:** `mv <d>,<x>,<y>`
* **Description:** Moves the robot towards the target coordinates along a calculated curved trajectory.
* **Parameters:**
  * `d` (direction): `0` = Forward travel, `1` = Backward travel.
  * `x` (targetX): Absolute X coordinate of the movement target (in encoder pulses - Float).
  * `y` (targetY): Absolute Y coordinate of the movement target (in encoder pulses - Float).
* **Example** (Moving forward to target coordinates 45.2, 110.8):
  ```
  mv 0,45.2,110.8
  ```

---

## ro - Rotate robot
* **Syntax:** `ro <DEG>`
* **Description:** Rotates the robot chassis to a specific absolute direction.
* **Parameters:**
  * `DEG`: Direction in degrees relative to the initial orientation (from 0 to 359).
* **Example** (Rotates the robot 180 degrees to face the opposite direction):
  ```
  ro 180
  ```

---

## rs - Reset robot
* **Syntax:** `rs`
* **Description:** Resets the coordinate system, setting the current robot orientation as the initial direction (zero offset).
* **Example:**
  ```
  rs
  ```

---

## cf - Configure
* **Syntax:** `cf <jsonConfig>`
* **Description:** Configures functional parameters at runtime via a JSON object.
* **Main JSON Parameters:**
  * `asr`: Anti-slip regulation parameter (0 ... 16383, default 200 U/s).
  * `lambdaFactor`: EMA (exponential moving average) for the PWM factor (0 ... 100, default 10%).
  * `maxPulseInterval` / `delayedInterval`: Pulse interval thresholds (1 ... 1000 ms).
  * `tau`: Decay time factor for motor sensor low-pass filters (1 ... 10000 ms).
  * `minRotRange` / `maxRotRange`: Rotation tolerance thresholds (0 ... 180 DEG).
  * `maxRotPps` / `maxSpeed`: Maximum motor speeds during rotation and travel (pps).
  * `haltDistance` / `decelerateDistance`: Stopping and deceleration distances (pulses).
  * `minHeadDir` / `maxHeadDir`: Safety rotation limits for the head (-90 ... 90 DEG).
  * `antiGimbalRadius`: Deadband threshold to freeze head rotation near the target (1 ... 1000 pulses, default 20).
  * `sendInterval` / `scanInterval`: Telemetry transmission and scanning intervals (ms).
* **Example:**
  ```
  cf {"asr":200,"lambdaFactor":10,"maxPulseInterval":200,"delayedInterval":10,"tau":300,"minRotRange":3,"maxRotRange":30,"maxRotPps":10,"maxSpeed":60,"haltDistance":20,"decelerateDistance":200,"minHeadDir":-90,"maxHeadDir":90,"antiGimbalRadius":20,"sendInterval":500,"scanInterval":1000}
  ```

---

## qc - Query configuration
* **Syntax:** `qc`
* **Description:** Requests the active configuration parameters.
* **Example Command:**
  ```
  qc
  ```
* **Example Response from Robot:**
  ```
  {"asr":200,"lambdaFactor":10,"maxPulseInterval":200,"delayedInterval":10,"tau":300,"minRotRange":3,"maxRotRange":30,"maxRotPps":10,"maxSpeed":60,"haltDistance":20,"decelerateDistance":200,"minHeadDir":-90,"maxHeadDir":90,"antiGimbalRadius":20,"sendInterval":500,"scanInterval":1000}
  ```

---

## qs - Query status
* **Syntax:** `qs`
* **Description:** Requests live telemetry data from the sensors.
* **Example Command:**
  ```
  qs
  ```
* **Example Response from Robot:**
  ```
  mt 120,120,12,14
  px 45,120
  ct 0,0,1,0,0,0
  sv 0,12,45
  ```

---

## ck - Clock sync
* **Syntax:** `ck <originateTimestamp>`
* **Description:** Synchronises clocks between the host server and the robot controller.
* **Host Latency Calculation:** `latency = (destinationTimestamp - originateTimestamp - transmitTimestamp + receiveTimestamp + 1) / 2`
* **Example Command** (Host sends its current timestamp):
  ```
  ck 1718234500
  ```
* **Example Response from Robot:**
  ```
  ck 1718234500,1718234502,1718234503
  ```

---

## vr - Version
* **Syntax:** `vr`
* **Description:** Requests the active firmware version.
* **Example Command:**
  ```
  vr
  ```
* **Example Response from Robot:**
  ```
  vr 0.12.0
  ```
