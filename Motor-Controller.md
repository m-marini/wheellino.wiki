The motor controller provides power supply to the motor to keep the speed at desired value.

By measuring the speed for a given power output we obtain the function shown in the figure.

![Speed y power](Speed-by-power.png)

We can see that starting from a stationary robot, by increasing the power, the robot moves only when the power exceeds the $P_1$ threshold and overcomes stiction up to the maximum speed $\omega_2$ corresponding to the maximum power $P_2$.

On the other hand, when we start from the moving robot and decrease the power, the robot stops when the power drops below the $P_0$ threshold due to the effect of dynamic friction.

So we have to distinguish two engine control situations.

### Stationary robot

When the robot is stopped, the power to be delivered must overcome the stiction, therefore it must be greater than $P_1$.

### Moving robot

When the robot is moving, the power to be delivered must overcome the dinamic friction, therefore it must be greater than $P_0$..

### TCS - Traction Control System

The power control takes place with a feedback system from the measured speed.

The real power applied $P$ is composed by two factors:

- the feedback power $P_F$ 
- the theoretical power $P_T$.

#### ASR (Anti-slip Regulation)

To avoid too high accelerations which would make the wheels slip, power speed variation is limited to value $\pm A$ using the $asr$ function that return the power changes given the computed power variation and the time interval

$asr(x, \Delta t) = \min(\max(x, -A \cdot \Delta t), A \cdot \Delta t)$

#### Theoretical Power Function

The theoretical power function $f(x)$ is define as

$f(x) = P_{th} + m \cdot x$

with $P_{th}$ the minimum supplied power to overcome the friction ( $P_0$ if $\omega(t) > 0$, $P_1$ if $\omega(t) = 0$ )

Both $m$ and $P_{th}$ are defined differently for positive and negative speeds.

#### Real power function

Given:

- $x(t)$ the required speed,
- $\omega(t)$ the measured speed,
- $P(t)$ the power applied
- $\mu$ the feedback factor,
- $\alpha$ the theoretical power factor $(0, \dots, 1)$

we can compute the real power applied to the motor for positive speed:

$\Delta P(t) = asr \left( \mu \cdot [x(t) - \omega(t)] \cdot \Delta t + \alpha \cdot [f(x) - P(t)] \cdot \Delta t, A \Delta t \right)$

$P(t + \Delta t) = \max(P(t) + \Delta P(t), P_{th})$

### Inverse movement

The same principle applies for movement in the opposite direction bearing in mind that the parameters $P_0, P_1, \mu, m$ could be different due to the asymmetry of the robot physics.

### Implementation

The implementation takes place through numerical calculation with long integers therefore we must use some scaling factors for the $\alpha, \mu, m$ factors.

#### Theoretical Function Implementation

The implementation of the theoretical power function is modified to achieve easier parameterization

$f(x) = P_1 + \frac{(P_x-P_1) \cdot x}{s_m}$

where $s_m=120$ is the scaling factor equal to the maximum speed and $P_x$ expresses the theoretical power to run at maximum speed

#### ASR Function Implementation

$asr(x, \Delta t) = \min(\max(x, -P_x(\Delta t), P_x(\Delta t)) $

$P_x(\Delta t) = \frac{A \cdot \Delta t}{s_a}$

$A = \frac{P_x \cdot s_a}{\Delta t}$

The minimum value of $A$ is when $P_x = 1 u$ in the minimum  time interval $\Delta t = 100 ms$

$A_{min} = \frac{1}{100} = 10 \times 10^{-3} \frac{u}{ms} = 10 \frac{u}{s}$

Setting $s_a=1000$ we can represent $A$ as integers of units per second.

The maximum value is when $P_x = 255 u$ in the minimum time interval $\Delta t = 100 ms$

$A_{max} = \frac{255}{100} = 2.55 \frac{u}{ms} = 2550 \frac{u}{s}$

The empirical value measured is

$A_{emp} \approx 160 \frac{u}{s}$

#### Feedback Power Implementation

$\Delta \omega(t) = x(t) - \omega(t)$

$\Delta P_F(t) = \frac{\mu \cdot \Delta \omega(t) \cdot \Delta t}{s_\mu}$

$\mu = \frac{\Delta P_F(t) \cdot s_\mu}{\Delta \omega(t) \cdot \Delta t}$

The minimum value of $\mu$ is when there is a change in the power of the minimum unit $\Delta P_F(t)=1 u$ for the maximum speed $\Delta \omega(t) = 120 pps$ in the minimum time interval $\Delta t = 100 ms$

$\mu_{min} = \frac{1}{12} \times 10^{-3} \frac{u}{pps \cdot ms} \approx 83 \times 10^{-6} \frac{u}{pps \cdot ms} \approx 83 \frac{mu}{pps \cdot s} $

Setting $s_\mu = 10^6$ we can represent $\mu$ as integer of milliunit per pps per second therefore

$\Delta P_F(t) = \frac{\mu \cdot \Delta \omega \Delta t}{10^6}$

The maximum value is obtained when there is the maximum power variation $\Delta P_F(t)=255 u$ for the minimum speed $\Delta \omega(t) = 1 pps$ in the minimum time interval $\Delta t = 100 ms $

$\mu_{max} = \frac{255 \cdot 10^6}{100} = 2.55 \times 10^{6} \frac{mu}{pps \cdot s} $

The empirical value measured is

$\mu_{emp} \approx 20 \times 10^3 \frac{mu}{pps \cdot s} $


#### Theoretical Power Implementation

$\Delta P_T(t) = \frac{\alpha \cdot [f(x(t)) - P(t)]}{s_\alpha}$

where $s_\alpha = 100$ is the scaling factor so that $\alpha$ goes from 0 (no $P_T$ component) to 100 (full $P_T$ component)


#### Real power implementation

Finnally

$\Delta P(t) = asr(\Delta P_T(t) + \Delta P_F(t), \Delta t)$

$P(t) = \max \left( P(t) + \Delta P(t)), P_{th} \right)$

---
_Release 0.7.0_