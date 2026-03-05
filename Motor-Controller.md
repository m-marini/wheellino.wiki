The motor controller provides voltage supply to the motor to keep the speed at desired value.

## TCS - Traction Control System

The power control takes place with a feedback system from the motion sensor pulses.

### PWM value

The real voltage applied is dynamically adapted by changing the $pwm$ (pulse width modulation) factor of output.

The $pwm$ value depends on the expected time interval $(\tau)$ between pulses from the motion sensor which in turn depends on the desired speed $(V)$.

$pwm = \frac{\mu}{\tau}$

$\tau = \frac{1000}{V}$

- $\tau$ - the expected time interval $(T)$ between pulses from the motion sensor (ms)
- $V$ -  the desired speed (pulses per second)
- $\mu$ - the traction regulation factor.

The initial value of the traction regulation factor is set at start up.

- $\mu_0 = 1400$

### ASR (Anti-slip Regulation)

To avoid too high accelerations which would make the wheels slip, the variation of absolute voltage is limited by

$\Delta |pwm| \le \frac{asr \cdot \Delta t}{ASR_s}$

- $asr$ - is the anti-slip regulation parameter that corresponds to the maximum PWM variation per unit of time.
- $ASR_s=1000$ - is the constant scaling factor that allows the use of integer arithmetic.

## TCS phases

By measuring the speed for a given voltage output we obtain the function shown in the figure.

![Speed by voltage](Speed-by-power.png)

We can see that starting from a stationary robot, by increasing the voltage, the robot moves only when the power exceeds the $V_1$ threshold and overcomes stiction up to the maximum speed $\omega_2$ corresponding to the maximum voltage $V_X$.

On the other hand, when we start from the moving robot and decrease the voltage, the robot stops when the voltage drops below the $V_0$ threshold due to the effect of dynamic friction.

So we have to distinguish two engine control situations.

### Traction start

When traction starts, an incremental $pwm$ is gradually applied (based on the ASR) until the desired PWM is reached.
If no pulses are received within the expected pulse interval $\tau$, the $pwm$ is increased until the maximum value $(255)$ is reached or a pulse is received.

### Traction continuation

Once the first movement pulse is received, the traction control system continues monitoring the pulses received.

The time interval $\Delta T_i$ between two consecutive impulses is measured.

$\Delta T_i = T_{i} - T_{i-1}$

the $\mu$ traction regulation parameter is updated with EMA (Exponential Moving Average).

$\mu_{i+1} = \frac{(100-\lambda) \cdot \mu_i + \lambda \cdot \Delta T_i \cdot pwm(i)}{100}$

- $\lambda$ - the EMA factor (0-100) 0 = no update - constant $\mu$, 100 = no average applied - only last computed value applied

Then new $pwm$ is applied

$pwm(i+1) = \frac{\mu_{i+1}}{T_i}$

If no pulse is received within the expected pulse interval $\tau$, the engine is runing at a speed lower than required.
The $\mu$ traction regulation parameter is updated with EMA (Exponential Moving Average) depending on current elapsed time from last pulse $\Delta T$
every delayed time interval $T_{delayed}$.

$\Delta T = t - T_n $

$\mu_{i+1} = \frac{(100-\lambda) \cdot \mu_i + \lambda \cdot \Delta T \cdot pwm(i)}{100}$

Then new $pwm$ is applied

$pwm(i+1) = \frac{\mu_{i+1}}{T_i}$

If no pulse is received within the idle time interval $T_{idle}$, the engine is assumed to be off and traction control resumes from start.
The idle time interval $T_{idle}$ determines also the minimum controlled speed $V_0$

$V_0 = \frac{1000}{T_{idle}}$

## Default TCS parameters

The default TCS parameters are set at startup and can be changed with comnfiguration commands (`tcsl`, `tcsr`).

- $asr$ = 200 $s^{-1}$
- $\lambda$ = 10
- $T_{idle}$ = 200ms corresponding $V_0$ = 5 pps
- $T_{delayed}$ = 10 ms

---
_Release 0.11.0_