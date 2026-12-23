# FindIt

An accessibility app that helps people with low vision find objects around them, using the phone's camera and audio cues.

Built in under 48 hours at **QuackHacks** — finished in the **top 5** and won the **Google track**.

**Project page:** https://zbrunner.github.io/findit/
**Demo video:** https://youtu.be/marzjoc075k

## How it works

1. A slower, more accurate vision model scans the scene and identifies the exact item the user asked for.
2. Once the user reaches for it, a faster model takes over and tracks the object's movement, because speed matters more than detail at that point.
3. Audio cues guide the user's hand to the object.

## My role

I did most of the technical work on the computer-vision side, including splitting detection between the two models and the hand-off between them.

## What I'd do differently

Plan for the real device from the start. A few parts broke when we moved from the simulator to a phone, so next time I'd settle the target hardware first and test on a phone early.
