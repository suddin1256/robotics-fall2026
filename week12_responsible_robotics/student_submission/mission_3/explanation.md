# mission_3 explanations

## scenario_trace

In person nearby, a proximity sensor detects a nearby user,  which would trigger the speed cap and the personal space buffer while signaling intent through visual and audio feedback. The user will retain the physical stop authority. In low confidence, perception falls below the threshold of .8 confindence which blocks autonomous action and starts the stop and request-help fallback. In network loss, connectivity drops, triggering the local fallback so the robot stops safely without needing the cloud.

## accessibility

Visual and audio state feedback serve different senses, so deaf users receive visual status, and blind users receive spoken or tone alerts, while text controls and the physical stop button provide a separate tactile safety intervention. However, an unsupported access need remains for users with both deafness and blindness and even limited fine-motor mobility, since tactile braille feedback and hands-free voice and switch controls are absent.

## authority

The robot may act autonomously only when its confidence is at least 0.80, network and model health are intact, and speed and personal-space limits are respected. A human must confirm consequential actions, and any bystander or operator can override or stop the robot with the independent emergency stop or physical stop control. This allocation keeps routine navigation responsive while preventing irreversible harm under uncertainty.
