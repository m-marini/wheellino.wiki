The motor controller provides voltage supply to the motor to keep the speed at desired value.


By measuring the speed for a given voltage output we obtain the function shown in the figure.

![Speed by voltage](Speed-by-power.png)

We can see that starting from a stationary robot, by increasing the voltage, the robot moves only when the power exceeds the $V_1$ threshold and overcomes stiction up to the maximum speed $\omega_2$ corresponding to the maximum voltage $V_X$.

On the other hand, when we start from the moving robot and decrease the voltage, the robot stops when the voltage drops below the $V_0$ threshold due to the effect of dynamic friction.

So we have to distinguish two engine control situations.

### Stationary robot

When the robot is stopped, the voltage to be delivered must overcome the stiction, therefore it must be greater than $V_1$.

### Moving robot

When the robot is moving, the voltage to be delivered must overcome the dinamic friction, therefore it must be greater than $V_0$.

### TCS - Traction Control System

The power control takes place with a feedback system from the measured speed.

The real voltage applied $V$ is composed by two factors:

- the feedback voltage $f(x(t), \omega(t)$ 
- the theoretical voltage $v(x(t))$.

#### ASR (Anti-slip Regulation)

To avoid too high accelerations which would make the wheels slip, voltage speed variation is limited to value $\pm A$ using the $asr$ function that return the voltage changes given the computed voltage variation and the time interval

$asr(v, \Delta t) = \min(\max(v, -A \cdot \Delta t), A \cdot \Delta t)$

#### Theoretical Voltage Function

The theoretical voltage function $v(x)$ is define as

$v(x) = m \cdot x$

$m$ is defined differently for positive and negative speeds (forward and backward movement) due to different robot physical.

#### Real power function

Given:

- $x(t)$ the required speed,
- $\omega(t)$ the measured speed,
- $V(t)$ the voltage applied
- $\mu$ the feedback factor,
- $\alpha$ the merge factor $0 \le \alpha \le 1$ (0 = theoretical only, 1 = feedback only),

we can compute the real voltage applied to the motor:

$f(x, \omega) = \mu \cdot [x - \omega]$

$V'(t + \Delta t) = (1 - \alpha) \cdot v(x(t)) + \alpha \cdot [f(x(t), \omega(t)) \cdot \Delta t + V'(t)] $

the voltage differential is 

$\Delta V'(t) = V'(t + \Delta t) - V(t) = (1 - \alpha) \cdot( v(x(t)) - V'(t)) + \alpha \cdot f(x(t), \omega(t)) \cdot \Delta t$

the ASR limited voltage differential is 

$\Delta V_{asr}(t) = asr(\Delta V', \Delta t)$

then the output voltage should not be less then threshold voltage so for forward movement

$V(t + \Delta t) = \max(V(t) + \Delta V_{asr}(t), V_0) $

and for backward movement

$V(t + \Delta t) = \min(V(t) + \Delta V_{asr}(t), V_0) $

### Implementation

The implementation takes place through numerical calculation with long integers therefore we must use some scaling factors for the $A, \mu, m$ factors.

#### Theoretical Function Implementation

The implementation of the theoretical power function is modified to achieve easier parameterization

$v(x) = \frac{(V_x) \cdot x}{s_m}$

where $s_m=120$ is the scaling factor equal to the reference speed and $V_x$ expresses the theoretical voltage to run at reference speed

There are different $V_x$ parameters for the difference motor motions:

- `LIFX` Left motor moving forward from stationary speed
- `LDFX `Left motor moving forward from moving speed
- `LIBX `Left motor moving backward from stationary speed
- `LDBX` Left motor moving backward from moving speed
- `RIFX` Right motor moving forward from stationary speed
- `RDFX` Right motor moving forward from moving speed
- `RIBX` Right motor moving backward from stationary speed
- `RDBX` Right motor moving backward from moving speed

#### Feedback Voltage Implementation

$f(x, \omega) = \frac{\mu [x - \omega]}{s_\mu}$

conversely

$\mu = \frac{f(x, \omega) \cdot s_\mu}{x - \omega}$

The minimum value of $\mu$ is when there is a change in the voltage of the minimum unit $f(x, \omega)=1 u$ for the maximum differential speed $\Delta \omega(t) = 120 pps$ in the minimum time interval $\Delta t = 100 ms$

$\mu_{min} = \frac{1}{120} \times 10^{-3} \frac{u}{pps \cdot ms} \approx 83 \times 10^{-6} \frac{u}{pps \cdot ms} \approx 83 \frac{mu}{pps \cdot s} $

Setting $s_\mu = 10^6$ we can represent $\mu$ as integer of milliunit per pps per second therefore

$f(x, \omega) = \frac{\mu \cdot [x - \omega] \Delta t}{10^6}$

The maximum value is obtained when there is the maximum voltage variation $\f(x, \omega)=2500 u$ for the minimum speed $\Delta \omega(t) = 1 pps$ in the minimum time interval $\Delta t = 100 ms $

$\mu_{max} = \frac{2500 \cdot 10^6}{100} = 25 \times 10^{6} \frac{mu}{pps \cdot s} $

#### Differential voltage

The differential voltage is

$\Delta V'(t) = \frac{(100 - \alpha) [v(x(t)) - V'(t)] + \alpha \cdot f(x(t), \omega(t)) \cdot \Delta t}{100} $

where $0 \le \alpha \le 100$ is the merge factor.

#### ASR Function Implementation

$asr(x, \Delta t) = \min(\max(x, -\Delta V_x), \Delta V_x) $

$\Delta V_x = \frac{A}{s_a} \cdot \Delta t$

$A = \frac{\Delta V_x \cdot s_a}{\Delta t}$

The minimum value of $A$ is when $\Delta V_x = 1 u$ in the minimum time interval $\Delta t = 100 ms$

$A_{min} = \frac{1}{100} = 10 \times 10^{-3} \frac{u}{ms} = 10 \frac{u}{s}$

Setting $s_a=1000$ we can represent $A$ as integers of units per second.

The maximum value is when $\Delta V_x = 255 u$ in the minimum time interval $\Delta t = 100 ms$

$A_{max} = \frac{255}{100} = 2.55 \frac{u}{ms} = 2550 \frac{u}{s}$

The asr differential voltage is

$\Delta V_{asr} = asr(\Delta V'(t), \Delta t) $

#### Real voltage implementation

Finally for forward movement

$V(t + \Delta t) = \max(V(t) + \Delta V_{asr}(t), V_0) $

and for backward movement

$V(t + \Delta t) = \min(V(t) + \Delta V_{asr}(t), V_0) $

There are different $V_0$ parameters for the difference motor motions:

- `LIF0` Left motor moving forward from stationary speed
- `LDF0 `Left motor moving forward from moving speed
- `LIB0 `Left motor moving backward from stationary speed
- `LDB0` Left motor moving backward from moving speed
- `RIF0` Right motor moving forward from stationary speed
- `RDF0` Right motor moving forward from moving speed
- `RIB0` Right motor moving backward from stationary speed
- `RDB0` Right motor moving backward from moving speed

#### PWM factor

The real voltage applied depend by the motor battery voltage and the PWM factor (Pulse Width Modulation).

Let $V_s$ be the motor battery voltage sampled by sensor and $p = 0 \dots 255$ the PWM factor.

Then

$V(t) = V_s(t) \cdot \frac{p(t)}{255}$

and

$p(t) = 255 \cdot \frac{V(t)}{V_s(t)} $



---
_Release 0.10.0_