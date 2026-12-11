---
layout: project
title: What's Sub??
description: Explored submarine system, how it controls heading, open loop analysis, feedback controllers
image: /assets/images/submarine.png
---
Group: Nayana Zachariah, Catherine Seo, Suri Skomra, Ei Thiri Kyaw

# What's Sub??

## Topic of Interest: 6 DOF Autonomous Underwater Vehicle

**By: Ei Thiri Kyaw, Badia Syed, Suri Skomra, Nayana Zachariah, Catherine Seo**

## Abstract

For this project, we aim to investigate the dynamics and control of a six-degree-of-freedom autonomous underwater vehicle (AUV), with a particular focus on its yaw motion. We chose this project because AUVs are widely used for ocean exploration and provide an interesting application of system dynamics and control theory. We plan to develop a mathematical model of the vehicle’s yaw dynamics, analyze its open-loop behavior, and investigate feedback control strategies for stability and command following. Additionally, we aim to examine how external disturbances, such as ocean currents, affect the vehicle’s motion and evaluate how effectively the controller rejects these disturbances.

**List of MAE 3260 concepts or skills used in this group work:**

We used modeling with ODEs, transfer functions, state space models, block diagrams, open loop systems, parameter estimation, steady state behavior analysis, frequency response, passive design, bode plots, feedback control law, command following, and disturbance rejection.

**Catherine:** Acquired real time data, wrote introduction, defined ODE and transfer function, and estimated vehicle parameters.

**Ei:** Wrote the equations of motion and explained relevant variables/assumptions and created the simulation. I learned that you can simplify a complex physical system into a mathematical model using reasonable assumptions and simulate its dynamic behavior.

**Suri:** Created state-space model and block diagram showing inputs, states, and outputs.

**Nayana:** Drew bode plots and conducted an open-loop analysis to examine stability and other behaviors. I took away from the open loop analysis how the submarine lacks its own heading restoration so feedback control is required for accurate heading.

**Badia:** Created two feedback controllers (P and PD controllers) and found controller parameters for specific criteria. My main takeaway from designing the feedback controller is that it’s a very fine balance trying to meet several criteria, especially with multiple types of controllers, such as the PD controller I explored.


