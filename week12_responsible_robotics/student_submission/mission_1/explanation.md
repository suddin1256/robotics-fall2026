# mission_1 explanations

## necessity

For the privacy policies, collecting only the event data is necessary and proportionate because deciding whether a person needs assistance requires behavioral cues like person orientation, posture, or gesture signals. I deliberately excluded continuous video and raw video storage since retaining identifiable videos or health details goes against the immediate assistance goal and creates unnecessary security risks.

## lifecycle

When a person approaches the robot and pauses, the sensors collect data only after a just-in-time opt-in consent prompt is approved. These features would be processed locally on the robot to decide whether assistance is necessary, without needing to transmit raw video to the cloud or save the footage.

## tradeoff

Restricting the collection of data to only local events and not allowing raw data storage reduces utility slightly, because edge cases are harder to diagnose without video footage, while keeping the privacy risk low. However, these automated checks do not cover bystander consent.
