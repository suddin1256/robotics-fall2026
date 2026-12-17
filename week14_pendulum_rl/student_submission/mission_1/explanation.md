# Mission 1 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: Q-learning
- Observations: cart_position, cart_velocity, pole_angle, pole_angular_velocity
- Actions: -10, 10
- Reward function: 1 x alive each step + 1 x cart position + 1 x pole angular velocity + 1 x pole angle + -8 x fell
- Steps balanced: 103
- Mean cart offset: 1.2% of half-track

## Explanations

### Reward

To reward survival while penalizing excessive movement, leaning, and falling.

### Observation

They allow the agent to understand the position and movement of both the cart and pole.

### Action

The left and right forces allow the agent to correct the pole's balance.

### Policy_Map

The preferred push shows which direction the agent should move, while the state value indicates how rewarding that situation is expected to be.