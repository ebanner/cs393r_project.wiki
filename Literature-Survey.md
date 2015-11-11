## Current Plans

Due to the expected difficulty of 

## Writeup

Developing a good goalie behavior requires a good model of the ball. The team in [11] maintains several Kalman filters for competing hypotheses with regards to competing hypotheses of where the ball is. They model the ball with position, velocity, and acceleration. In addition, they model the friction between the ball and the floor by learning from examples of how the ball slows down as it is rolled in front of the robot.

Other teams [1], [5] do not use Kalman filters to model the ball explicitly, but simply take an average of positions and use it to compute velocity.

All these methods are error prone and introduce error into the system. What's more is these tasks are being learned with the hope that they will be useful for classifying shots on goal. What is missing is tweaking these parameters to optimize the task of detecting shots on goal.

Most goalie behaviors move around [11], [1], [5], but for the purposes of this project, I will assume a static goalie position. I am focusing entirely on predicting shots on goal.

Learning has been applied to the area of robot soccer. For example, the team in [11] learns to model the friction between the floor and the ball by rolling the ball in front of the robot several times and calculating a parameter for this.

## Relevant Areas

### Vision

We use the blob formation union find and run-length encoding scheme found in [6] for blob-detection

### Softmax classifier

http://cs231n.github.io/linear-classify/

### Generating training data from a simulator

In [2], simulation is used to learn the parameters for a walk.

### Ball modelling

In [11], the ball is modeled by position and velocity. In the prediction step of where the ball is going to be, they model the friction between the ball and the ground. To do so, they learn this parameter by rolling the ball in front of the robot several times.

### Goalie behaviors from other teams

In [1], the team models the velocity of the ball explicitly by keeping a queue of global ball positions. They only estimate velocity if the queue exceeds a certain threshold. The queue is then split in half. In each half, the average is taken, resulting in two points in global coordinate space. From these two points, a velocity vector is calculated, which is taken to be the velocity of the ball. These values inform the goalie whether to step left, right, or to execute a save. This exact mapping is not discussed, though.

In [5], they just wait for the ball to get within a certain closeness threshold. They also incorporate localization and get a cache of position points, which they use to approximate velocity.

In [12], they use an "Intercept" behavior to have the goalie bum-rush the opponent as quickly as possible, rather than wait passively for the ball. To tell whether to enter this behavior, if the ball crosses a certain threshold with regards to closeness, this state is entered.

In [13], the team uses reinforcement learning via a policy gradient method and genetic algorithms to optimize dive times. It's not clear whether they are optimizing how fast they can dive or when they are diving.

### Kalman filter

In [3], the Kalman filter is introduced. Note the fact that the covariance matrices are left to the designer to come up with. This is a labor-intensive, error prone task.

In [4], the authors use discriminative models to tune the covariance matrices for a Kalman filter. In their case, they had access to gold-standard data via a highly-accurate GPS sensor on the robot's position they were modeling. In this case, we have no such gold-standard data. The best we could hope for is to learn from simulation, but gaussian noise is unlikely to reflect the true noise we experience on the nao.

### Recurrent Neural Network

http://karpathy.github.io/2015/05/21/rnn-effectiveness/

Recurrent neural networks are a generalization to feed-forward networks to time-series data. The network is able to condition its output on its previous hidden state and the current input. Recurrent neural networks have been used to predict stock prices [9] and language modeling.

### References

- [1] Peter Stone, Kurt Dresner, Peggy Fidelman, Nicholas K. Jong, Nate Kohl, Gregory Kuhlmann, Mohan Sridharan, and Daniel Stronger. The UT Austin Villa 2004 RoboCup Four-Legged Team: Coming of Age. Technical Report UT-AI-TR-04-313, The University of Texas at Austin, Department of Computer Sciences, AI Laboratory, 2004.
At http://www.cs.utexas.edu/ftp/pub/AI-Lab/index/html/Abstracts.2004.html#04-313

- [2] Alon Farchy, Samuel Barrett, Patrick MacAlpine, and Peter Stone. Humanoid Robots Learning to Walk Faster: From the Real World to Simulation and Back. In Proc. of 12th Int. Conf. on Autonomous Agents and Multiagent Systems (AAMAS), May 2013.
The videos referenced in the paper: original and optimized.

- [3] Thrun, Sebastian, Wolfram Burgard, and Dieter Fox. Probabilistic robotics. MIT press, 2005.

- [4] Abbeel, Pieter, et al. "Discriminative Training of Kalman Filters." Robotics: Science and Systems. 2005.

- [5] Peter Stone, Kurt Dresner, Selim T. Erdo\ugan, Peggy Fidelman, Nicholas K. Jong, Nate Kohl, Gregory Kuhlmann, Ellie Lin, Mohan Sridharan, Daniel Stronger, and Gurushyam Hariharan. The UT Austin Villa 2003 Four-Legged Team. In Daniel Polani, Brett Browning, Andrea Bonarini, and Kazuo Yoshida, editors, RoboCup-2003: Robot Soccer World Cup VII, Springer Verlag, Berlin, 2004.

- [6] Veloso, M., J. Bruce, and T. Balch. "Fast and Cheap Color Image Segmentation for Interactive Robots." Proceedings of the 2000 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS'00). Vol. 3. 2000.

- [7] http://karpathy.github.io/2015/05/21/rnn-effectiveness/

- [8] http://cs231n.github.io/linear-classify/

- [9] Kamijo, Ken-ichi, and Tetsuji Tanigawa. "Stock price pattern recognition-a recurrent neural network approach." Neural Networks, 1990., 1990 IJCNN International Joint Conference on. IEEE, 1990.

- [10] Kombrink, Stefan, et al. "Recurrent Neural Network Based Language Modeling in Meeting Recognition." INTERSPEECH. 2011.

- [11] http://www.b-human.de/downloads/publications/2013/CodeRelease2013.pdf

- [12] http://cgi.cse.unsw.edu.au/~robocup/2014ChampionTeamPaperReports/20100930-2010rUNSWiftTeamReport.pdf

- [13] https://drive.google.com/a/utexas.edu/file/d/0B2pxYoIDVWPdY3loSENNd2h1Z3c/view