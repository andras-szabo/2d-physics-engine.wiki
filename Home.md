# What is this?
This is a brief exploration of how a 2D physics engine can be implemented. I wrote it mostly for myself, as a rubber ducking exercise; to make sure that I understand this enough to be able to explain it to others - on some level. As per the title of the repo, I almost always copied my physics homework from smarter classmates.

# Bird's eye view
Physics engines simulate how bodies and forces.
Specifically, I'll be writing about rigidbodies - as opposed to soft bodies -.
The official definition is that the distance between any two points of a rigidbody is constant, regardless of what forces are acting on the body. This is not true for soft bodies.

The simulation is typically implemented as an endless loop, where time is broken down into smaller intervals, and at the end of each interval we try to advance the simulation a bit. So this is very similar to how game loops work.
Physics simulations tend to use a fixed time step, to guarantee consistency and a determinism, as much as possible.
< pseudocode of simple update >

Bodies tend to be represented as objects with various properties, such as: position, linear velocity, mass, angular velocity, moment of inertia, and possibly the sum of forces and torques that act on the body in a given simulation frame.

Position and linear velocity are probably self-explanatory. One thing to note is that both of these are vectors.

Mass is the property of the object that represents how difficult it is to change the object's linear velocity. (f = ma, therefore: a = f / m) Often, bodies do not store the mass itself, but the inverse of the mass (1 / m), for two reasons. One is that we most often need to divide by the mass, but it's cheaper to do multiplication than addition. The other is that this is a convenient way to represent static objects: an inverse mass of 0 represents a body with infinite mass, and it's nice to be able to simulate that in games. So there's often the "if (inverseMass <= 0f)" check to early exit.

Angular velocity is, in 2D, a scalar, often in radians / second, which represents how quickly the body is spinning around its centre of mass.
(What's a centre of mass, you ask? It's the point that represents the "mean position", given the distribution of weight, within an object. Link to definition.
Moment of inertia (I) is the property of the object that resists angular (rotational motion). Similar to mass: the larger the moment of inertia, the more difficult it is to change the angular velocity of a body. (t = Iw, where t: torque, w: angular acceleration).

So with this, we have our rigidbody struct.
< code of rigidbody struct, yeah >

# Integration
# Impulses
# Mass & moment of inertia
# Gravity
# Collision detection
# Collision resolution with projection + impulses
# Constraints (introduction via ground constraint)
# Baumgarte stabilization
# Generalized velocity-based constraints; the Jacobian
# Collision handling with constraints
# Elasticity (restitution)
# Handling multiple collisions
# Friction as a constraint; the Jacobian as a matrix
# Solving a system of equations; the (projected) Gauss-Seidel algorithm
# Distance constraint
