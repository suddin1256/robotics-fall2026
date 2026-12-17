# Mission 2 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: DQN
- Observations: cart_position, cart_velocity, pole_angle, pole_angular_velocity
- Actions: -10, 10
- Reward function: 1 x alive each step + 1 x cart position + 1 x pole angular velocity + 1 x pole angle + -8 x fell
- Steps balanced: 102
- Mean cart offset: 7.8% of half-track

## Explanations

### Reward

I increased the cart position penalty to encourage the agent to stay centered while maintaining balance.

### Observation

They provide information about the position and movement of both the cart and pole.

### Action

The positive and negative forces allow the agent to correct its balance in either direction.

### Policy_Map

The preferred push shows which direction the agent favors, while the state value shows the expected future reward.