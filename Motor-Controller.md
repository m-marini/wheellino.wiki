The motor controller provides power supply to the motor to keep the speed at desired value.

Assuming that at instant $t$, $P(t)$ is the power supplied,
$x(t)$ the requested speed,
$\omega(t)$ the measured speed.

The supply power at next instant $P(t+\Delta t)$ is

$P(t+\Delta t) = K_p \cdot P(t) + K_s \cdot x(t) + K_\omega \cdot \omega(t)$

- $K_p$ is the power feedback factor
- $K_s$ is the signal feedback factor 
- $K_\omega$ is the speed feedback factor

The $K_s$ and $K_\omega$ should be the ratio between max power and max speed:

$-K_\omega = K_\omega \approx \frac{P_{max}}{\omega_{max}}$

The $K_p$ adds the integration factor of the power over the time and should be in 0 ... 1 range.
Zero means no integration, one keeps the full trace of supply power.

---
_Revision 0.3.1_