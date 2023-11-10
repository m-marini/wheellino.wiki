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

### Feedback, integration, ABS factors

The power control takes place with a feedback system from the measured speed.

The real power applied $P$ is composed by two factors:
- the feedback power $P_F$ 
- the theoretical power $P_T$.

To avoid too high accelerations which would make the wheels slip, power speed variation is limited (ABS) to value $\pm A_x$ using the clip function

$clip(x) = \min(\max(x, -A_x), A_x)$

The theoretical power function $f(x)$ is define as

$f(x) = P_1 + m \cdot x$

with $m$ and $P_1$ defined differently for positive and negative speeds.

Then given:

- $x(t)$ the required speed,
- $\omega(t)$ the measured speed,
- $P_{th}$ the minimum supplied power to overcome the friction ( $P_0$ if $\omega(t) > 0$, $P_1$ if $\omega(t) = 0$ )
- $\mu$ the feedback factor,
- $\alpha$ the mix factor $(0, \dots, 1)$

$P(t) = \max(\alpha \cdot P_T(t) + (1 - \alpha) \cdot P_F(t), P_{th})$

$P_T(t + \Delta t) = P_T(t) + clip \left( \frac{f(x(t)) - P_T(t)}{\Delta t} \right) \cdot \Delta t$

$P_F(t + \Delta t) = P_F(t) + clip \left( \mu \cdot [x(t) - \omega(t)] \\right) \cdot \Delta t$

### Inverse movement

The same principle applies for movement in the opposite direction bearing in mind that the parameters $P_0, P_1, \mu, m$ could be different due to the asymmetry of the robot physics.

### Implementation

The implementation takes place through numerical calculation with long integers therefore we must use some scaling factors for the $\alpha, \mu, m$ factors.

#### Theoretical Function Implementation

$f(x) = P_1 + \frac{(P_x-P_1) \cdot x}{s_m}$

where $s_m=120$ is the scaling factor equal to the maximum speed and $P_x$ expresses the theoretical power to run at maximum speed

#### Real Power Implementation

$P(t) = \max \left( \frac{\alpha \cdot P_T(t) + (s_\alpha - \alpha) \cdot P_F(t)}{s_\alpha}, P_{th} \right)$

where $s_\alpha = 100$ is the scaling factor so that $\alpha$ goes from 0 ($P_F$ only) to 100 ($P_T$ only)

#### Feedback Power Implementation

$\Delta P_F(t) = \frac{\mu \cdot \Delta \omega \Delta t}{s_\mu}$

$\mu = \frac{\Delta P_F(t) s_\mu}{\Delta \omega \Delta t}$

Il valore minimo di $\mu$ si quando si ha una variazione della potenza dell'unità minima $\Delta P_F(t)=1 u$ per la massima velocità $\Delta \omega = 120 pps$ nell'intervallo minimo di tempo $\Delta t = 100 ms$

$\mu_{min} = \frac{1}{12} \times 10^{-3} \frac{u}{pps \cdot ms} \approx 83 \times 10^{-6} \frac{u}{pps \cdot ms} \approx 83 \frac{mu}{pps \cdot s} $

ponendo $s_\mu = 10^6$ possiamo rappresentare $\mu$ come intero di $\frac{mu}{pps \cdot s}$ quindi

$\Delta P_F(t) = \frac{\mu \cdot \Delta \omega \Delta t}{10^6}$

Il valore massimo si ottiene quando si ha la massima variazione di potenza $\Delta P_F(t)=255 u$ per la minima velocità $\Delta \omega = 1 pps$ nell'intervallo minimo di tempo $\Delta t = 100 ms$

$\mu_{max} = \frac{255 \cdot 10^6}{100} = 2.55 \times 10^{6} \frac{mu}{pps \cdot s} $

Il valore empirico misurato è

$\mu_{max} \approx 20000 \frac{mu}{pps \cdot s} $


$P_F(t + \Delta t) = P_F(t) + clip \left( \mu \cdot [x(t) - \omega(t)] \\right) \cdot \frac{\Delta t}{s_\mu}$

where $s_\mu = 10000$ is the scaling factor and $\mu$ express the 10 times the power increment per each pps of speed difference per seconds

---
_Release 0.7.0_