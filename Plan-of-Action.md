## Generate training data

We will write a simple simulator that models ball movement and shots on goal. Tuples of the form `([x, y, dx, dy], {-1,+1})` will be generated over the course of running the simulator for a long time with random kicks to the ball. Here is a definition of the data terms:

- `x`: x-coordinate of the ball
- `y`: y-coordinate of the ball
- `dx`: velocity in x-direction
- `dy`: velocity in y-direction
- `+1`: shot on goal
- `-1`: no shot on goal

One thing to watch out for will be the noise present on the nao itself. I will not incorporate noise into the model for fear the model will learn to make predictions based on the noise itself.

## Softmax classifier

We treat the problem of shot detection as a classification problem and use training examples of the form `([x, y, dx, dy], {-1,+1})`. Additionally, we can treat this as a multi-class classification problem where the labels are the following:

- shot on goal (center)
- shot on goal (left)
- shot on goal (right)
- no shot on goal

We will train a softmax classifier to predict these labels. This should be well within the ability of a softmax classifier because the class label *is* a linear combination of the inputs.

## RNN with position only
## Cut out the Kalman Filter
## Frame space and kinematic features
## Only images
