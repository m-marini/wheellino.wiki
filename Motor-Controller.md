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

~The power is increased at a speed proportional to the difference between the requested speed and the actual speed.~

The power is increased at a speed proportional to two factors:
- the difference between the requested speed and the actual speed plus (feedback)
- the change of required speed (linear dependency)

To avoid too high accelerations which would make the wheels slip, speed variation is limited to a maximum value $Ax$.

Given:
- $x(t)$ the required speed,
- $\omega(t)$ the measured speed,
- $\mu$ the feedback factor,
- $\nu$ the linear factor,
- $A_x$ the maximum power increment speed
- $P_{th}$ the minimum supplied power to overcome the friction ( $P_0$ if $\omega(t) > 0$, $P_1$ if $\omega(t) = 0$ )

We get

$~\Delta P(t) = \min(\mu \cdot (x(t) - \omega(t)), A_x) \cdot \Delta t~$

$\Delta P(t) = \min(\mu \cdot (x(t) - \omega(t)) + \nu \cdot (x(t) - x(t - \Delta t)), A_x) \cdot \Delta t$

$P(t + \Delta t) = \max(P(t) + \Delta P(t), P_{th})$


### Inverse movement

The same principle applies for movement in the opposite direction bearing in mind that the parameters $P_0, P_1, \mu$ could be different due to the asymmetry of the robot physics.

### Implementation

The implementation takes place through numerical calculation with long integers therefore we must use some scaling factor $s = 10000$.

$~\Delta P(t) = \min(\mu \cdot (x(t) - \omega(t)), A_x) \cdot \frac{\Delta t}{s}~$

$\Delta P(t) = \min(\mu \cdot (x(t) - \omega(t)) + \nu \cdot (x(t) - x(t - \Delta t)), A_x) \cdot \frac{\Delta t}{s}$

---
_Release 0.7.0_