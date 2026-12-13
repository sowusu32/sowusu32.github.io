---
title: "Damped Wave Model of the Lightning Return Stroke"
excerpt: "Current work in progress with Dr. Saulo Orizaga: an analytical series solution of the damped wave (telegrapher's) equation for the potential along a lightning channel, implemented in MATLAB and verified against exact solutions."
collection: portfolio
type: "Current work in progress"
venue: "New Mexico Tech, with Dr. Saulo Orizaga"
date: 2026-12-01
---

*Current work in progress with my research advisor, Dr. Saulo Orizaga, Department of Mathematics, New Mexico Tech. This research is ongoing and has not been published; results may change as the work continues.*

## Abstract (work in progress)

When the downward leader of a lightning flash reaches the ground, a return stroke travels up the channel and neutralizes its charge. Treating the channel as a lossy transmission line, the telegrapher's equations reduce to a damped wave equation for the channel potential. This ongoing work develops an analytical series solution of the damped wave equation on a finite channel with a time-dependent boundary potential, using boundary lifting, separation of variables and variation of parameters. A radical test is applied to each Fourier mode, so overdamped, critically damped and underdamped modes are treated separately, and every integral is evaluated in closed form for an exponential ground-contact boundary condition. The full calculation is implemented in MATLAB without finite differences. So far, the series solution has been checked against two exact solutions obtained by Laplace transform, d'Alembert's solution for a lossless channel and a Bessel-function solution for a resistive channel, and the difference shrinks steadily as more terms are included. The analysis also traces a spurious secondary peak that appeared in an earlier computation: it comes from a top boundary condition that does not match the initial potential, not from the treatment of the radical or from truncation of the series, and it disappears under the boundary conditions of da Silva et al. (2026). Initial parameter studies show how channel resistance and the rise time of the ground contact control how far up the channel is neutralized, and why simulations should stop before the wave reaches the top of the channel or use an absorbing top boundary.

## In plain terms

Lightning's bright "return stroke" is a wave that races up the channel and drains its charge. I am modeling it with a damped wave equation, solving that equation exactly as an infinite series, and checking the result against known exact solutions. So far, the work has tracked down a strange extra spike in an earlier simulation and showed that it came from a boundary condition at the top of the channel, not from the physics. The model also shows how the channel's resistance and how quickly the lightning connects to the ground control how much of the channel is neutralized.

## Next steps (in progress)

* Compare the model with measured return-stroke data (front speed, attenuation and current)
* Compute the channel current from the potential
* Add an absorbing boundary at the top of the channel
* Allow channel parameters to change with height
