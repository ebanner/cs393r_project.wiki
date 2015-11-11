## Generate Training Data

We will write a simple simulator that models ball movement and shots on goal. Tuples of the form `([x, y, dx, dy], {-1,+1})` will be generated over the course of running the simulator for a long time with random kicks to the ball. Here is a definition of the data terms:

- `x`: x-coordinate of the ball
- `y`: y-coordinate of the ball
- `dx`: velocity in x-direction
- `dy`: velocity in y-direction
- `+1`: shot on goal
- `-1`: no shot on goal

One thing to watch out for will be the noise present on the nao itself. I will not incorporate noise into the model for fear the model will learn to make predictions based on the noise itself.

## Softmax Classifier

We treat the problem of shot detection as a classification problem and use training examples of the form `([x, y, dx, dy], {-1,+1})`. Additionally, we can treat this as a multi-class classification problem where the labels are the following:

- shot on goal (center)
- shot on goal (left)
- shot on goal (right)
- no shot on goal

We will train a softmax classifier to predict these labels. This should be well within the ability of a softmax classifier because the class label *is* a linear combination of the inputs.

## RNN with Position only

I will train a RNN on global position data alone. This has the benefit of eliminating the noisy velocity estimates estimated from the Kalman filter. The use of a RNN is key because the RNN is able to condition its prediction on previous inputs. No model that makes a markov assumption and gets only position data will be able to predict shots on goal with reasonable accuracy.

## Cut out the Kalman Filter

Here, we remove our dependence on the Kalman filter entirely and use only the ball bearing and distance calculated by vision to the ball as inputs to the RNN. This has the advantage of completely eliminating the error introduced by the Kalman filter estimates.

I expect to reach this stage for the scope of this project.

## Frame-Space and Kinematic Features

We forgoe vision distance and rely solely on `x` and `y` ball coordinates in frame-space. This has the benefit of removing potentially noisy vision distance estimates at the cost of an added data collection phase. However, this step will require a data collection process, which could be time consuming.

## Only Images

This is the holy grail. By throwing away all intermediate noisy calculations (e.g. ball location, size, and distance), predictions are made solely from visual data. This stage is the most difficult of all. A CNN will most likely have to be trained to extract good features (possibly unsupervised on past robocup games) and the training data from 4 will be used.