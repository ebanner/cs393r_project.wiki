## Relevant Areas

### Softmax classifier

http://cs231n.github.io/linear-classify/

### Generating training data from a simulator

In [2], simulation is used to learn the parameters for a walk.

### Goalie behaviors from other teams

In [1], the team models the velocity of the ball explicitly by keeping a queue of global ball positions. They only estimate velocity if the queue exceeds a certain threshold. The queue is then split in half. In each half, the average is taken, resulting in two points in global coordinate space. From these two points, a velocity vector is calculated, which is taken to be the velocity of the ball. These values inform the goalie whether to step left, right, or to execute a save. This exact mapping is not discussed, though.

### Kalman filter

- In [3], the Kalman filter is introduced

### Recurrent Neural Network

### Convolutional Neural Network

### References

- [1] Peter Stone, Kurt Dresner, Peggy Fidelman, Nicholas K. Jong, Nate Kohl, Gregory Kuhlmann, Mohan Sridharan, and Daniel Stronger. The UT Austin Villa 2004 RoboCup Four-Legged Team: Coming of Age. Technical Report UT-AI-TR-04-313, The University of Texas at Austin, Department of Computer Sciences, AI Laboratory, 2004.
At http://www.cs.utexas.edu/ftp/pub/AI-Lab/index/html/Abstracts.2004.html#04-313

- [2] Alon Farchy, Samuel Barrett, Patrick MacAlpine, and Peter Stone. Humanoid Robots Learning to Walk Faster: From the Real World to Simulation and Back. In Proc. of 12th Int. Conf. on Autonomous Agents and Multiagent Systems (AAMAS), May 2013.
The videos referenced in the paper: original and optimized.

- [3] Thrun, Sebastian, Wolfram Burgard, and Dieter Fox. Probabilistic robotics. MIT press, 2005.