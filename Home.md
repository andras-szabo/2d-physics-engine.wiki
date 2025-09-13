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

So we can now refine the bird's eye view model of the main loop:
   each simulation frame:
        - keep track of the forces and torque currently applied to bodies.
        - calculate the linear and angular velocity of bodies.
        - apply linear and angular velocities, to and modify bodies' position and rotation.

The fancy name for doing this "integration"; as in, we're dividing the continuous motion of object into discrete chunks, and integrate the motion within these chunks to simulate said continuous movement.
There are different ways of integration, and the choice between them matters.
Explicit Euler: first, update current position / rotation with previous linear / angular velocity, then update linear / angular velocity.
Semi-implicit Euler: first, update velocities, then update position / rotation.
Verlet: instead of keeping track of velocity as a separate value, each step calculate previous velocity from the position.
Midpoint: 
Runge-Kutta4:
There are others.
< gifs to show >

We'll stick to semi-implicit Euler because it tends to be good enough. I'm fond of Verlet, and in some cases it produces better results than Euler, but it gets a bit tricky when we get to impulses.

# Impulses

An impulse as an instantaneous change of velocity (linear or angular). You can think of it as a force (or torque) which just does not care about the mass (or moment of inertia) of the body.
It's a very useful concept, especially when we are simulating interactions between bodies. "Simulating interactions between bodies" typically means that we have discovered a situation where two bodies' relative position is incorrect: for instance, two bodies have penetrated one another; and we now have to repair that situation. In this example, to react to the fact that a collision has happened, to de-penetrate the bodies, and calculate their post-collision velocities.
Intuitively, it's simple to apply positional corrections: clearly, if we find that a ball has just collided with the ground, we can modify its position directly, in the simulation frame, such that we solve the de-penetration.

< projection method to solve a penetration by positional correction >

But positional corrections like this often feel unnatural, and lead to a jitter. It's often better to simulate such corrections by not modifying positions directly, instead, modifying the participating objects' velocities - using impulses. We'll see this in practice later.

# Gravity

We can apply the first force to our rigidbodies! This is going to be gravity.
So far as first forces go, this is atypical, but it's also very easy to implement.
Since Newton, we know that all objects attract one another, with a force that's proportional to their masses, and inversely proportional to the square of their distance.

< gravitational force equation >

But when it comes to integrating this force, to calculate the acceleration, we have to divide by the mass: a = f/m. So the masses cancel themselves out, and we are left with constant acceleration due to gravity, regardless of the object's mass. O/c we have to consider air resistance, and that muddles things up, but that's not gravity's problem (or contribution).
(See the famous experiments with a hammer and a feather on the surface of the moon.)

The bottom line is that we can just apply some constant acceleration along some vector... aaand we have gravity!
< code> and
< gif >.

But this is a bit underwhelming, as we have no collision detection yet, so let's move on to that.

(Interesting question: what happens if we model gravity such that it's always pointing to the centre of a thing, and we have no collision handling? Let's try that. Kis keretes.)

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
