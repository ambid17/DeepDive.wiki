# Game Design Document

## Map Generation
80% of tiles are dirt/rock/lava
map chunks are 64x64, and the map is only 1 chunk wide
we should only have 2 chunks loaded at any given time
the map is 10 chunks deep

### Mineral properties
depth: the chunks this material can be found in
quantity: the percentage likelihood it is found in a chunk
value: the dollar value for mining the mineral

### List of minerals
* dirt
depths: all
quantity: ~80%
value: 0

* rock
depths: 3-10
quantity: 0.1%-10%
value: depends whats inside ;)

* tin 
depths: chunk 1
quantity: 10%
value: 1

* copper
depths: 1, 2
quantity: 3%, 10%
value: 5

* bronze
depths: 2, 3, 4
quantity: 3%, 10%, 5%
value: 20

* iron
depths: 2, 3, 4, 5
quantity: 1%, 5%, 10%, 5%
value: 100

* platinum
depths: 4, 5, 6, 7
quantity: 1%, 5%, 10%, 5%
value: 500

* ruby (hidden in rocks)
depths: 3, 4, 5, 6, 7
quantity: 0.1%, 1%, 5%, 10%
value: 1500

* emerald (hidden in rocks)
depths: 3, 4, 5, 6, 7
quantity: 0.1%, 1%, 5%, 10%
value: 5000

* diamond (only found surrounded by lava)
depths: 6,7,8,9,10
quantity: 0.1%, 0.5%, 1%, 5%, 10%
value: 10,000

* fieleno
depths: 8, 9, 10
quantity: 0.1%, 1%, 5%,
value: 100,000

* lava
depths: 6,7,8,9,10
quantity: surrounding every diamond
value: 0

### Pit stops
These are duplicate stations to the main floor home base.
They have a candle charger and a store
Depths: End of every X chunks based on upgrades


### Center of the Earth
YOU WIN 

## Player Mechanics
When mining, the minerals are automatically sold

## Player Movement
Should feel like the player is on wheels while on the ground, and they can fly in any direction.

## Player stats
* Money
* Hp
* Upgrade status
* Map completion
* Stats for each type of mineral mined
* Record path

### Upgrades
* Drill (mining speed). Each drill upgrade is useful for 1 chunk. The drill for chunk 2 allows rocks in chunk 1 to be mined
* Hull (damage mitigation). hp: 100/250/1000/10000. damaging effects: hit by a rock, drill through lava
* Light size (how much it reveals) radius: 1/2/4/8/whole screen
* Light battery (how long the battery lasts). duration: 1 minute/2/5/30/infinite... a solar panel charges battery when returning to the surface
* Mini map (degree of clarity) shows depth/ points to most valuable resource in 10 tiles/ allows zooming/ high fidelity
* Full map that shows your path


## Ideas
Difficulty:
easy- see above
medium- adds in the need for gas and to upgrade it
hard- everything damages more, use gas faster, have to upgrade move speed, no mini-map/depth finder

Speed running:
time to kill the boss
