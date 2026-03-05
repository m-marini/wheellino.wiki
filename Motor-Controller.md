The motor controller provides voltage supply to the motor to keep the speed at desired value.

### TCS - Traction Control System

The power control takes place with a feedback system from the motion sensor pulses.

#### PWM value

The real voltage applied is dynamically adapted by changing the $pwm$ (pulse width modulation) factor of output.

The $pwm$ value depends on the expected time interval $(T)$ between pulses from the motion sensor which in turn depends on the desired speed $(V)$.

$pwm = \frac{\mu}{T}$

$T= \frac{1000}{V}$

- $T$ - the expected time interval $(T)$ between pulses from the motion sensor (ms)
- $V$ -  the desired speed (pulses per second)
- $\mu$ - the traction regulation factor.


#### ASR (Anti-slip Regulation)

To avoid too high accelerations which would make the wheels slip, the variation of absolute voltage is limited by

$\Delta |pwm| \le \frac{asr \cdot \Delta t}{ASR_s}$

- $asr$ - is the anti-slip regulation parameter that corresponds to the maximum PWM variation per unit of time.
- $ASR_s=1000$ - is the constant scaling factor that allows the use of integer arithmetic.

#### Traction start

When traction starts, an incremental $pwm$ is gradually applied (based on the ASR) until the desired PWM is reached.
If no pulses are received within the expected pulse interval $T$, the $pwm$ is increased until the maximum value $(255)$ is reached or a pulse is received.

### Traction continuation

Once the first movement pulse is received, the traction control system continues monitoring the pulses received.

The time interval $\Delta T_i$ between two consecutive impulses is measured.

$\Delta T_i = T_{i} - T_{i-1}$

the $\mu$ traction regulation parameter is updated with EMA (Exponential Moving Average).

$\mu_{i+1} = (100-\lambda) \cdot \mu_i + \lambda \cdot \Delta T_i \cdot pwm(i)$

- $\lambda$ - the EMA factor (0-100) 0 = no update - constant $\mu$, 100 = no average applied - only last computed value applied

Then new $pwm$ is applied

$pwm(i+1) = \frac{\mu_{i+1}}{T_i}$



---
_Release 0.11.0_