## Optimal control vs Robust control
Optimal control assumes the model is perfect while Robust control assumes the model is imperfect. This book focuses on Robust control applications on UAVs.

## Robust Control
A successfully designed control system should be always able to maintain a stability and performance level in spite of uncertainties in system dynamics and/or in the working environment to a certain degree.

Robust control is not one controller but a design method. Robust control addresses uncertainty.

Robust control can only be achieved by a closed-loop (or feedback) system, which uses sensors to measure the actual output to adjust the input in order to achieve desired output. UAV systems are a linear, time-invariant, continuous time, multivariable feedback systems.

A mathematical model of any real system is always just an approximation of the true, physical reality of the system dynamics. Typical sources of the discrepancy include un-modeled (usually high-frequency) dynamics, neglected non-linearity in the modeling, effects of deliberate reduced-order models, and system-parameter variations due to environmental changes and torn-and-worn factors.