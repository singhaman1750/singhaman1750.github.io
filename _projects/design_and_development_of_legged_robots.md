---
layout: research-area
title: Developing and Building Robots
research_summary: I build legged robots such as Stoch 3 to test mechanical designs and run locomotion experiments on hardware.
img: assets/img/research/stoch3-cad-to-robot.png
img_alt: The Stoch 3 CAD model on the left with a solid arrow pointing to the built quadruped on the right.
importance: 3
related_publications: true
---

## Overview

I build legged robots to test mechanical designs and run locomotion experiments. This work spans the leg structure, transmission, assembly, and the experiments needed to understand how the complete robot behaves.

## Motivation

On a physical robot, parts wear, transmissions have play, and some components are much harder to replace than others. A research platform has to support repeated experiments and make it practical to diagnose problems and try a new design.

## Goals

- Build platforms with accessible parts and assemblies that can be repaired between experiments.
- Document design choices and use hardware tests to characterize their trade-offs.

## Work to date

{% assign mirror_descent_key = '9812089' %}
{% assign stoch3_key = '10.1145/3787370.3787373' %}

- **Stoch 3.** We built a quadruped that uses a chain drive to place the knee actuator near the hip and combines sheet metal with 3D-printed spacers to keep the legs light. We documented the mechanical design and tested the assembled robot. {% cite stoch3_key %}
- **Locomotion experiments.** In related collaborations, we studied force control with a linear policy for robust quadruped locomotion {% cite force_control_linear_policy %} and used model predictive control to accelerate robot learning {% cite mirror_descent_key %}.

## Future work

I’d like to develop leg modules that make it easier to swap actuators or transmissions and compare them on the same robot under repeatable conditions.
