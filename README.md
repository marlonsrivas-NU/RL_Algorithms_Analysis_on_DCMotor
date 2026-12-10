# Q-Learning vs. SARSA for Adaptive DC Motor Control

## Overview

This project investigates the use of **tabular reinforcement learning (RL)** to adapt the proportional (\(K_p\)) and derivative (\(K_d\)) gains of a simulated DC motor controller.

Two reinforcement learning algorithms, **Q-learning** and **SARSA**, are compared to determine whether learned gain-selection policies can maintain accurate position tracking under varying operating conditions.

Instead of directly controlling the motor voltage, the RL agents select controller gains based on the motor's current state. A conventional PD controller then calculates the voltage applied to the motor.

The project was developed as part of the *Reinforcement Learning and Sequential Decision Making* course at Northeastern University.

## Objectives

- Implement a mathematical model of a geared DC motor using mechanical and electrical dynamics.
- Train Q-learning and SARSA agents to select controller gains.
- Compare two reward functions based on tracking error and tracking progress.
- Investigate fixed-\(K_p\) and fully adaptive PD control configurations.
- Evaluate the learned controllers against conventional fixed-gain P and PD controllers.
- Examine performance under changing position references, load torques, inertia, and friction.

## DC Motor Simulation

The simulation is based on a Pololu 172:1 geared DC motor.

The motor is represented by the state vector:

\[
x = [\theta,\ \omega,\ I]^T
\]

where:

- \(\theta\): Angular position (rad)
- \(\omega\): Angular velocity (rad/s)
- \(I\): Armature current (A)

The motor dynamics include electrical resistance and inductance, back-EMF, rotational inertia, viscous friction, gear ratio, and external load torque.

The motor is simulated with a **1 ms integration step**, while the RL agents select gains every **100 ms**.

The commanded motor voltage is limited to ±6 V.

## Reinforcement Learning Implementation

### Algorithms

**Q-learning:** An off-policy temporal-difference algorithm that updates action values using the maximum estimated value of the next state.

**SARSA:** An on-policy temporal-difference algorithm that updates action values using the next action selected by its behavior policy.

Both algorithms use tabular Q-value representations with discretized observations and an epsilon-greedy action-selection strategy during training.

### State and Action Spaces

**Proportional gain selection**

The \(K_p\) agent observes:

- Position error
- Angular velocity
- Angular acceleration

The state space contains 75 discrete states and 8 possible proportional-gain actions, producing a Q-table with 600 state-action entries.

**Derivative gain selection**

The \(K_d\) agent observes the same motor variables along with the previously selected derivative gain.

Its state space contains 825 discrete states and 11 possible derivative-gain actions, producing a Q-table with 9,075 entries.

### Reward Functions

Two reward functions were investigated:

1. **Negative Mean Squared Error:** Penalizes position-tracking errors over each RL decision interval.
2. **MSE + Tracking Progress:** Combines the negative MSE reward with a term that rewards reductions in absolute tracking error.

The second reward function generally produced improved tracking performance in the reported experiments.

## Controller Training Approaches

### 1. Fixed Proportional Gain + Adaptive Derivative Gain

The proportional-gain agent is trained first, with \(K_d=0\).

After training, the average selected \(K_p\) is used as a fixed proportional gain while a second agent learns to select \(K_d\).

During evaluation, \(K_p\) remains fixed and \(K_d\) changes online.

### 2. Coordinated Adaptive PD Control

The proportional-gain agent is trained first, again with \(K_d=0\).

Its learned policy is then frozen and used to select \(K_p\) online while the derivative-gain agent is trained.

During evaluation, both \(K_p\) and \(K_d\) are selected online by their respective learned policies.

## Evaluation Scenarios

Four scenarios were used to compare the RL controllers with conventional fixed-gain controllers.

| Test | Description |
|---|---|
| A — Setpoint Tracking | Changing position references without external load torque |
| B — Load Disturbance | Constant position reference with varying external load torque |
| C — Combined Disturbances | Changing reference positions, loads, and inertia |
| D — Held-Out Extreme Conditions | Operating conditions beyond the training ranges, including increased inertia, friction, and loading |

Performance was evaluated using **Mean Squared Error (MSE)** and **Mean Absolute Error (MAE)**, along with visual inspection of position tracking and gain-selection behavior.

## Key Findings

- Both Q-learning and SARSA learned policies capable of controlling the simulated motor under different operating conditions.
- The reward function incorporating tracking progress generally achieved lower tracking errors than negative MSE alone.
- Neither Q-learning nor SARSA consistently outperformed the other across all evaluation scenarios.
- Fixed proportional-gain controllers with adaptive derivative gains generally exhibited smoother responses.
- Coordinated adaptive controllers could improve tracking under certain disturbances but sometimes introduced additional oscillations.
- Conventional fixed-gain P and PD controllers remained competitive and frequently achieved lower tracking errors.

An important limitation was that the reward functions penalized position error but did not explicitly discourage frequent changes in controller gains.

## Limitations and Future Work

The current implementation uses tabular reinforcement learning, requiring continuous motor observations to be discretized into finite state spaces.

Possible improvements include:

- Adding penalties for excessive gain switching.
- Including additional controller information in the RL state representation.
- Investigating alternative state discretization strategies.
- Exploring continuous-state and continuous-action RL algorithms.
- Evaluating learned policies on different motor models.
- Investigating transfer from simulation to more realistic robotic systems.

**Current scope:** The reported RL experiments were performed in simulation. The project does not demonstrate validated transfer to a physical motor.

## Tools and Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Tabular Q-learning and SARSA
- Discrete-time DC motor simulation
- P and PD control

## Research Paper

The accompanying IEEE-format research paper documents the motor model, training methodology, reward functions, evaluation scenarios, and experimental results.

## References

- Sutton, R. S., and Barto, A. G. *Reinforcement Learning: An Introduction*, 2nd ed., MIT Press, 2018.
- Watkins, C. J. C. H., and Dayan, P. “Q-learning,” *Machine Learning*, 1992.
- Pololu Corporation. *172:1 Metal Gearmotor 25Dx71L mm LP 6V with 48 CPR Encoder*.

## Author
Marlon Steve Rivas Morataya
M.S. Robotics — Northeastern University
