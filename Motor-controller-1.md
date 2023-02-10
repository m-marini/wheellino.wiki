The motor controller provides power supply to the motor to keep the speed at desired value.

We have to distinguish two engine control situations.

### Stationary robot

When the robot is stopped, the power to be delivered must overcome the stiction, therefore it must be greater than $P_1$.

So assuming that at instant $t$, $P(t)$ is the power supplied, $x(t)$ the requested speed,

$P(t) = x(t) \cdot \mu_S + P_1$

Where

$\mu_s = \frac{P_2 - P_1}{x_2}$

Introducing the feedback and integration control factors we get

$P(t+\Delta t) = \max(\nu_S \cdot P(t) + (1 - \nu_S) \cdot P_1 + \mu_S \cdot x(t) - h_D \cdot \omega(t), P_1)$

$P(t+\Delta t) = \max(\nu_S \cdot (P(t) - P_1) + P_1 + \mu_S \cdot x(t) - h_D \cdot \omega(t), P_1)$

Where $\omega(t)$ is the measured speed.

The $\nu_S$ is the integration factor in 0 ... 1 range, 0 applies no integration and 1 applies full integration.

The $h_S$ is the feedback factor and should be equals to $\mu_s$, 0 results as no feedback.

### Moving robot

When the robot is moving, the power to be delivered must overcome the dinamic friction.

So as previous case we get

$P(t+\Delta t) = \max(\nu_D \cdot (P(t) - P_0) + P_0 + \mu_D \cdot x(t) - h_D \cdot \omega(t), P_0)$

Where

$\mu_D = \frac{P_2 - P_0}{x_2}$

---
_Revision 0.5.0_