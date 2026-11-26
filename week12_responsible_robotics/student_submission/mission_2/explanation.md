# mission_2 explanations

## diagnosis

Before intervention, well-lit had perfect detection, while low light and mobility aid present suffered high false negatives, and darker scenes had both missed detections and false alarms. For an assistance robot, false negatives matter most because failing to detect a person in a dark room or a person with disabilities leaves them without assistance, which means the use case of this robot fails.

## intervention

Selecting an alternate sensor improves raw perception across low visibility and varied conditions by providing a stronger signal-to-noise difference rather than relying only on the standard RGB video, as long as the secondary sensor remains calibrated and unobstructed. Changing the 0.55 threshold alone isn't enough because baseline scores overlap across groups: lowering the threshold to catch missed low-light or mobility aid-present positives triggers too many false positives in darker_scene, while raising it worsens missed detections.

## tradeoffs

With an alternate sensor and abstention routed to human review, the TPR gap drops to 0, and the worst-group FPR reaches 0, benefiting low-light, darker-scene, and mobility-aid-present users. Costs include lower automated coverage and a 0.219 review rate. Uncertainties remain around real-world reviewer delays and unseen edge cases.
