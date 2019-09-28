# Orbital Entity

This is a generic class that represents anything in orbit, in our game that’s any of three types of satellite from any company, and debris objects. These objects share a ton of properties, so we use the common class and then extend this class to make a specific instance.

We could use this base class to add other orbital objects later, like moons, comets, space stations or ships, etc. But that’s all Jetsons stuff. For now it’s just satellites and debris. The below are common attributes, specific attributes will be on separate pages.

This is all very naive and is likely better handled using native game engine stuff. It’s just an attempt to get concepts down.

## Attributes

### mass <float>
Mass impacts fuel needed to place a satellite in orbit and impacts the orbit behavior over time due to inertia (I think). Mass for satellites can be modified based on company attributes (Moon Bunny has lighter mass, Lima has heavier).


### currentPosition <x,y>
Where the entity is on screen

### currentAltitude <float?>
Distance from the planet’s position. Will be used to determine aero drag and therefor orbital decay.

### currentVelocity <speed, direction>
This will be a constantly changing speed and direction. Type is probably a separate velocity object or something.

### Cd (coefficient of drag) <float>
There is atmosphere around the planet, and depending on the nature of the satellite or debris, the entity will be slowed more or less by the atmosphere. Company selected can put a modifier on satellite Cd (EUP satellites have lower Cd).

As the entity orbits, we’ll need to slow it’s velocity due to interaction with the atmosphere. The density of the atmosphere will change by altitude over the planet. A detail description of aero drag is here: https://www.grc.nasa.gov/WWW/K-12/airplane/drageq.html

For us, we can simplify to something like

D = Cd * <current atmosphere density> * <current entity velocity>^2

Result will be removed from the currentVelocity<speed> and therefore decay the orbit some.

We’ll probably have to play with this to work out typical values. Like mass, higher tier satellites should have higher Cd’s, and debris should have random (but generally lower) Cd’s.

## Functions

What can all orbital entities do?

### launchFuelNeeded(requestedVelocity) - returns <float> for fuel needed
When a player places a satellite in orbit, we need to make sure they have enough fuel to do so. This returns the fuel required to accelerate the orbital entity (typically satellite) to the requested velocity.

This is a F=ma thing. we have “m”, the satellite’s mass. For “a”, which is acceleration, we can determine it using the target velocity (length of the vector) and a constant for how fast we want it to get up to speed (1 second?). That will give us “F”, which is force, in Newtons. That can directly be our player’s “Fuel” to consume.

Heavier satellites will naturally use more fuel to get up to the same speed as lighter ones. That’s the behavior we want.

### placeInOrbit(position, velocityVector)
Places the entity at the initial position, and accelerates it along the velocity vector to the target speed/direction. Then it’s just in orbit, and we update it’s position and render it until it’s destroyed.

### updatePostion()
Using current position, velocity (direction and speed), acceleration due to gravity (a constant acceleration vector pointed at the planet), and acceleration due to drag (calculated using air density, Cd, velocity), a new position is determined.

### destroy()
Implemented separately in debris and satellite classes.

Gets rid of the entity due to burning up, vaporization, or a debris entity colliding with something (debris hits something once then goes away).

### collide()
Implemented separately in debris and satellite classes. Debris destroys, satellites create some amount of debris entities and destroy. Company affiliation may change this behavior, e.g. Lima satellites have a chance of not destroying.