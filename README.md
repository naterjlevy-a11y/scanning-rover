# Scanning Rover

An obstacle-avoiding rover that takes three readings before it commits to a heading.

A servo pans an ultrasonic rangefinder **left → centre → right**, records the
distance at each heading, then drives toward whichever has the most clearance.

## Bill of materials

| | |
| --- | --- |
| MCU | Arduino UNO |
| Rangefinder | HC-SR04 ultrasonic, in a hand-cut cardboard housing |
| Pan | SG90 micro servo |
| Motor driver | L298N — `IN1`–`IN4` for direction, `ENA`/`ENB` for speed |
| Drive | 2× TT gearmotor, differential |
| Chassis | LEGO Technic |
| Power | Battery pack, chassis-mounted |

## Control loop

```
scan:
  servo → left    read distance
  servo → centre  read distance
  servo → right   read distance
decide:
  pick the heading with the most clearance
act:
  turn, then push forward briefly
  unless the action was REVERSE — see below
```

## Two decisions worth explaining

**Steering is differential PWM, not a tank-turn.**
The first version pivoted by stopping one wheel, and kept clipping obstacles with
its back corner mid-turn. Driving both wheels at different speeds makes it arc
instead, which sweeps the tail clear:

```cpp
digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);
analogWrite(ENA, 200);  analogWrite(ENB, 75);   // <- the asymmetry is the steering
```

**Reverse is the only branch with no forward push after it.**

```cpp
} else {
  // BLOCKED: REVERSE
  analogWrite(ENA, 150); analogWrite(ENB, 150);
  delay(1000);
  // Notice: NO forward push here. If it reverses, it stops and re-scans.
}
```

Every other branch pushes forward once it has acted. Reverse deliberately does
not, so the rover never backs blindly into a second obstacle it hasn't measured.

## Telemetry

Captured from a live run over the serial monitor:

```
Left:    68
Center:  44
Right:   36
Action:  Turn Left
Pushing Forward...
Scanning...
```

## Status

Built April 2026. This repository documents the build — the sketch was written
on a separate machine and is being recovered.

MIT
