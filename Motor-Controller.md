The motor controller provides voltage supply to the motor to keep the speed at desired value.

### TCS - Traction Control System

The power control takes place with a feedback system from the motion sensor pulses.

The real voltage applied is dynamically adapted by changing the $pwm$ (pulse width modulation) factor of output.

#### ASR (Anti-slip Regulation)

To avoid too high accelerations which would make the wheels slip, the variation of absolute voltage is limited by

$\Delta |pwm| \le \frac{asr \cdot \Delta t}{ASR_s}$

- $asr$ - is the anti-slip regulation parameter that corresponds to the maximum PWM variation per unit of time.
- $ASR_s=1000$ - is the constant scaling factor that allows the use of integer arithmetic.

---
_Release 0.11.0_