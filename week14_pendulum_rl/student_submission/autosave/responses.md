# Autosaved RL pendulum responses

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)

## Reflective check-ins

### action_demo_takeaway

redone

### algorithm_policy_map_texture

The Q-table map looks blockier because it stores values in separate bins, while DQN uses a neural network to generalize between similar states, creating a smoother map.

### algorithm_table_size

**Choice:** It has 8 times as many rows

### background_design_parts

### ethical_observation_vs_reward

No, observing the animal does not mean the agent will avoid it. The reward function must give the agent a reason to avoid contact.

### evaluation_replay_curve_DQN_170

The agent balanced for 102 steps in the replay compared to an average of 134.3 during training.

### evaluation_replay_curve_Q-learning_500

The agent balanced for 103 steps in the replay, compared to an average of 163.1 during training.

### observation_demo_takeaway

Redo

### pendulum_state_variables

things

### policy_map_reading_DQN_170

The blue regions represent negative force and the red regions represent positive force, with smoother transitions than the Q-table.

### policy_map_reading_Q-learning_500

The blue region represents states where the agent prefers negative force, while red represents positive force.

### reward_abs_angle

done

### reward_demo_objective

## Mission explanations

### mission_1

**Reward:** To reward survival while penalizing excessive movement, leaning, and falling.

**Observation:** They allow the agent to understand the position and movement of both the cart and pole.

**Action:** The left and right forces allow the agent to correct the pole's balance.

**Policy Map:** The preferred push shows which direction the agent should move, while the state value indicates how rewarding that situation is expected to be.

### mission_2

**Reward:** I increased the cart position penalty to encourage the agent to stay centered while maintaining balance.

**Observation:** They provide information about the position and movement of both the cart and pole.

**Action:** The positive and negative forces allow the agent to correct its balance in either direction.

**Policy Map:** The preferred push shows which direction the agent favors, while the state value shows the expected future reward.

## Final reflection

_(not completed yet)_
