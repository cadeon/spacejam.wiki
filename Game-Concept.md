This is a 2D, “top-down” satellite traffic game. Interface looks something like the below, without all the labels. Entire game is played on one very basic screen, and it is multiplayer (likely via network).

Each player represents a fictional ‘company’ which places satellites in orbit around a planet. Each company’s satellites have different attributes, creating differences in play style. Goal is to become the only company remaining with satellites in orbit.

![](https://hub.liquidgenius.io/file/file/download?guid=f78ab0c0-269a-4343-bcb6-ffd70a4177d4)

## Basic gameplay:
Players place satellites by ‘click and drag’ of the mouse (or touch screen, whatever). The initial click places the satellite, the drag creates a direction and speed velocity vector. Players need to experiment to figure out what direction and velocity is needed for the kinds of orbits they are looking for.

Every time a player places a satellite, the player’s stock of fuel is reduced by the fuel required to accelerate the satellite in the vector used. Different satellite tiers have different masses, so fuel use is higher for higher tier satellites.

The player cannot place a satellite with a velocity that requires more fuel than they have available. Fuel regenerates over time, and this time of generation is one of the factors that can differ between the company the player has chosen to play as. Corporate descriptions, backstories, and differentiators are discussed separately in requirements.

## Multiplayer:
This was originally envisioned as a 4 player game with AI players, but it could also be a massively multiplayer persistent environment browser game with all the players. As players drop out, their satellites will eventually de-orbit and they will be out of the game.

## Winning:
Monopolize space. Knock other players out of the game and be the sole surviving satellite launching company. Players are knocked out when they have zero satellites in orbit (after they launch the first one).

In the massively multiplayer version, there is no winner. Even after the game is down to one player, a new player can show up and start playing.

## Score:
A player’s score is whatever the number of satellites that player has in orbit at the moment. Higher is better.

## Collisions and debris:
Space is hard, and most orbits are elliptical, so it’s entirely likely that collisions will occur. When they do occur, the two satellites that collided are turned into multiple pieces of debris. These pieces no longer count as an orbiting, functional satellite, so player scores are reduced accordingly.

Collisions are more likely thanks to this being a 2D game.

## Debris:
Debris orbits normally and can collide with other debris (maybe? maybe not?) and satellites, destroying more satellites and causing more debris. This is known as Kessler Syndrome.

Requirement: Debris disappears after it collides with something. use case: collision happens, debris gets created, debris causes another collision and disappears, but new debris is created on the new collision. We don’t need complete chaos, so it has to be somewhat self-cleaning.

When a new debris gets created, it’s assigned a mass somewhere between 0.1 and 0.7. This mass will affect it’s orbital behavior.

## Orbital Decay:
Atmospheric drag extends out from the planet in all directions, and is more intense closer to the planet and less intense further away. Debris and Satellites are slowed by atmospheric drag and therefore orbits get closer and closer to the planet over time. Affects of atmospheric drag is also a potential corporation differentiator.

Once a satellite or debris has gotten “close enough” to the planet, it burns up and is removed from the screen.

## Satellite progression:

There are three types of satellites. A normal satellite, one with a self-defense cannon that fires projectiles (just debris entities) at other satellites and debris, and one with a debris and other satellite vaporizing laser. At the beginning of the game only the basic satellite is available, but based on how many satellites are in orbit (total) the other tiers open up to all players at the same time. The cannon and vaporization satellites have heavier masses (basic: 1, cannon: 2, vapor: 3), and therefore require more fuel to launch.

Cannon firing causes an adjustment to the firing satellite’s orbit because F=ma. All debris fired by the cannon is mass of 0.1. There is no satellite “ammo count” for the cannon or the vaporization laser.

The cannon and vaporization satellites target and fire at debris and other satellites autonomously, with no player interaction. This keeps the player focus on putting the satellites into good, specific orbits so they can fire on the opponents, instead of trying to manually target and getting frustrated when targeting is difficult and stuff misses.

Amount of debris fired, accuracy, width of vaporization beam, time between shots, etc, are all potential differentiators between companies.

## Typical game progression:
Lots of normal satellites get launched, probably a few collisions, maybe some debris cascades. All players are still in.

One player starts launching projectile firing satellites. Projectiles get fired, satellites get destroyed, and lots of debris and cascading occurs. This may knock one or two players completely out of the game.

Remaining 2-3 players progress back to projectile and “vaporization” satellite tiers, and fight it out battle royal style.

In the massively multiplayer approach, it’s likely one player will end up with a space monopoly. However, if that player leaves the game, eventually their satellites will de-orbit. Also, new players can join and challenge the incumbent, typically with all tiers of satellites already open as those tiers are based on total number currently orbiting.

# Not doing:

This game does not do-

n-body physics. Just because the satellites and debris have masses, does not mean they generate their own gravity. Those calculations are ridiculous. Mass is only used for determining orbit characteristics around the planet.