# Table of Contents
- [Introduction](#baseline-design)
- [Equations of Motion](#my-final-design)
- [Open Loop Analysis](#open-loop-analysis)
- [State Space](#state-space)
- [Closed Loop Feedback Controller](#closed-loop-feedback-controller)
- [Conclusion](#conclusion)
- [Appendix](#appendix)

# Introduction

For a well-designed submarine, when the center of buoyancy (CoB) is above the center of gravity (CoG), the passive restoring torque in roll stabilizes the vehicle more easily even with less precise control. However, yaw has no passive hydrostatic restoring torque, so knowing the rotational inertia parameter is crucial to fine-tuning the submarine’s heading control.

Cornell University Autonomous Underwater Vehicle Project Team, from which we got data, uses a Linear Quadratic Regulator controller, and we used a PD-equivalent system to derive our ODE since LQR uses angular position as its feedback state.


# Equations of Motion  [1][2][3][4][5][6][7][8][9]

An autonomous underwater vehicle (AUV) operates with six degrees of freedom, consisting of three translational motions (surge, sway, and heave) and three rotational motions (roll, pitch, and yaw). For the purposes of this study, we focused on the yaw motion of the vehicle, which describes its rotation about the vertical axis. This allows us to simplify the dynamic model by isolating the forces and moments that contribute to changes in the vehicle's heading.

The primary forces and moments considered in the yaw motion of the AUV are:

- **Thruster-generated torque:** The thrusters generate forces that act at a distance from the vehicle's center of mass. These forces produce a net moment about the vertical axis, allowing the vehicle to change its heading.

- **Hydrodynamic damping:** As the vehicle rotates underwater, the surrounding fluid exerts resistive forces on its surfaces. These forces produce a moment that opposes the direction of rotation. For simplicity, this moment is modeled as being linearly proportional to angular velocity.

- **Rotational inertia:** The moment of inertia of the vehicle determines its resistance to angular acceleration. A vehicle with a greater moment of inertia requires more torque to achieve the same angular acceleration.

- **Weight and buoyancy:** Gravitational and buoyant forces act vertically through the center of gravity and center of buoyancy, respectively. Under the assumed operating conditions, these forces do not produce a moment about the vertical yaw axis.

- **External disturbances:** Water currents and turbulence may introduce additional forces and moments. However, these disturbances are neglected in the simplified model.

**ODE:**

$$
I\frac{d^2\theta}{dt^2}+b\frac{d\theta}{dt}=\tau(t)
$$

$I$ ($\mathrm{kg}\cdot\mathrm{m}^2$) = Moment of inertia that describes how difficult it is to change the submarine’s angular velocity about its yaw axis. High $I$ value means more mass is distributed away from its axis.

$b$ ($\frac{\mathrm{N}\cdot\mathrm{m}\cdot\mathrm{s}}{\mathrm{rad}}$) = Rotational damping coefficient describes the hydrodynamic resistance of the submarine when rotating in water. High $b$ value means more torque is required to remain in the same angular velocity.

**Laplace transform:**

$$
I\mathcal{L}\left\{\frac{d^2\theta}{dt^2}\right\}
+b\mathcal{L}\left\{\frac{d\theta}{dt}\right\}
=\mathcal{L}\{\tau(t)\}
$$

Laplace transform properties:

$$
\mathcal{L}\left\{\frac{d\theta}{dt}\right\}
=s\Theta(s)-\theta(0)
$$

$$
\mathcal{L}\left\{\frac{d^2\theta}{dt^2}\right\}
=s^2\Theta(s)-s\theta(0)-\dot{\theta}(0)
$$

$$
I[s^2\Theta(s)-s\theta(0)-\dot{\theta}(0)]
+b[s\Theta(s)-\theta(0)]=T(s)
$$

Initial conditions:

- $\theta(0)=0$
- $\dot{\theta}(0)=0$

$$
Is^2\Theta(s)+bs\Theta(s)=T(s)
$$

$$
(Is^2+bs)\Theta(s)=T(s)
$$

**Transfer function:**

$$
\frac{\text{output}}{\text{input}}
=\frac{\text{angular position}}{\text{applied torque}}
=\frac{\Theta(s)}{T(s)}
=\frac{1}{Is^2+bs}
$$






An autonomous underwater vehicle (AUV) operates with six degrees of freedom, consisting of three translational motions (surge, sway, and heave) and three rotational motions (roll, pitch, and yaw). For the purposes of this study, we focused on the yaw motion of the vehicle, which describes its rotation about the vertical axis. This allows us to simplify the dynamic model by isolating the forces and moments that contribute to changes in the vehicle's heading.

The primary forces and moments considered in the yaw motion of the AUV are:

- Thruster-generated torque: The thrusters generate forces that act at a distance from the vehicle's center of  mass. These forces produce a net moment about the vertical axis, allowing the vehicle to change its heading.

- Hydrodynamic damping: As the vehicle rotates underwater, the surrounding fluid exerts resistive forces on its surfaces. These forces produce a moment that opposes the direction of rotation. For simplicity, this moment is modeled as being linearly proportional to angular velocity.

- Rotational inertia: The moment of inertia of the vehicle determines its resistance to angular acceleration. A vehicle with a greater moment of inertia requires more torque to achieve the same angular acceleration.

- Weight and buoyancy: Gravitational and buoyant forces act vertically through the center of gravity and center of buoyancy, respectively. Under the assumed operating conditions, these forces do not produce a moment about the vertical yaw axis. 
- External disturbances: Water currents and turbulence may introduce additional forces and moments. However, these disturbances are neglected in the simplified model.

 ODE: Id2dt2+bddt=𝜏(t) 

I (kg*m^2) = Moment of inertia that describes how difficult it is to change the submarine’s angular velocity about its yaw axis. High I value means more mass is distributed away from its axis. 

b Nms/rad = Rotational damping coefficient describes the hydrodynamic resistance of the submarine when rotating in water.  High b value means more torque is required to remain in the same angular velocity. 

Laplace transform: Iℒ{d2dt2} +bℒ{ddt} =ℒ{𝜏(t)} 
Laplace transform properties:
ℒ{ddt} = s(s) - (0)
ℒ{ddt} = s2(s)-s(0) - ddt(0)

I[s2(s)-s(0)-(0)]+b[s(s)-(0)]=T(s)
Initial conditions:
(0)=0
(0)=0

Is2(s)+bs(s)=T(s)
(Is2+bs)(s)=T(s)

Transfer function: outputinput=angular positionapplied torque=(s)T(s)=1Is2+bs

This is a screenshot of our closed-loop Simulink model of the autonomous underwater vehicle’s yaw dynamics incorporating proportional-derivative (PD) feedback control, feedforward torque, rotational inertia, and hydrodynamic damping.

<img src="{{ '/assets/images/s1.png' | relative_url }}" alt="s1" width="500">

This is a comparison of commanded, simulated, and experimentally measured yaw angles under a sinusoidal heading input at a frequency of 0.5 Hz. Yellow: Commanded yaw angle (reference input). Blue: Simulated yaw angle obtained from the mathematical model. Orange: Experimentally measured yaw angle.

<img src="{{ '/assets/images/s2.png' | relative_url }}" alt="s2" width="500">

# Open Loop Analysis

ODE: Id2dt2+bddt=𝜏(t) 

Initial conditions:
(0)=0
(0)=0

Laplace transform: 
Is2(s)+bs(s)=T(s)
(Is2+bs)(s)=T(s)

Transfer function: (s)T(s)=1Is2+bs = 113.32s2+13.92s
s(13.32s + 13.92) = 0 
2 poles:
s1=0
s2= -1.045

This shows stability when not forced but not asymptotically stable. The rotational velocity will continue to decay when torque is no longer applied. A feedback loop is necessary to maintain stability and prevent the rotational velocity from decaying.

## Steady State Behavior
For a constant unit torque input: 

T(s)=1/s

The heading response is: (t)=0.07184t-0.06874(1-e-1.045t)

As time heads to infinity, the exponential term goes to zero, so the heading keeps increasing to infinity: 

(t)=0.07184t-0.06874 

The angular velocity approaches a steady value. At steady state,  = 0:

I+b=(t)
0+bss=
ss=/b


<img src="{{ '/assets/images/s3.png' | relative_url }}" alt="s3" width="500">

G(s)=1/13.32s2+13.92s

G(s)=1/13.92s(0.957s+1)

OL=Ib = 13.32/13.92 = 0.957s

The open-loop system does not achieve a finite steady-state heading under a constant applied torque due to the presence of a pole at the origin. However, the angular velocity converges to a constant value as the hydrodynamic damping torque balances the applied torque. For a unit step torque input of 1 N·m, the predicted steady-state angular velocity is 0.07184 rad/s .

When the applied torque is removed, the angular velocity gradually decays to zero due to hydrodynamic damping. However, the submarine remains at its new heading rather than returning to its original orientation, since there is no passive restoring torque in the yaw direction.

This demonstrates that although the submarine exhibits natural rotational damping, it lacks inherent heading restoration. Feedback control is therefore necessary to maintain a desired heading and reject external disturbances.

## Open loop impulse response

Set T(s) = 1 Nms

(s)=1Is2+bs
(t)= 1/b(1-e)^(-b/I *t)

<img src="{{ '/assets/images/s4.png' | relative_url }}" alt="s4" width="500">

The submarine starts rotating due to the initial applied angular impulse. The damping starts to reduce its rotational velocity until eventually it is not rotating..

However, it settles at a different heading from its original heading.

<img src="{{ '/assets/images/s5.png' | relative_url }}" alt="s5" width="500">

G(s)=113.32s2+13.92s

G(s)=113.92s(0.957s+1)

OL=Ib = 13.32/13.92 = 0.957s

The open-loop system does not achieve a finite steady-state heading under a constant applied torque due to the presence of a pole at the origin. However, the angular velocity converges to a constant value as the hydrodynamic damping torque balances the applied torque. For a unit step torque input of 1 N·m, the predicted steady-state angular velocity is 0.07184 rad/s .


## Steady State Behavior
For constant unit torque input: T(s)=1s



# State Space


# Closed Loop Feedback Controller


# Conclusion


# Appendix
