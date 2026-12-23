# Motion design for brag-slim

Timing and easing adapted from [LottieFiles’ Motion Design skill](https://raw.githubusercontent.com/LottieFiles/motion-design-skill/main/skills/motion-design/SKILL.md) (MIT license).

Use the accent durations in the promo brief for the move itself, not the time a viewer needs to read.
Choose an easing curve to match the landing:

- **Playful:** pass the target by 10–20%, then settle back once.
- **Premium:** use `cubic-bezier(0.4,0,0.2,1)` for a smooth start and stop.
- **Corporate:** use `cubic-bezier(0.2,0,0,1)` to bring UI elements to rest quickly.
- **Energetic:** start fast and brake sharply (exponential ease-out). Reserve the burst for the main accent.

Stagger related elements by offsetting their start times. On a chart, let viewers see the axes and units
before drawing the series. Once the line reaches its final value, highlight the point that supports the claim.
Keep text outside the camera transform. If the next accent interrupts reading, extend the hold, not the entrance.

GSAP, Remotion and Three.js are not part of `brag-slim`. Do not install them. Each requires a separate
owner decision. If complex scenes become hard to synchronise by hand, propose GSAP first for a pilot.
