The speed sensor consists of an infrared sensor which generates a state inversion (0-1) every 40th wheel turn.

By measuring the time between transitions, the rotation speed of the wheels can be estimated.

$\omega(t) = \frac{\Delta p}{\Delta t} $

where $\Delta p$ is the number of transitions in the $\Delta t$ time interval.

We can obtain the average speed value by applying an integrator over time.

$\omega(t + \Delta t)  = [\frac{\Delta p}{\Delta t} - \omega(t) ] \frac{\Delta t}{\tau} + \omega(t)$

for $\Delta t < \tau$



$\omega(t + \Delta t)  = [\frac{\Delta p}{\Delta t} - \omega(t) ] \frac{\Delta t}{\tau} + \omega(t)$
