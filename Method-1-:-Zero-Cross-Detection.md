1. Ideal Case: A Pure Sinusoid

In an ideal, noiseless environment, a signal can be described as a perfect sine wave:

x(t)=Asin(2πf0​t+ϕ),

where A is the amplitude, f0​ is the fundamental frequency, and ϕ is the phase.

A zero-crossing occurs at the time t when the signal value is exactly zero, i.e., x(t)=0. This happens when the argument of the sine function is an integer multiple of π:
2πf0​t+ϕ=kπ,k∈Z.

To find the exact time of each zero-crossing, we can rearrange the equation:
tk​=2πf0​kπ−ϕ​.

For frequency estimation, we are typically interested in the period, which is the time between two consecutive positive-going zero-crossings. These occur at k=0,2,4,… or any even integer. The time difference between two such crossings is the period T0​: