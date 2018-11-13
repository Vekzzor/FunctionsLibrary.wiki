# MathFunc
A collection of math functions.
## Lerps
### Lerp
Linear Interpolation: return a point on the line between two points based on the percentage specified.
### SLerp
Spherical Linear Interpolation: return a point on a circle between two points based on the percentage specified.
Expensive but precise and has a constant velocity on the circle.
### NLerp
Normalized Linear Interpolation: Like spherical linear interpolation except it does not move at a constant velocity on the edge of the circle. However, it is cheaper to use.
