The motor controller provides power supply to the motor to keep the speed at desired value.

Assuming that at instant $t$, $P(t)$ is the power supplied,
$x(t)$ the requested speed,
$\omega(t)$ the measured speed.

The supplyer power at next instant $P(t+\Delta t)$ is

$P(t+\Delta t) = K_p P(t) + K_s x(t)- K_\omega \omega(t)]$

- $K_p$ is the power feedback factor
- $K_s$ is the signal feedback factor 
- $K_\omega$ is the speed feedback factor

The $K_s$ and $K_\omega$ should be the ratio between max power and max speed:

$-K_\omega = K_\omega \approx \frac{P_{max}}{\omega_{max}}$.

The $K_p$ adds the integration function of the power over the time and should be less or equal 1.
---
_Revision 0.3.1_