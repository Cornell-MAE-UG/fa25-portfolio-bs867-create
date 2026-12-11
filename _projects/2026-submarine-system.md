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

<img src="{{ '/assets/images/s12.png' | relative_url }}" alt="s12" width="500">

Figure 1: The six degree of freedom autonomous underwater vehicle studied in this project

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
- [Introduction](#introduction)
- [Equations of Motion](#equations-of-motion)
- [Open Loop Analysis](#open-loop-analysis-1234567)
- [State Space](#state-space-1234567)
- [Closed Loop Feedback Controller](#closed-loop-feedback-controller-89)
- [Conclusion](#conclusion)
- [Appendix](#appendix)

# Introduction

For a well-designed submarine, when the center of buoyancy (CoB) is above the center of gravity (CoG), the passive restoring torque in roll stabilizes the vehicle more easily even with less precise control. However, yaw has no passive hydrostatic restoring torque, so knowing the rotational inertia parameter is crucial to fine-tuning the submarine’s heading control.

Cornell University Autonomous Underwater Vehicle Project Team, from which we got data, uses a Linear Quadratic Regulator controller, and we used a PD-equivalent system to derive our ODE since LQR uses angular position as its feedback state.

<img src="{{ '/assets/images/s13.png' | relative_url }}" alt="s13" width="500">

Figure 2: AUV prepared for deployment before entering the waterik

# Equations of Motion  [1][2][3][4][5][6][7][8][9]
{: #equations-of-motion}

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


<img src="{{ '/assets/images/s6.png' | relative_url }}" alt="s6" width="500">

Figure 3: Conceptual closed loop yaw control diagram


<img src="{{ '/assets/images/s1.png' | relative_url }}" alt="s1" width="500">

Figure 4: Closed-loop Simulink model of the autonomous underwater vehicle’s yaw dynamics incorporating proportionalderivative (PD) feedback control, feedforward torque, rotational inertia, and hydrodynamic damping.


<img src="{{ '/assets/images/s2.png' | relative_url }}" alt="s2" width="500">

Figure 5: Comparison of commanded, simulated, and experimentally measured yaw angles under a sinusoidal
heading input at a frequency of 0.5 Hz. Yellow: Commanded yaw angle (reference input). Blue: Simulated yaw
angle obtained from the mathematical model. Orange: Experimentally measured yaw angle.



# Open Loop Analysis [1][2][3][4][5][6][7]

**ODE:**

$$
I\frac{d^2\theta}{dt^2}+b\frac{d\theta}{dt}=\tau(t)
$$

The initial conditions are as follows:

$$
\theta(0)=0
$$

$$
\dot{\theta}(0)=0
$$

Taking the Laplace transform:

$$
Is^2\Theta(s)+bs\Theta(s)=T(s)
$$

$$
(Is^2+bs)\Theta(s)=T(s)
$$

**Transfer function:**

$$
\frac{\Theta(s)}{T(s)}
=\frac{1}{Is^2+bs}
=\frac{1}{13.32s^2+13.92s}
$$

$$
s(13.32s+13.92)=0
$$

2 poles:

$$
s_1=0
$$

$$
s_2=-1.045
$$

This shows stability when not forced but not asymptotically stable.

The rotational velocity will continue to decay when torque is no longer applied.

A feedback loop is necessary to maintain stability and prevent the rotational velocity from decaying.


## Steady State Behavior
For a constant unit torque input:

$$
T(s)=\frac{1}{s}
$$

The heading response is:

$$
\theta(t)=0.07184t-0.06874(1-e^{-1.045t})
$$

As time heads to infinity, the exponential term goes to zero, so the heading keeps increasing to infinity:

$$
\theta(t)=0.07184t-0.06874
$$

The angular velocity approaches a steady value. At steady state, $\ddot{\theta}=0$:

$$
I\ddot{\theta}+b\dot{\theta}=\tau(t)
$$

$$
0+b\dot{\theta}_{ss}=\tau
$$

$$
\dot{\theta}_{ss}=\frac{\tau}{b}
$$

<img src="{{ '/assets/images/s3.png' | relative_url }}" alt="s3" width="500">

Figure 6: Open loop response to a unit step torque input. Left: heading increases over time. Right: angular velocity approaches its steady state value of 0.07184 rad/s, shown by the dashed line[8]. 

$$
G(s)=\frac{1}{13.32s^2+13.92s}
$$

$$
G(s)=\frac{1}{13.92s(0.957s+1)}
$$

$$
\tau_{OL}=\frac{I}{b}
=\frac{13.32}{13.92}
=0.957\text{ s}
$$

The open-loop system does not achieve a finite steady-state heading under a constant applied torque due to the presence of a pole at the origin. However, the angular velocity converges to a constant value as the hydrodynamic damping torque balances the applied torque. For a unit step torque input of 1 N·m, the predicted steady-state angular velocity is 0.07184 rad/s.

When the applied torque is removed, the angular velocity gradually decays to zero due to hydrodynamic damping. However, the submarine remains at its new heading rather than returning to its original orientation, since there is no passive restoring torque in the yaw direction. [8]

This shows that even though the submarine has natural rotational damping, it lacks its own heading restoration. Feedback control is needed to maintain a desired heading and counter any external disturbances.


## Open loop impulse response

Set $T(s)=1\text{ N}\cdot\text{m}\cdot\text{s}$.

$$
\Theta(s)=\frac{1}{Is^2+bs}
$$

$$
\theta(t)=\frac{1}{b}\left(1-e^{-(b/I)t}\right)
$$


<img src="{{ '/assets/images/s4.png' | relative_url }}" alt="s4" width="500">

Figure 7: Open loop heading response to a unit torque impulse. The heading settles at a new value as damping brings the angular velocity to 0.[8]

The submarine starts rotating due to the initial applied angular impulse. The damping starts to reduce its rotational velocity until eventually it is not rotating.

However, it settles at a different heading from its original heading.

<img src="{{ '/assets/images/s5.png' | relative_url }}" alt="s5" width="500">

Figure 8(top): Open loop plant magnitude response versus frequency[8]. 

Figure 9(bottom): Open loop plant phase response versus frequency [8]. 


# State Space [1][2][3][4][5][6][7]

To model the submarine’s yaw motion, the following equation of motion was used:

$$
I\ddot{\theta}+b\dot{\theta}=\tau(t)
$$

Where $\theta$ is the submarine’s yaw angle, $\dot{\theta}$ is its yaw rate and $\ddot{\theta}$ is its yaw acceleration. $I$ represents the submarine’s rotational inertia and $b$ is the rotational damping coefficient and $I\ddot{\theta}+b\dot{\theta}=\tau(t)$ is the applied yaw torque.

To put this equation into state-space form, two state variables were defined:

$$
x_1=\theta \qquad \text{and} \qquad x_2=\dot{\theta}
$$

The first state represents the submarine’s heading angle, and the second represents how fast the heading changes. The input is the applied torque $\tau(t)$ and the output is the heading angle, $\theta$.

Utilizing these state variables, the first state equation is:

$$
\dot{x}_1=x_2
$$

Now rearranging the equation of motion for yaw acceleration gives the second state equation:

$$
\dot{x}_2=-\frac{b}{I}x_2+\frac{1}{I}\tau(t)
$$

These equations can then be written in matrix form:

$$
\begin{bmatrix}
\dot{x}_1\\
\dot{x}_2
\end{bmatrix}
=
\underbrace{
\begin{bmatrix}
0 & 1\\
0 & -\frac{b}{I}
\end{bmatrix}
}_{A}
\begin{bmatrix}
x_1\\
x_2
\end{bmatrix}
+
\underbrace{
\begin{bmatrix}
0\\
\frac{1}{I}
\end{bmatrix}
}_{B}
\tau(t)
$$

Because the output is the heading angle, $y=x_1$, the output equation is as follows:

$$
y=
\underbrace{
\begin{bmatrix}
1 & 0
\end{bmatrix}
}_{C}
\begin{bmatrix}
x_1\\
x_2
\end{bmatrix}
+\underbrace{0}_{D}\tau(t)
$$

This model shows how the applied torque affects the submarine's yaw rate and, in turn, its heading angle. The damping term opposes the yaw rate, while the inertia determines how strongly the submarine accelerates in response to torque.

# Closed Loop Feedback Controller [8][9]

## Proportional (P) Controller

To control our heading, we need some type of feedback controller. We began with using a simpler P-controller. Error is defined as $e(t)=r(t)-\theta(t)$. The proportional controller produces a control signal defined as $u(t)=K_pe(t)$.

Setting this equal to our equation of motion,

$$
I\frac{d^2\theta}{dt^2}+b\frac{d\theta}{dt}=u(t)
$$

and using Laplace transformations, the closed loop transfer function is

$$
G_{CL}(s)=\frac{K_p}{Is^2+bs+K_p}
$$

When compared to the standard second order transfer function, we get that

$$
\omega_n=\sqrt{\frac{K_p}{I}}
$$

and

$$
\zeta=\frac{b}{2\sqrt{IK_p}}
$$

The transfer function for the control effort,

$$
G_U(s)=\frac{U(s)}{\Theta_{ref}(s)}
=\frac{K_p(Is^2+bs)}{Is^2+bs+K_p}
$$

and

$$
u_{max}=K_p(\theta_{ref}-\theta(0))
$$

Since $\theta(0)=0$, then

$$
u_{max}=K_p\theta_{ref}
$$

<img src="{{ '/assets/images/s7.png' | relative_url }}" alt="s7" width="500">

Figure 10: Closed loop block diagram of the AUV yaw system with proportional control and unity negative feedback


I used ChatGPT to make MATLAB code for the P controller. I experimented with different values of $K_p$ to achieve a rise time, $t_r\leq0.75\text{ s}$, with $\theta_{ref}=1\text{ rad}$. I was able to achieve this with $K_p\geq42$. The steady state error was 0. But, it’s important to note that the percentage max overshoot was 38.0118% at $K_p=42$, which of course only increases as we increase $K_p$ and the system becomes more unstable. Additionally the settling time is $t_s=7.5716\text{ s}$ at $K_p=42$.

<img src="{{ '/assets/images/s8.png' | relative_url }}" alt="s8" width="500">

Figure 11: Closed loop heading response (top) and control effort(bottom) for the proportional controller with $K_p=42$.

## Proportional-Derivative (PD) Controller
Our overshoot is still quite high, so we tried changing the controller to a PD-controller to reduce it. Our new controller is defined as

$$
u(t)=K_p(r(t)-\theta(t))
+K_d\left(-\frac{d\theta(t)}{dt}\right)
$$

Setting this equal to our equation of motion,

$$
I\frac{d^2\theta}{dt^2}+b\frac{d\theta}{dt}=u(t)
$$

and using Laplace transformations, we get the new closed loop transfer function,

$$
G_{CL}(s)=\frac{K_p}{Is^2+(b+K_d)s+K_p}
$$

Our control effort transfer function is defined as

$$
G_U(s)=\frac{K_p(Is^2+bs)}{Is^2+(b+K_d)s+K_p}
$$

<img src="{{ '/assets/images/s9.png' | relative_url }}" alt="s9" width="500">

Figure 12: Closed-loop block diagram of the AUV yaw system with a proportional-derivative (PD) controller. Proportional feedback uses the heading error, while derivative feedback uses the yaw rate.


I used ChatGPT to make MATLAB code for the PD controller. Adding a derivative controller will reduce overshoot but it also increases rise time. So, my new criteria is $t_r\leq1\text{ s}$ and $\%MO\leq10\%$. I used the same reference input of 1 radian. I tried to keep my $K_p=42$ which is the boundary I found in the last question but this was difficult with the criteria I wanted to achieve. I found that $K_p=47$ and $K_d=16$ worked well to achieve both goals. If I wanted 0% overshoot while keeping $K_p=42$, I needed a minimum value of $K_d=31$.

<img src="{{ '/assets/images/s10.png' | relative_url }}" alt="s10" width="500">

Figure 13: Closed-loop heading response (top) and control effort (bottom) for the PD controller with $K_p=47$ , $K_d=16$ , and a 1-radian reference input.

<img src="{{ '/assets/images/s11.png' | relative_url }}" alt="s11" width="500">

Figure 14: Closed-loop heading response (top) and control effort (bottom) for the PD controller with $𝐾_p=42$, $𝐾_𝑑=31%, and a 1-radian reference input.

Overall, the PD-controller works much better than just the P-controller alone because the PD controller finds a good balance between the percent overshoot, the settling time, and rise time. We would need a bit more specific information to limit the max control effort and that may help us figure out if we should further look into a proportional-integral controller or proportional-integral-derivative controller.


# Conclusion

This case study explores the active submarine system’s ability to control heading underwater. We analyzed real data to develop estimate parameters that models the yaw dynamics and control performance. We used seven frequencies from sinusoidal inputs to develop the magnitude and phase responses for accuracy heading response. The effective rotational inertia and hydrodynamic damping coefficient were estimated to be 13.32 kg·m² and 13.92 N·m·s/rad, respectively. The open-loop analysis shows that the system is marginally stable for natural response. The time constant was calculated to be 0.957 seconds. The Bode plot showed increasing magnitude amplification and phase lag for higher frequencies, making the heading less accurate. We then explored adding a P-controller and PD-controller to make the heading more accurate. We made constraints on the rise time and overshoot to decide the value of the controller constants. We found that the PD controller worked better than the P-controller to balance both the rise time and max overshoot. In the future, we could also explore a PID controller to see if we can optimize the system more. Overall, this analysis builds a foundation for future controller adjustments and improvements in the submarine's heading stability and tracking accuracy.

# Appendix
### Data

[[1]](https://drive.google.com/file/d/1wit_u2cBR4GMOjX6djbIpZCuGwkSrU1N/view) Yaw_0.100hz 

[[2]](https://drive.google.com/file/d/1HdFTNtuoAw0GfanAuAmO8c2l9N2USFN4/view) Yaw_0.150hz 

[[3]](https://drive.google.com/file/d/1tgyzlagqDm6DBHA10wRV4_1BXcyn1Qcm/view) Yaw_0.200hz 

[[4]](https://drive.google.com/file/d/1iPpfScx1T_1HRFIUBtI_x_JEPriMUOkp/view) Yaw_0.300hz 

[[5]](https://drive.google.com/file/d/1Pge7Q6UkJf6hplOLQXOf1WWqMWe0i4jD/view) Yaw_0.500hz 

[[6]](https://drive.google.com/file/d/15dg2dHIRXFcK8RDXKX27E8CNHUKoW_a9/view) Yaw_0.650hz 

[[7]](https://drive.google.com/file/d/1J5vfz9WjnHj3XCktoe6dxiaFOkbCW3ri/view) Yaw_0.900hz 

[8] ChatGPT

[[9]] MAE 3260 Week 4 Lecture Notes (Laplace Transform & Transfer Functions)