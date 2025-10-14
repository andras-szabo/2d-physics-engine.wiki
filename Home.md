# What is this?
This is a brief exploration of how a 2D physics engine can be implemented. I wrote it mostly for myself, as a rubber ducking exercise; to make sure that I understand this enough to be able to explain it to others - on some level. As per the title of the repo, I almost always copied my physics homework from smarter classmates.

# Bird's eye view
Physics engines simulate how bodies and forces.
Specifically, I'll be writing about rigidbodies - as opposed to soft bodies -.
The official definition is that the distance between any two points of a rigidbody is constant, regardless of what forces are acting on the body. This is not true for soft bodies.

The simulation is typically implemented as an endless loop, where time is broken down into smaller intervals, and at the end of each interval we try to advance the simulation a bit. So this is very similar to how game loops work.
Physics simulations tend to use a fixed time step, to guarantee consistency and a determinism (as much as this is possible).

Bodies tend to be represented as objects with various properties, such as: **position**, **linear velocity**, **mass**, **angular velocity**, **moment of inertia**, and possibly the **sum of forces and torques** that act on the body in a given simulation step.

**Position** and **linear velocity** are probably self-explanatory. One thing to note is that both of these are vectors.

**Mass** is the property of the object that represents how difficult it is to change the object's linear velocity. (Expressed as [Newton's second law of motion](https://en.wikipedia.org/wiki/Newton's_laws_of_motion): at a given moment of time, the net force acting on a body equals its acceleration, multiplied by its mass. In other words: f = ma, therefore a = f / m.) Often, physics engines do not store the mass itself as a property, but the inverse of the mass (1 / m), for two reasons.

One is that we most often need to divide by the mass, but it's cheaper to do multiplication than addition. The other is that this is a convenient way to represent static objects: an inverse mass of 0 represents a body with infinite mass, and it's nice to be able to simulate that in games. So there's often the "if (inverseMass <= 0f)" check to early exit.

**Angular velocity** is, in 2D, a scalar, often in radians / second, which represents how quickly the body is spinning around its [centre of mass](https://en.wikipedia.org/wiki/Center_of_mass). (What's a centre of mass, you ask? It's the point that represents the "mean position", given the distribution of weight, within an object.)

**Moment of inertia (I)** is the property of the object that resists angular (rotational motion). Similar to mass: the larger the moment of inertia, the more difficult it is to change the angular velocity of a body. ([torque = moment of inertia * angular acceleration](https://en.wikipedia.org/wiki/Moment_of_inertia)) Similar to mass, physics engines often store the inverse of moment of inertia, as this makes the repeated execution of certain operations somewhat faster.

So at the heart of the physics body simulation, we can have a struct representing a body, such as:

<img width="587" height="434" alt="rigidbody" src="https://github.com/user-attachments/assets/aacb2b74-141b-4f7b-8ad0-51753dbe90c4" />

Of course the information above can only represent bodies in abstraction, without an actual shape and dimensions. Really the main purpose of the code above is to just illustrate some core idea; and, via the screenshot, to break up the monotony of this text. So it goes.

# Integration

So we can now refine the bird's eye view model of the main loop:
   each simulation frame:
        - keep track of the forces and torque currently applied to bodies.
        - calculate the linear and angular velocity of bodies.
        - apply linear and angular velocities, to and modify bodies' position and rotation.

The fancy name for doing this "integration"; as in, we're dividing the continuous motion of object into discrete chunks, and integrate the motion within these chunks to simulate said continuous movement.

There are different ways of integration, and the choice between them matters.

In **explicit Euler** integration, we first update bodies' current position and rotation with the previous linear and angular velocity, and **then** we calculate the new linear and angular velocities. This type of integration is not used often, probably because it's not very accurate, and using it tends to lead to the system gaining energy over time.

**Semi-implicit Euler** integration swaps the order of calculations. In it, we _first_ update bodies' velocities, and _then_ we use the updated velocities to calculate the bodies' new position and rotation. So far as I can tell, this is by far the most popular integration method used in games. Using this update, we tend to lose energy over time; and we also lose accuracy - but for games, this tends to provide good enough results.

In **Verlet integration**, instead of keeping track of a bodies' velocity as a separate, independent value, in each step, we try to calculate velocities from the bodies' previously travelled distance. (If we know where the body is at the moment, and we also know where it had been in the step before, and we also know the time the previous step took, then we can calculate the effective velocity of the body.) This integration method may prove more stable than Euler integrations; it makes enforcing positional constraints easier; and, in theory, it gives you the option to integrate "backwards in time", which is not something you can do with Euler integration. So on paper, it's at least as good as Euler, and in some use cases arguably even better. But so far as I can tell, it's not used often; I think because physics engines often use velocity-based approaches to resolve collisions and to apply constraints to bodies. This makes using Verlet integration in these scenarios trickier.

**[Leapfrog integration](https://en.wikipedia.org/wiki/Leapfrog_integration)** refers to the idea that we update velocities and positions in an interlaced manner, at different points in time. It tends to produce more stable results than other integration methods.

In the accompanying project, check out PhdTestScene_Integration for an illustration of the differences between some integration methods.

# Momentum and impulse

**[Momentum](https://en.wikipedia.org/wiki/Momentum)** is a property of a body that at once describes its velocity and its mass; sometimes referred to as "mass in motion", and it is calculated by multiplying these to values together. It is officially denoted by "p", and so by definition:

p = m * v

Given the velocity part, we can see that this is a vector quantity. Momentum is useful concept - it will provide the key to solving some problems related to constraints later. It is also a concept that provides a way to understand impulses.

**Impulse** is a vector quantity that expresses the application of force over time - but an easier way to think about it is that it represents **an instantaneous change in momentum**. Impulses, scaled by a body's inverse mass, lead to an instantaneous change in velocity. They are often represented by the letter "j"; and thus:

J = dv * m, or:
dv = J / m.

It's a very useful concept, especially when we are simulating interactions between bodies. "Simulating interactions between bodies" typically means that we have discovered a situation where two bodies' relative position is incorrect: for instance, two bodies have penetrated one another; and we now have to repair that situation. In this example, to react to the fact that a collision has happened, to de-penetrate the bodies, and calculate their post-collision velocities.

Intuitively, it's simple to apply positional corrections: clearly, if we find that a ball has just collided with the ground, we can modify its position directly, in the simulation frame, such that we solve the de-penetration. Essentially, we move the body to where we expect it to be, given its rigidness.

< projection method to solve a penetration by positional correction >

But positional corrections like this often feel unnatural, and lead to a jitter. It's often better to simulate such corrections by not modifying positions directly, instead, modifying the participating objects' velocities - using impulses. We'll see this in practice later.

# Gravity

To start exploring the application and integration of forces, we can turn to gravity first. There's probably no physics engine that doesn't include the simulation of gravity, and not only because simulating gravity is one of simplest things in an engine. But gravity is also atypical (in fact, this is why its simulation is so easy).

Since Newton, we know that all objects attract one another, with a force that's proportional to their masses, and inversely proportional to the square of their distance - this is the force we tend to experience as gravity.

f = g * m1m2 / d^2
< gravitational force equation >

But when it comes to integrating this force, to calculate the acceleration, we have to divide by the mass: a = f/m. So the masses cancel themselves out, and we are left with constant acceleration due to gravity, regardless of the object's mass. Of course for accurate simulations, we also have to consider air resistance, and that muddles things up, but that's not gravity's problem (or contribution).
(See the famous experiments with a hammer and a feather on the surface of the moon.)

The bottom line is that we can just apply some constant acceleration along some vector... aaand we have gravity!

<img width="700" height="449" alt="screenshot_gravity" src="https://github.com/user-attachments/assets/5d3c76ff-7a5b-4429-a690-532756e36c66" />

But this is a bit underwhelming, as we have no collision detection yet, so let's move on to that.

# Collision detection

There are basically two ways in which we can check if a collision has happened between two rigidbodies in the simulation: discrete, and continuous. In the former, we check the current state of the simulation - as it is in the current frame -, and see where collisions occurred by checking which bodies overlap. This is relatively simple, and the standard way of doing things. However it has the problem of tunnelling. Because the simulation is broken down into discrete steps, bodies teleport from one position to the other, and if they are moving fast enough, there's a chance they can "tunnel" through thin objects, such as walls.

< tunnelling problem >

One way to fix that is continuous collision detection, where consider the whole trajectory that the bodies are taking in a simulation step. Unfortunately this brings with itself a whole suite of additional problems. One of these is that for this to be truly accurate, we have to consider not only the changing position of the body, but also its changing rotation as it's moving. Another is that truly continuous collision detection requires resolving collisions in order, because an earlier collision may invalidate a later one.

< problems w continuous CD >

I won't cover continuous collision detection more in depth here. In fact, I also won't cover discrete collision detection very deeply, because I don't think it's the most interesting part. But: basically we need to know which bodies are overlapping one another. The naive approach is to check every body against every other body; this can be optimized e.g. by doing approximative, quick checks first, eliminating those bodies that for certain cannot overlap, and the doing narrower and narrower phases, which gradually get more and more expensive.

< broad phase -> mid phase -> narrow phase >

The discussion of various (collision detection methods)[https://en.wikipedia.org/wiki/Collision_detection] could (and actually does) fill an army of entire textbooks. In the PhD project, I wanted to focus on constraint resolution, so I skipped implementing any kind of broadphase test; and for box-vs-box collisions, I used the "Separting Axis Theorem" algorithm. (Put simply: project each point of both potentially colliding polygon into various axes, which are defined by the polygons' edge normals. If there is such a projection that the projected points don't overlap, then the two polygons are not overlapping, either. (Assuming that both polygons are convex, i.e. "you can't hide in them".))

One noteworthy aspect of collision detection is that it has a chance of being highly parallelizable, as we are only reading rigidbodies, not actually modifying them.

In any case- at the end of the collision detection phase, we have a list of structs representing collisions, usually: referencing the participating bodies, containing the point of collision, the collision normal, and collision tangent. Then we can go about resolving them.

# Collision resolution with projection + impulses

One way of resolving collisions is to iterate through them, apply a corrective impulse (see!, impulse!, I told you it was going to be useful) to both participating bodies, and - potentially - also apply an immediate positional correction, to never allow bodies actually overlapping, even for a single frame.

(In the following discussion, "collisions" are represented by "contact" structs. I think "contact" is a better term, because "collision" seems to refer to something that happens at a specific point in time, whereas "contact" is something that can be maintained over time. Or in other words, "contact" is a result of a "collision". In any case, these terms are used almost interchangeably in the discussion below.)

Well then, how to calculate the corrective impulse?

As stated earlier, "impulse" is a vector quantity, one that represents a change in momentum. As such, it has both a direction and a magnitude. The direction of the impulse is yielded by the collision's normal vector. The collision normal vector, in turn, is a unit vector that is perpendicular to the surface (edge) that was collided with.

For convenience and consistency, physics engines often conceptualize the normal vector such that, with bodies "a" and "b" colliding, it always points from "a" to "b". This means, intuitively, that the collision is resolved by applying an impulse to body "a" that has the _inverse_ direction, and to body "b" that has the same direction as the collision normal.

So far as the collision-resolving impulse's magnitude is concerned, the thing that will help to figure it out is the principle of conservation of momentum. What this means is that if we have perfectly elastic collisions, then the total momentum of a system is not going to change in the course of a collision. No energy will be lost (or converted to something else like heat). Since momentum is the product of mass and velocity; and since masses are not expected to change in the collision, it follows that the participating bodies velocities have to change (which is just what we'd expect); but also, that the impulse to resolve collisions is the function of the bodies initial velocities - or rather, their initial velocities **along the collision normal**.

This is also something that intuitively seems to be easy to see: the larger the initial momentum of the two participating bodies, the larger the reaction we expect.

In any case, we can start by calculating the participating bodies' relative velocity:

vRel = vA0 - vB0,

where vA0 and vB0 represent the velocities of the bodies before the collision occurred; and, in line with the conservation of momentum described above, we expect the bodies to have some vA1 and vB1 velocities after the collision, such that:

Ja = ma * vA1 - ma * vA0, and
Jb = mb * vB1 - mb * vB0,

where Ja represents the impulse (= change in momentum) for the body A, and Jb represents the impulse for the body B. We know that the the magnitude of these impulses is the same (Newton's 3rd law of motion!), and we also know their directions: the impulse applied to body A has the inverse direction of the collision normal, whereas the impulse applied to body B has the same direction as the collision normal. For the purposes of this step, this means that we can express Jb in terms of Ja (Jb = -Ja).

So we can express post collision-velocities like so:

vA1 = vA0 + (Ja / ma), and
vB1 = vB0 + (-Ja / mb).

Subtracting these from one another yields:

(vA1 - vB1) = (vA0 - vB0) + (Ja / ma + Ja / mb).

Extracting "Ja":

(vA1 - vB1) = (vA0 - vB0) + Ja (1 / ma + 1 / mb), which means that
Ja = (vA1 - vB1) - (vA0 - vB0) / (1 / ma + 1 / mb), or:
Ja = (vRel1 - vRel0) / (1 / ma + 1 / mb).

This is looking promising, especially considering the fact that we can express vRel1 in terms of vRel0, in a way that it also considers the elasticity of collisions. Specifically, in a perfectly elastic collision, we would expect that

vRel1 = -vRel0,

i.e. post-collision velocities are completely reversed. (Silly example: say we have a stationary wall, and a ball approaching it at the velocity of (0, -10) units / second. After a perfectly elastic collision, we would expect the ball's post-collision velocity to be (0, 10) units / second.) Physics engines usually account for the less-than-perfect elasticity of collisions by applying a factor "e" (=elasticity) to the post-collision velocity. Elasticity tends to be between 0 (perfectly inelastic collisions) and 1. It's expected to represent the combined elasticity of "a" and "b", most often the smaller of the two values is used. (e = min(eA, eB))

vRel1 = -vRel0 * e.

Thus, substituting this in the previous equation, we get:

Ja = -vRel0 * e - vRel0 / (1 / ma + 1 / mb), or, more simply:
Ja = vRel0(-e - 1) / (1 / ma + 1 / mb), or
Ja = -vRel0(e + 1) / (1 / ma + 1 / mb), or
Ja = -(1 + e) * vRel0 / (1 / ma + 1 / mb).

And in this equation, we already know everything, so we can simply solve for J.

At the moment, we are not accounting for angular velocities, but this is a good start; and we can start observing the effect of different elasticities.

< T B C >


- direction: will go along the collision normal (this way and that).
- magnitude:
    = we have the conservation of momentum, that tells us that the impulse is a function of the initial velocities (masses won't change).
    = specifically, the difference in initial velocities _along the collision normal_. 
        => vRel = vA - vB.
    = elasticity: bounciness of collision. perfectly elastic collision: post-collision relative velocity along the normal is the complete reverse of the pre-collision velocity.
        => v'Rel = -e * vRel

    => on the other hand, we also know that: Jn = ma * v1a - ma * v0a, and -Jn = mb * v1b - mb * v0b
    => v1a = v0a + J / ma, and v1b = v0b - J / mb
    => so then, v'RelN = (v1a - v1b), and so
    => v'RelN = (v0a - v0b) + (J/ma + J/mb),
    => v'RelN = vRelN + (JN/ma + JN/mb)
      ====> and now we consider elasticity:
                 => v'RelN = -e * vRelN ====>
                    -e * vRelN = vRelN + (JN / ma + JN / mb)
        => then J = -(1 + e) * vRelN / ((1 / ma) + (1 / mb))

< show code for this, show different elasticities >

# Angular impulse, and friction

The method described above doesn't take angular velocity into consideration, that's not correct. To do that, we have to have a way to find the velocity of a given point on the body; and to apply impulses in such a way that they account for changes in angular velocity too.

Velocity at point on body: linear velocity (of the body itself), plus velocity of the point on its own, relative to the body's centre of mass.

< figure >

In 2D, we can do it like this. Angular velocity, measured in radians / sec, is conceptualized as a vector that's perpendicular to the 2D plane we're working on, and it has the size w. To translate this into linear velocity at a given point on the body, we can take the cross product of that vector w, and the vector pointing from centre of mass (around which the body is rotating) to the point. So the linear velocity contribution of the body's rotation is going to be a tangent vector:

v = w x r; so the velocity at the point of collision is v = vLinear + (w x r).

And, going back to the idea that impulse yields a change in velocity. Given some impulse J, applied at point p, the change it will lead to is:

(r x J)/I.     So this is equivalent to (J / m), in the linear part.

In other words, opposing the effect of the impulse will be the "rotational mass", or its moment of inertia.

So then:
va = vLinearA + (w x ra),
vb = vLinearB + (w x rb)

v' = v - J / ma, similarly:
w' = w - (r x J) / I

And so, v'Total = (v - J/m) + (w - (r x J)/I) x r

so from this through some clever maths (read more here), we can arrive at:

     J = -(1 + e) * vRel.N / (foo.N), where foo is a formula that considers both masses and moments of inertia:
     foo = ((1 / ma + 1 / mb).n + ((ra x N)/Ia) x ra) + ((rb x n)/Ib) x rb)).n       // Pikuma, "Angular Collision Resolution", video nr. 3.

In a world full of circle shapes, it's hard to appreciate the effect of angular impulses along the collision normal. That's because in circle v circle collisions, the collision normal will always point to the centre of the colliding bodies. This means that the collision normal will always be parallel to the vector that's pointing from the centre of the object to the point of contact; which means that the cross product is expected to yield 0 => in other words, there will be no contribution to angular velocity. It's as if there was no friction between the colliding bodies.

One often used way to fix this is to implement friction as an impulse along the collision tangent vector. The calculation of the impulse is conceptually the same as that of the impulse along the normal: it is calculated using the relative velocity of bodies (along the collision tangent vector), and their masses and moments of inertia. One extra factor, though is that the resulting impulse is multiplied by some factor that's supposed to represent the friction coefficient of the bodies involved.

This is a bit of a simplification to how friction is supposed to work in real life; i.e. there's no distinction between static and dynamic friction. But it seems to work well enough.

<code for this>

This works well if we're dealing with just 2 objects involved in the collision, but if we try to apply it to a bunch of bodies together, it tends to yield jitter. (You solve one collision, great; but now you've broken another one.)

< jitter >

Impulses are still the way to go - in general -, but in popular physics engines, the positional correction is not applied exactly like this; and in fact, handling collisions is handled as one of the many specific cases of resolving constraints.

# Constraints (introduction via ground constraint)

A constraint is the expression of a rule that limits the ways in which a body can move and/or rotate. Constraints are typically formulated in terms of an "error function:" a function that, given some bodies' current position, velocity, or rotation, yields a value that describes how well the body is violating (or not) the constraint.

It's perhaps easiest to explain using a concrete example: the ground constraint. Previously, we simulated a ball falling towards the ground; now we'd like to define some function that describes how far above the ground a body is. Given this error / constraint function (historically labelled "C"), we can define the constraint as C >= 0; so, as long as the you are actually above the ground, we're cool.

Assuming that the ground level is at 0, and the position of the body is represented by (x, y) coordinates, we can see that C = y.

The error function, and the constraint, is expressed in the position domain. But physics engines typically work with constraints in the velocity domain, from the working assumption that solving problems in the velocity domain yields a smoother resolution than doing it in the position domain. In other words, physics engines typically try not to modify bodies' positions directly - so far as this is possible. Direct positional changes can lead to jitter, and difficulties in trying to satisfy multiple constraints at the same time. Instead, we tend to adjust the rate of change of the position; or: the first derivative of the position; or, yes, the velocity.

So to move into the velocity domain, we can take the first time derivative of the positional constraint.

[Keretes]
If you also copied your homework from others, you might need this refresher as I did. A derivative describes the rate of change of a function, in response to the changing of some other variable (such as time). The first time derivative of position is velocity - or, intuitively, the thing that velocity describes is exactly how the position changes over time.

As the derivative describes the rate of change, the derivative of constants is 0. So we can see that:

dC = vy.

Satisfying the constraint means C >= 0. So to make sure the constraint is not violated - in the velocity domain - we must set vy to 0.

< video of ball falling into the ground and stopping >

Setting vy to 0 will evidently stop the body from falling, but how does this account for the positional error that we picked up, because the ball having moved into the ground over the time period of one frame?

It does not. But we can take the positional error, and feed it back to the constraint function. This is called the Baumgarte stabilization.

# Baumgarte stabilization

This is a way to account for already accumulated positional errors, when changing a body's velocity to satisfy a constraints. In practice this means applying a slight boost to the velocity change, to make sure that over time, the positional error dissipates.

Expressed with symbols, this means that C' = v + b, where b = beta * C / DeltaT, where beta is (0, 1), and C is the positional error.

There are calculations to find an ideal beta, but I won't go into that.

< video w/ fix >

The ground constraint is a simple example of velocity-based constraints.

# Generalized velocity-based constraints; the Jacobian

Steps for defining a generic velocity-based constraint can be summed up like this:
* state the problem in the position domain,
* move it into the velocity domain by taking the first time derivative of the positional constraint,
* consider Baumgarte stabilization to account for positional error.

For reasons that will become apparent a bit later, it's convenient to formulate velocity based constraints in the following manner:
C = Jv + b,

so, the constraint function in the velocity domain is given by the velocities of the bodies involved, multiplied by some factor, and augmented by the Baumgarte stabilization. Or, to break it down a bit further, and in reverse order:

* b is the Baumgarte stabilization term,
* v is a vector which contains velocities of the bodies involved, usually broken down such that each element in the vector represents a particular component of velocity: e.g. [v1x v1y w1, v2x, v2y, w2].
* J is a matrix that contains factors that describe how specific velocity components contribute to the constraint function. It's J for "Jacobian" (Wikipedia link). The generic definition is that given a function with multiple inputs, the Jacobian matrix describes how the output changes, in response to specific changes in the inputs.

In other words: J defines a constraint, in terms of the velocities of the bodies involved. For different constraints, J is going to contain different values.

In case of the ground constraint above - assuming a horizontal ground level at y == 0 -, the Jacobian can be simply written as [0, 1, 0], in other words: the horizontal and angular velocity components of the body do not contribute to the constraint function; rather, it is fully defined by the vertical velocity.

< doing the Jv part: [0 1 0] * [vx vy w] ===> vy >

One important thing to realize about the Jacobian is that it is - d'uh - a matrix; meaning that it can have multiple rows, describing multiple constraints at the same time; which is useful, because this means that it provides us with a way to solve multiple constraints at the same time, i.e. to find velocities for bodies that satisfy multiple constraints at the same time.

For reasons that I tried and genuinely failed to understand, it's worth noting that rows of the Jacobian can also be thought of as vectors that provide you with the direction of the impulse that is to be applied to make sure that constraints are not violated.

# Collision handling with constraints

We can resolve collisions by setting up non-penetration constraints for each pair of colliding objects. As we'd like to treat this is a velocity based constraint, the first step is to establish what the Jacobian would look like for this constraint.

< figure >

We have the interpenetrating A and B bodies. To find the Jacobian, we can write the constraint function - which measures the separation of bodies - in the position domain. ((pb - pa).n >= 0) Then we can take its first time derivative, essentially saying: velocity at point A, velocity at point B. From this, we get the Jacobian of [-nx; -ny; -raXn; nx, ny, rbXn].

So now we have Jv + b = 0, so how do we actually solve this?

First, we can express impulse as M(V2 - V1). This should not come as a surprise- this is literally the definition of impulse, as discussed earlier: m * dv = J, and dv = v2 - v1.

Now, for convenience, because the impulse is a vector quantity, so it's something with a magnitude and a direction, we can write it as: L*lambda, where "L" is the direction, and lambda is a magnitude.

(This has to do with historic reasons, and you can read more about it here.)

The interesting thing is that L, or the direction of the impulse, can actually be represented by the Jacobian - or rather, its transpose. I fully admit I don't understand the exact reasoning why, but I think it has to do with finding what's the most energy efficient way to satisfy a constraint. (In this particular case: the jacobian tells us that the error depends on the components of the velocities of the bodies that are parallel to the collision normal, and so it intuitively seems to make sense that it is in the same direction (parallel to the normal) that we should apply the impulse; because the non-parallel components of the impulse just don't matter. But read more up on this here.)

So, we have:

JV + b = 0, and
M(V2 - V1) = L * lambda, and
L = Jt.

... and from this, we can arrive at:

Lambda = -(JV1 + b) / (J M- Jt).

(How exactly? Well:
First, we express V2 as: V1 + (impulse / M), which is V1 + (Jt*lambda/M).
Then, the division by mass can also be expressed as multiplication by the inverse mass matrix, and so: V2 = V1 + Jt * lambda * M-.
Then, plugging this (post-collision) velocity back to JV + b = 0, we get:
J(V1 + Jt * lambda * M-) + b = 0.
Nice, let's do the multiplication:
JV1 + J * Jt * lambda * M- + b = 0                  // then move terms to the right:
J * Jt * lambda * M- = -JV1 - b                     // then simplify the right
J * Jt * lambda * M- = -(JV1 + b)                   // then divide such that lambda stays on the left:
lambda = -(JV1 + b) / (J * M- * Jt)

So once we have lambda, we can apply it in the appropriate directions, and, mira, we have implemented the non-penetration constraint! But at the moment this doesn't account for elasticity:

< video >

It just makes sure that the bodies are not interpenetrating. How awesome!

# Elasticity (restitution)

There are different ways we can introduce elasticity into this.
One is to increase the bias term. As we discussed earlier, the role of the bias term is to boost the impulse applied, to make sure that positional errors are corrected over time. A further increase in the bias terms will lead to a larger impulse, and so the bodies will bounce away from one another:

b = (beta / deltaT) * c + e(Dot(vRel, normal));

Where vRel includes both linear and angular velocities; but unbound angular velocities (as they _are_ unbound now) can cause things to go haywire, so careful.

Another way to solve this is to apply elasticity as a separate step in the engine's loop, after the non-penetration constraints are resolved, as an additional impulse; and only in the frame where the collision occurred first, and only if there was a large enough pre-collision velocity (to avoid small jitter), and the restitution is actually > 0.

Basically the idea is:

if the desired post-impact speed along the normal is: Vn_target = -e * vi, where vi = incoming relative velocity along the normal.
To achieve a desired velocity, we must apply an impulse that accounts for the body's mass and moment of inertia. Or, put it another way:
dv = impulse / m, or
dv = impulse * m-.

Therefore,
impulse = dv / m-.

In this case, dv =(vRelTarget - vRelActual).
vRelTarget = -e *vRelN. It's "negative e", because this step takes place _after_ the collision resolution, where we expect that the colliding bodies now have flipped their velocities along the collision normal.

vRelActual is the new relative velocity along the collision normal. Given all of these things, we can now calculate it all:

bouncinessImpulse = (vRelTarget - vRelActual) / (a.inverseMass + b.inverseMass + a.inverseMomentOfInertia * (raXn^2) + b.inverseMomentOfInertia * (rbXn^2); Note that this is literally the same thing as calculated when applying impulse in the impulse method of collision resolution.

< video of this as well >

# Handling multiple collisions

So we can see that there's a bit of jitter with these methods, when there are many collisions, especially if they are ongoing.
One source of this jitter is that we're solving the things one by one, and solving a later one might break an earlier one.
One solution can be to take multiple iterations, but in each iteration, do not fully solve, only to some extent. Would that actually help tho? I think it actually might, because in each iteration we calculate new velocities, and velocities play an important role in the calculation of lambda.

Let's see if it actually improves friction.

# Friction as a constraint; the Jacobian as a matrix

-We can solve multiple constraints at the same time.
-To solve all of them would be prohibitively expensive, but maybe for 2, it makes sense.
-Such as: non-penetration + collision; several joint constraints on the same body.
-However: note that e.g. box2d doesn't do this; instead of GS, it applies sequential impulses for all, I think as a performance thing.
-But let's take a look anyway, because it explains how we can combine and solve constraints at the same time.

-So previously the jacobian was a vector, describing how velocities of the bodies involved affect the constraint function.
-To have the jacobian describe multiple constraints, turn it into a matrix, adding additional rows!, each row expressing the same property, with respect to a different constraint (again: how the constraint function changes, in response to change in velocity).
-I find it helpful to think about it like this: the jacobian is just a description of the constraints; intuitively, since all constraints are defined as a combination of velocities with "some factors", collecting them into a matrix is just a neat way to describe all of them in one go.

-OK, so we have a jacobian that's actually a matrix. What to do with that?
-We can think about it like this. For each constraint, we're looking for an impulse to make sure that that constraint is not violated. Each impulse is a combination of a direction and a magnitude. The direction is just the transpose of the (appropriate row of the) jacobian; you can think about this as the "constraint axis", the axis along which the constraint is expressed. The magnitude, what we referred to before as "lambda", is provided by solving some equation that considers the bodies relative velocities, masses, and moments of inertia.
-The key insight is that lambda _can be a vector_ as well, not just a scalar. In fact, you can think of it as a column vector, with as many elements as there are rows in the jacobian matrix. So then, combining rows of the jacobian with rows of the lambda yields the impulse to apply.

< illustration >

OK, but how do we actually solve this?
If we look at the equation:
lambda = -(Jv + b)/(J M- Jt), let's look at the terms:

lambda is a vector; J is a matrix; v is a vector, M- is a matrix, and Jt is also a matrix, how does this make sense?

Well, if we re-arrange the equation, we can also write it as:
(J M- Jt) * lambda = -(Jv + b)

...which can be understood as: given some matrix "A" (in this case: J * M- * Jt), and a vector "b" (in this case: -(Jv + b), we're looking for some vector "x", such that A * x = b. So: with what vector x do we have to multiply A, such that it yields b?

This is fortunate, because there are actually numerical methods to solve this kind of systems of equations.

# Solving a system of equations; the (projected) Gauss-Seidel algorithm

This is one such method, to solve problems whereby A * x = b, and we know "A" and "b", but not "x".
This is an iterative method, which is built around the idea of: let's make educated guesses, and keep refining them, until some solution emerges. The way it works is this.
-Say we have a bunch of linear equations, such as:
3x + 2y = 8
x + 4y = 11    or something.
-Let's say we represent the coefficient of x and y as a matrix, where each row corresponds to one equation:
[3 2]
[1 4]
                                                                         [ 8  ]
And let's represent the results of the equations as a vector as well:    [ 11 ]
                             [ x ]
So now if we have a vector   [ y ],

we can see that we can write the same system of equations as A * x = b.
-What the Gauss-Seidel method does is this:
    - let's start with a guess at each of the unknowns; if we have no better idea, then let's assume that each is 0.
    - then, solve each equation for 1 variable, using the most recent values of the other variables.
    - repeat until values converge.

So, in the above example:
-- start with x = 0, y = 0.
First iteration:
-- from equation 1: x = (8 - 2 * 0) / 3 = 2.67
-- from equation 2: y = (11 - 2.67) / 4 = 2.08

Second iteration:
-- from equation 1: x = (8 - 2.208) / 3 = 1.28
-- from equation 2: y = (11 - 1.28) / 4 = 2.43

Third iteration:
-- from equation 1: x = (8 - 2.43) / 3 = 1.05
-- from equation 2: y = (11 - 1.05) / 4 = 2.49

And thus the solution converges towards x = 1, and y = 2.5 (the exact solution).
The solution doesn't always converge; but in the particular case of physics engines, the inputs tend to be such that it does. This is start to get into territories at maths that are definitely above me.

The bottom line is that with this method, we have a way to calculate (or "calculate", if you consider this guesswork) a set of lambdas, which, when applied together, yield an impulse that satisfies all the constraints.

This is the important bit: these impulses are calculated _together_, instead of in isolation to one another. In other words, when doing this, we are looking for a solution that will consider all relevant constraints at the same time.

Armed with this knowledge, we can now solve non-penetration and friction together.

Note that when using the Baumgarte stabilization term, it's important that this should only affect the non-penetration constraint, not the friction, otherwise friction will try to overcompensate and you'll get weird behaviour where bouncing balls will jump left and right, seemingly for no reason.

< video or something >

# Distance constraint

T B C

// Sources

Pikuma - course on 2D Physics Engine Programming: https://pikuma.com/courses/game-physics-engine-programming