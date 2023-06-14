Previous research suggested that state space control is well suited for solving the task of stabilizing the system and controlling the translational position of it. The system states shall be:
* Tilt speed
* Tilt angle
* Wheel speed
* Wheel angle

The development of the control design and the resulting system dynamics are described in detail in the [project report](https://github.com/robin-mueller/minseg/blob/master/report.pdf) under chapter 4 and 5. In summary, the system can be successfully controlled using state space control design assuming a sufficiently accurate system model is available. The biggest challenges turn out to be determining the robot orientation and compensating for model inaccuracies.