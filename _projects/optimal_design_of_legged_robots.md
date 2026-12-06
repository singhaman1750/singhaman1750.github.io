---
layout: research-area
title: Co-Design of Legged Robots
research_summary: I optimize leg geometry, actuator parameters, and motion together for tasks such as jumping.
img: assets/img/research/legged-robot-codesign.png
importance: 2
related_publications: true
---

## Overview

I study how to design a leg and its actuation around a task. Jumping is a useful test case because the linkage geometry, motor, gearbox, and commanded motion all affect how high the robot can jump and how much energy it uses.

## Motivation

When the hardware is fixed early, the controller has to work within limits that could have been changed at the design stage. A different linkage can shift the required joint torque, while a different gearbox can change both the available torque and the mass the leg has to move.

## Goals

- Jointly choose leg geometry, actuator parameters, and motion for a target task.
- Use component mass models and manufacturing constraints so optimized designs can be built and compared with a baseline.

## Work to date

- **Energy-aware monoped jumping.** We developed a three-stage framework that optimizes jump height and mechanical energy while accounting for gearbox geometry and component masses. {% cite humanoids2025codesignOfMonopedDetailedActuatorModelling %}
- **Five-bar monoped jumping.** We explored co-design for a five-bar leg, where linkage geometry changes the relationship between motor torque and force at the foot. {% cite mishra2026codesignframeworkhighperformancejumping %}

## Future work

I’d like to extend this approach from individual jumps to repeated motions and tasks such as running, where landing loads and actuator heating can affect the best design.
