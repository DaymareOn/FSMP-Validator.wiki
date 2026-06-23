Springs are passive — they only react. A motor is an active little engine you can use to drive a bone, calm a stubborn wobble, or hold it in place. These are FSMP 2.x features.

# An engine, not a rubber band

A **motor** pushes a bone toward a target *speed* — useful for damping out oscillation by actively braking it. A **servo** goes further and drives the bone toward a target *position* and holds it there, like power steering returning to centre.

# Soft or rigid

A motor can be a rigid robot arm or a gentle assist. Two softness dials (CFM and ERP) decide how hard it insists on its target and how quickly it corrects error. Crank them for snappy and stiff; ease off for smooth and forgiving.

<details><summary>Exact terms</summary>

* `linearMotors` / `angularMotors` (default false): enable a motor per axis toward `linearTargetVelocity` / `angularTargetVelocity` (default 0).
* `linearServoMotors` / `angularServoMotors` (default false): the motor targets a *position* — current impl uses the equilibrium point. Requires the matching motors enabled.
* `linearMaxMotorForce` / `angularMaxMotorForce` (default (0,0,0) = effectively unlimited): force/torque ceiling per axis.
* `motorCFM` (default 0): softens the motor (allows slip; higher = softer). `motorERP` (default 0.9): fraction of position error corrected per step.
* Limit stops have their own `stopCFM` (0) / `stopERP` (0.2) — see [Limits](34-‐-Limits-and-soft-limits).
</details>

# When to reach for them

Use a motor to kill a jitter a spring can't settle; use a servo to gently return a bone to a set angle. If a plain spring already does the job, skip motors — they're an extra tool, not a default.

# See also

* [Springs](33-‐-Springs-stiffness-and-damping) — try this first.
* [Limits and soft limits](34-‐-Limits-and-soft-limits).
