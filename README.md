# 9th Grade Ball Drop

An interactive simulation for 9th-grade physical science that shows how **air resistance** affects balls of different sizes and masses as they fall.

## How to use it

Open `index.html` in any web browser. You don't need to install anything.

1. Pick up to 4 balls (bowling ball, basketball, soccer ball, baseball, tennis ball, golf ball, ping-pong ball, marble or beach ball).
2. Set the drop height (5 to 200 m).
3. Choose the air: sea level, Denver, Mount Everest, or a vacuum (no air).
4. Press **Drop!**

## What students see

- **The drop:** the balls fall side by side, with red arrows for weight and blue arrows for air drag. Faded "ghost" balls show where each ball would be with no air.
- **Speed vs. time graph:** each ball's speed curve flattens out when it reaches **terminal velocity**. A dashed gray line shows free fall with no air.
- **Live data table:** mass, diameter, current speed, drag as a percent of weight, terminal speed, and landing time.

## The physics

- Weight: `W = m·g`
- Air drag: `F = ½·ρ·Cd·A·v²`
- Terminal velocity (where drag equals weight): `vt = √(2mg / (ρ·Cd·A))`

Ball masses and diameters are approximate real-world values. The drag coefficient is about 0.47 for a smooth sphere.
