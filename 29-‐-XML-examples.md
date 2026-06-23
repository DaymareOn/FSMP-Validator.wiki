Copy-paste snippets for the things you'll set up most often. Each goes **inside** your `<system>` element — see [Writing the XML — a worked example](26-‐-Writing-the-XML-a-worked-example) for the full file and the validation header, and the linked runtime pages for what each setting means. The numbers here are illustrative, not tuned.

Quick syntax reminder: single values are element text (`<stiffness>40</stiffness>`), vectors use `x`/`y`/`z` attributes (`<angularStiffness x="40" y="40" z="40"/>`), and all angles are in **radians**.

# A spring (jiggle)

```xml
<generic-constraint bodyA="NPC Spine1 [Spn1]" bodyB="MyCape01">
  <angularStiffness x="40" y="40" z="40"/>
  <angularDamping x="0.2" y="0.2" z="0.2"/>
  <angularLowerLimit x="-0.5" y="-0.5" z="-0.5"/>
  <angularUpperLimit x="0.5" y="0.5" z="0.5"/>
</generic-constraint>
```

Springs `MyCape01` back toward its rest orientation, free to swing about ±0.5 rad per axis. → [Springs](33-‐-Springs-stiffness-and-damping), [Limits and soft limits](34-‐-Limits-and-soft-limits).

# A swing-and-twist limit (ConeTwist)

```xml
<conetwist-constraint bodyA="NPC Spine1 [Spn1]" bodyB="MyTail01">
  <swingSpan1>0.6</swingSpan1>
  <swingSpan2>0.4</swingSpan2>
  <twistSpan>0.2</twistSpan>
  <limitSoftness>0.9</limitSoftness>
  <biasFactor>0.3</biasFactor>
  <relaxationFactor>1.0</relaxationFactor>
</conetwist-constraint>
```

Confines `MyTail01` to an oval cone (0.6 rad one way, 0.4 the other) with ±0.2 rad of twist around its own length, easing into the limits. A ConeTwist only *limits* motion — gravity and collisions still move the bone within the cone. The three spans also accept the aliases `coneLimit`/`planeLimit`/`twistLimit` and `limitZ`/`limitY`/`limitX`. → [Limits and soft limits](34-‐-Limits-and-soft-limits).

# A servo (drive a bone to a target angle)

```xml
<generic-constraint bodyA="NPC Spine1 [Spn1]" bodyB="MyArm01">
  <angularMotors>true</angularMotors>
  <angularServoMotors>true</angularServoMotors>
  <angularEquilibrium x="0" y="0" z="0"/>
  <angularMaxMotorForce x="50" y="50" z="50"/>
  <motorERP>0.9</motorERP>
  <motorCFM>0</motorCFM>
</generic-constraint>
```

Actively drives `MyArm01` toward a target orientation — the `angularEquilibrium` — and holds it there, like power steering returning to centre. A servo needs **both** `angularMotors` and `angularServoMotors` turned on; the servo target is the equilibrium point. `angularMaxMotorForce` caps the torque, and `motorERP` / `motorCFM` set how hard it insists. → [Motors and servos](35-‐-Motors-and-servos).

# A distance leash (StiffSpring)

```xml
<stiffspring-constraint bodyA="NPC Spine2 [Spn2]" bodyB="MyPendant01">
  <stiffness>40</stiffness>
  <damping>0.5</damping>
  <minDistanceFactor>1</minDistanceFactor>
  <maxDistanceFactor>1</maxDistanceFactor>
  <equilibrium>0.5</equilibrium>
</stiffspring-constraint>
```

Keeps `MyPendant01` a preferred distance from its anchor, springing back if pushed nearer or further — a soft leash that doesn't care about angle. → [Springs — stiffness and damping](33-‐-Springs-stiffness-and-damping).
