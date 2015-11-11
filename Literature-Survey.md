## Relevant Areas

- Softmax classifier
  - http://cs231n.github.io/linear-classify/
- Generating training data from a simulator
- Goalie behaviors from other teams
  - In one, the team models the velocity of the ball explicitly. They model the velocity by keeping a queue of global ball positions and only model the velocity if the queue exceeds a certain threshold. This queue is split in half. In each half, the average is taken, resulting in two points. From these two points, a velocity vector is calculated. This is taken to be the velocity. These values inform the goalie whether to step left, right, or to execute a save. This exact mapping is not discussed, though.
- Kalman filter
- Recurrent Neural Network
- Convolutional Neural Network

- [1] Peter Stone, Kurt Dresner, Peggy Fidelman, Nicholas K. Jong, Nate Kohl, Gregory Kuhlmann, Mohan Sridharan, and Daniel Stronger. The UT Austin Villa 2004 RoboCup Four-Legged Team: Coming of Age. Technical Report UT-AI-TR-04-313, The University of Texas at Austin, Department of Computer Sciences, AI Laboratory, 2004.
At http://www.cs.utexas.edu/ftp/pub/AI-Lab/index/html/Abstracts.2004.html#04-313