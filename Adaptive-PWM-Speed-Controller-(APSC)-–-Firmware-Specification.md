# Adaptive PWM Speed Controller (APSC) – Firmware Specification
**Release:** 0.11.0

---

## 1. Overview

The Adaptive PWM Speed Controller (APSC) is a closed-loop speed regulation module for DC motor control based on encoder pulse timing. The system regulates motor voltage via PWM duty cycle using feedback from measured pulse intervals.

The controller implements:

- Start-up ramp control (open-loop → closed-loop transition)
- Adaptive PWM regulation using measured period
- Anti-slip rate limiting (ASR)
- Timeout-based reset to idle state

---

## 2. Definitions

### 2.1 Signals

| Symbol | Description | Unit |
|--------|-------------|------|
| PWM | PWM duty cycle (0–255) | - |
| V | Desired speed (encoder pulses per second) | pps |
| τ | Expected pulse period | ms |
| ΔT | Measured pulse period | ms |
| μ | Represents an adaptive estimator of the system time constant scaled by applied PWM. | - |

---

## 3. Core Equations

### 3.1 Expected pulse period

\[
\tau = \frac{1000}{V}
\]

---

### 3.2 PWM computation

\[
PWM = \frac{\mu}{\Delta T}
\]

Where:

- ΔT = measured time between consecutive encoder pulses  
- μ = adaptive system gain  

---

### 3.3 Initial condition

\[
\mu_0 = 1400
\]

---

## 4. Anti-Slip Regulation (ASR)

PWM slew rate is limited to avoid excessive acceleration.

\[
|\Delta PWM| \le \frac{ASR \cdot \Delta t}{ASR_s}
\]

Where:

| Parameter | Description |
|-----------|-------------|
| ASR | maximum PWM variation rate |
| ASR_s | scaling constant (fixed = 1000) |
| Δt | control loop time step |

---

## 5. State Machine

The system operates in three states:

### 5.1 IDLE

- No valid encoder pulses detected
- PWM forced to 0
- Transition condition: first valid pulse detected

---

### 5.2 START-UP

Open-loop ramp phase.

Behavior:

- PWM is increased incrementally under ASR constraint
- If no pulse is detected:
  - continue ramp until PWM = 255
- Transition condition:
  - first valid ΔT measurement received

---

### 5.3 RUN (Closed-loop control)

Activated after first valid encoder interval is measured.

---

## 6. Control Algorithm (RUN state)

### 6.1 Measurement

On each encoder pulse:

\[
\Delta T_i = T_i - T_{i-1}
\]

---

### 6.2 Adaptive parameter update (EMA)

\[
\mu_{i+1} =
\frac{(100 - \lambda)\mu_i + \lambda (\Delta T_i \cdot PWM_i)}{100}
\]

Where:

| Parameter | Description |
|-----------|-------------|
| λ | EMA coefficient (0–100) |
| PWM_i | current PWM output |

---

### 6.3 PWM update

\[
PWM_{i+1} = \frac{\mu_{i+1}}{\Delta T_i}
\]

---

## 7. Timeout Handling

### 7.1 Pulse timeout condition

If:

\[
t - T_n > \tau
\]

then system assumes degraded speed condition.

During timeout:

- μ is continuously updated using last known PWM
- ΔT is replaced by elapsed time since last pulse

\[
\Delta T_{timeout} = t - T_n
\]

\[
\mu_{i+1} =
\frac{(100 - \lambda)\mu_i + \lambda (\Delta T_{timeout} \cdot PWM_i)}{100}
\]

\[
PWM_{i+1} = \frac{\mu_{i+1}}{\Delta T_{timeout}}
\]

---

### 7.2 Idle reset condition

If:

\[
t - T_n > T_{idle}
\]

then:

- system enters IDLE state
- μ reset to μ₀
- PWM set to 0

Below V₀ the system transitions to open-loop or idle mode due to insufficient feedback resolution.

\[
V_0 = \frac{1000}{T_{idle}}
\]

---

## 8. Default Parameters

| Parameter | Value | Unit | Description |
|-----------|-------|------|-------------|
| ASR | 200 | s⁻¹ | acceleration limit |
| ASR_s | 1000 | - | scaling factor |
| λ | 10 | % | EMA smoothing factor |
| μ₀ | 1400 | - | initial gain |
| T_idle | 200 | ms | idle timeout |
| T_delayed | 10 | ms | control update period |

---

## 9. Implementation Notes

- ΔT must be computed using hardware timer resolution  
- PWM output must be clamped to [0, 255]  
- ASR limiting must be applied after PWM computation  
- μ must be stored as fixed-point or integer scaled value (recommended for MCU)  
- Timeout logic must run in periodic timer interrupt (T_delayed)  

---

## 10. Notes on Stability

- High λ increases responsiveness but may induce oscillations  
- Low λ increases stability but reduces adaptation speed  
- ASR strongly affects transient response during start-up  

---

## 11. System Summary

The controller implements a discrete-time adaptive gain regulator:

- Gain (μ) is continuously estimated from timing feedback  
- PWM is derived from inverse period estimation  
- ASR ensures bounded acceleration  
- Idle detection resets system to safe state  