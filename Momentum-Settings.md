**RestrictAngle:** The angle used for the curve's second control point is calculated from the angle between the current and next note, but it is restricted so that the cursor does not go "backwards". RestrictAngle is the "minimum" angle (from both sides) allowed for the control point.

**DistanceMult:** Multiplier applied on distance used for control point 1 when the angle is restricted.

**DistanceMultEnd:** Multiplier applied on distance used for control point 2 when the angle is restricted.

**DistanceMultOut:** Multiplier applied on distance used for both control points when the angle is unrestricted.

**DurationTrigger, DurationMult**: When duration between two notes exceeds DurationTrigger, both distance multipliers are multiplied by `DurationMult * (duration/DurationTrigger)`. Set DurationTrigger to `-1` to disable this feature.

**SkipStackAngles**: Do not use angles of stacked notes in calculation of control point angles

**StreamRestrict, StreamMult, StreamAngle**: When a stream is detected and StreamRestrict is `true`, the angle used for the control points is StreamAngle, and the distance multipliers become StreamMult.
