# Introduction

This page is supposed to provide a quick overview of the system. Relax, don't think of something complicated when you read "architecture" or "mechanism".

# What will you get when you read this page
A brief overview about the building blocks of the application, how they fit together, what patterns or mechanisms are used. So long story short, you'll be introduced to the basic ideas about what drives the system.

# What you won't get
Implementation details, because that can change (quickly).

# Building blocks
The basic idea is using something like an Entity System. [It's](http://entity-systems.wikidot.com/) a good starting point.

## Actors
Our entities are Actors. Actors have a set of "attributes" called Components. These building blocks supposed to store only data. Components of a player can be for example position,speed,hp,collision, ... so (very) roughly saying all the factors that describe the state of a player.

## Systems
What we have so far is data only. Actors are processed by Systems. Every system has its own purpose and usually systems are well separated. For example there is a system for collision calculation,audio event playing,calculating healing,calculating new position (=movement),message sending,game mode handling, ... .
The different systems just iterate over the actors and do their job. They may apply some filtering for the actors for example no healing calculation is needed for actors (e.g. players) that are dead at the moment. In some cases systems can be specialized further to implement some more detailed/specialized stuff. In this case subsystems can be defined which are called by their "parent" (or controlling) system. For example there can be different kinds of collisions: wall collision, shot collision, ... . These specific collision functionalities are implemented in subsystems and called by the collision system. So subsystems can implement some specialized behaviors or some preprocessing/prefiltering for optimization purposes.

Systems are executed in a well defined fixed order, in the order they are declared and created.

One central piece of the application is the Engine. Engine contains the systems and in every update cycle it just asks the systems to do their job a.k.a. call their own updates.

So basically something like this drives the system (it is not correct, but you get the basic idea):

`while (true) Engine.update()`

where Engine.update() is something like this

 `for ( system : allTheSystems )`

     `for ( actor : allTheActors )`

         ` system.update(actor)`
## Scene
?

# Client - Server system
The basic idea is to let the server do the logic and send updates to the clients. 
Some of the actions are not necessary to be calculated or updated in every update cycle, so there are "event-driven" updates. Imagine something like a gunshot. It probably happens a lot, but not nearly in every update cycle (which is 60 times / second at the moment), so in such cases the client sends a message to the server with the details of the event, the server does the update and broadcasts the result.