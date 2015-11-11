## Generate training data

We will write a simple simulator that models ball movement and shots on goal. The following data will be generated over the course of the simulator running kicking the ball randomly for a while:

- `x`: x-coordinate of the ball
- `y`: y-coordinate of the ball
- `dx`: velocity in x-direction
- `dy`: velocity in y-direction
- `+1`: shot on goal
- `-1`: no shot on goal

## Softmax classifier

We treat the problem of shot detection as a classification problem and use training examples of the form `([x, y, dx, dy], {-1,+1})`. Additionally, we can treat this as a multi-class classification problem where the labels are the following:

- shot on goal (center)
- shot on goal (left)
- shot on goal (right)
- no shot on goal

We will train a softmax classifier to predict these labels.

## RNN with position only
## Cut out the Kalman Filter
## Frame space and kinematic features
## Only images
