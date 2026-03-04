The motor controller provides voltage supply to the motor to keep the speed at desired value.

### TCS - Traction Control System

The power control takes place with a feedback system from the motion sensor pulses.

#### PWM value

The real voltage applied is dynamically adapted by changing the $pwm$ (pulse width modulation) factor of output.

The $pwm$ value depends on the expected time interval $(T)$ between pulses from the motion sensor which in turn depends on the desired speed $(V)$.

$pwm = \frac{\alpha}{T}$

$T= \frac{1000}{V}$

- $T$ - the expected time interval $(T)$ between pulses from the motion sensor (ms)
- $V$ -  the desired speed (pulses per second)
- $\alpha$ - the traction regulation factor.


#### ASR (Anti-slip Regulation)

To avoid too high accelerations which would make the wheels slip, the variation of absolute voltage is limited by

$\Delta |pwm| \le \frac{asr \cdot \Delta t}{ASR_s}$

- $asr$ - is the anti-slip regulation parameter that corresponds to the maximum PWM variation per unit of time.
- $ASR_s=1000$ - is the constant scaling factor that allows the use of integer arithmetic.

#### Traction start

When traction starts, an incremental $pwm$ is gradually applied (based on the ASR) until the desired PWM is reached.
If no pulses are received within the expected pulse interval $T$, the $pwm$ is increased until the maximum value $(255)$ is reached or a pulse is received.

---
_Release 0.11.0_