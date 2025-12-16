Interactive Bézier Curve with Physics
Bézier Curve Math
The curve is implemented using a cubic Bézier equation with four control points:
B(t)=(1−t)3P0+3(1−t)2tP1+3(1−t)t2P2+t3P3B(t) = (1 - t)^3 P_0 + 3(1 - t)^2 t P_1 + 3(1 - t)t^2 P_2 + t^3 P_3B(t)=(1−t)3P0+3(1−t)2tP1+3(1−t)t2P2+t3P3 
The curve is sampled for values of t from 0 to 1 using small increments to render a smooth path.
 
Tangent Computation
Tangent vectors are computed using the derivative of the cubic Bézier curve:
B′(t)=3(1−t)2(P1−P0)+6(1−t)t(P2−P1)+3t2(P3−P2)B'(t) = 3(1 - t)^2(P_1 - P_0) + 6(1 - t)t(P_2 - P_1) + 3t^2(P_3 - P_2)B′(t)=3(1−t)2(P1−P0)+6(1−t)t(P2−P1)+3t2(P3−P2) 
The tangents are normalized and visualized as short line segments at intervals along the curve.
 
Physics Model
The two middle control points are animated using a spring–damping model to achieve smooth, rope-like motion:
a=−k(position−target)−d⋅velocitya = -k (position - target) - d \cdot velocitya=−k(position−target)−d⋅velocity 
Velocity and position are updated every frame, preventing sudden jumps and creating natural movement.
 
Design Choices
•	Endpoints are fixed to anchor the curve
•	Middle control points follow user input using physics
•	Mouse input is used for real-time interaction
•	All math and physics logic is implemented manually
•	Rendering is performed at ~60 FPS using requestAnimationFrame
 
✔ No external libraries or built-in Bézier APIs were used.
