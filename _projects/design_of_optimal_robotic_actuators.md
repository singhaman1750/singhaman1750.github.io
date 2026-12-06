---
layout: research-area
title: Optimal Robotic Actuator Design
research_summary: I optimize planetary gearboxes for legged robots, then generate CAD, build prototypes, and test them on the bench.
img: assets/img/research/actuator-prototypes.png
img_alt: Six actuators in two rows. ISSPG and ESSPG CAD models, Stoch-3 QDD, COMPAct, blue BiPathCPG, and black conventional CPG.
importance: 1
related_publications: true
---

## Overview

I design actuators for legged robots, with an emphasis on compact planetary gearboxes. My work combines computational optimization, automated CAD, and bench testing to turn a set of performance requirements into a buildable actuator.

## Motivation

A higher gear ratio can increase output torque, but it can also raise reflected inertia and make a joint harder to backdrive. Gear geometry and materials affect stiffness, backlash, and packaging. These trade-offs matter when a robot has to absorb a landing or produce a quick burst of torque.

## Goals

- Compare gearbox architectures for a given motor, gear ratio, and set of manufacturing constraints.
- Generate CAD from optimized parameters and measure how the resulting hardware performs.

## Work to date

{% assign compact_key = '11697513' %}
{% assign gearbox_comparison_key = '10.1145/3787370.3787403' %}

- **COMPAct** optimizes four planetary gearbox layouts and generates parametric CAD. We built and tested two 3D-printed designs to measure efficiency, backlash, and torsional stiffness. {% cite compact_key %}
- **BiPathCPG** adds a second load path to a compound planetary gearbox. Our prototype was 1.7 times as stiff in torsion and had 32% less backlash than the conventional prototype tested alongside it. {% cite kapa2026bipathcpgnovelloadsharingdesign %}
- **Single-stage planetary gearboxes.** We compared internal and external arrangements for legged robot actuators. {% cite gearbox_comparison_key %}
- **DTEA** explores an actuator that can switch between series and parallel compliance in real time. {% cite ramesh2026dteadualtopologyelasticactuator %}

## Future work

I’d like to account for temperature and wear during repeated loading, then use those measurements to guide material and geometry choices before fabrication.
