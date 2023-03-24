an explanation of how each game object works conceptually
--------------------------------------------------------

[a video explaining most of it](https://www.youtube.com/watch?v=m5heoHE0sDU)

in this page i will describe game objects and what they do or supposed todo:

### player:

the player is the main interaction object,its the players ship,hud,camera everything related to what the player can do.

it can move around, the camra follows the 3d modal, there might be a couple of cameras or views,like cockpit view.

it handales the players input, the damage the player ship takes (and loss condition if the players ship is destroyed).

the player will have a main weapon usually a laser, its endless thers no ammo, but there will be a limit like stop shooting after the weapon heats, oterwise the only thing limiting the player is the fire rate.

secondary fire has ammo and can run out, can be re loaded using a drone from a nearby big ship. secondary weapons are things like homing rockets,dumb fire rockets, anti big ship bomb (medium and large for bombers) bombers can carry more bombs, interceptors and scouts carry less. maybe there will be spacial weapons like ones that disable shields for other fighter disable weapons (for a short time),emp etc etc.

there will be different ships the player can control, like fighters,bombers, interceptors scouts, fighter/bomber and any variation each has  advantges and disadvantages, for speed armor weapon lodaout etc etc.

### ai fighters:

these are small ships controlled by the computers they do in functionality the same as player. in the case of weapons ships etc.

the only difference is that they are ai controlled.

here the basic ai for movement is get close to the player if too close move to random position around the player. for shooting it creates a bullet that aims to tha player plus its volocity (to simulate target tracking).

maybe in the future, i will also use secondary weapons.

move differently,in formation, or defend target (by staying close and attacking whoever attacks it), maybe avoidance tactics if its shields are down, maybe it will aim less well to simulate bad pilots (like miss on purpose, maybe one ship will give orders on which target to attack (determined by thier objective or attack the biggest threat etc).

there are many possibilities for enemy/ally ai.

they can even use ww2 tactics like one enemy will be bait and its wingmen will attack its attacker while his bussy.

### weapon:

a general class/object ment to handle everything related to weapon logic.

from fire rate management to aiming at target to ammo management to bullet types/secondary weapons spawn (like rockets).

### bullet:

usually, dumb fire laser, move in the angle its set, if hit another area call its take damage function (if any).

can be used for any scene with an area base node.

it has speed and a remove/life timer to remove the bullet after a while. also holds damage/damage type attributes so whatever it hits knows how much damage it deals and what type (damage type not implemented yet, maybe  some bullets damage shields better or do more damage to hull,or slower, faster, less or more powerful).

### big ship:

ai big/capital ships/warships. bigger and slower than fighters.

can take damage more than any fighter (at least 10 times more) fighters with basic lasers will take a lot of time to take them out.

they might be slower than fighters but they compensate by having a ton of turrets that will lay a ton of fire on any target, from small arms laser turrets to rockets to flack cannons to anti capital ships weapons.

they might hold squadrons of fighters/bombers waiting to join the fray.

one on one the bigger ship will win most of the time, but adding fighters and bombers smaller ships changes the equation, that's kind of the heart of the game.

i dont want the player to be able to destroy a big ship on a minute or easily like some games do, but a skilled player can disable a big ships turrets and systems (and other fighters) to allow bombers or other big ships to finish the job.

a big ship also takes damage differently, it dosnt have shields, each turret has its own hp and can be replaced/fixed over time. a big ship also have systems, like the weapon system,and engines, command etc.

a ship that loses weapon systems cant shot or can barely fire any of its weapons.

without engine system, the ship cant move or "jump".

command deck can also be targeted, without it the ship will barely function.

systems can be fixed in time.

also when a big ship takes hull damage (heavy hull damage) crew members might die, once it loses enough crew members it will barely function.

without enough crew engines and weapon system, a ship is disabled.

catastrophic damage might destroy a ship. a ship might surrender thus making it a none threat.

### turret:

a weapon platform, can be placed on big ships (or anything) its a modular objects.

lets say you want a big ship with 20 laser turrets and  5 missile turrets, you go to that big ship scene and drag and drop turret scenes under its hardpoints node.

you can place them as you want anywhere and in any number without writing a line of code.

most of it is already implemented.

the turret script has a weapon object to handle weapon logic/functionalities, so that it can use any weapon implemented.

it also handles taking damage and with a raycast makes sure it dosnt accidentally aims an the ships hull.

### missile:

works on the same concept as bullet, i wanted to make a homing misslie/rocket object, it works ok.

a rocket usually moves faster then any ship so it cant be evaded.

it might have hp and get destroyed by point defense/flack.

alternatively a defense aginst a rocket can be flares,either shot automatically by the ai/player, or manually by the player once he gets a beep telling him his locked on.

same logic can be used for bombs etc.

smart or dumb fire is its two modes, its good for most secondary weapons.

### mission manager and other manager objects:

on the same principle as turret and other ships, it can be dragged and dropped to a mission/level scene and handle mission objectives logic.

simple stuff like destroying certain targets,survive etc.

there shod be a cinematic object that manages all cinematic triggers of the mission. lets say order the players gets once he does somthing or reaches a location in the level.

i dont have it all sorted out yet but thats the big concept to make it as easy and modular to use (im more of a gameplay programmer or database management gui stuff, i usually dont care for level missions or spacial effects).

for now the logic for destroying targets and defend targets is implemented (by me).

### gui indecators radar and hud etc:

for now if a small ship is off screen it will have an indicator telling where it is generally.

a targeting aid is also needed so the player can target small targets at a distance, i kinda have an idea of how to code this (havent found any example code of how to do this online).

the radar can be a 2d scene that shows a top view of the battlefield, the global position of objects will be converted in perspective to the radar size, the z of the object converted to y (as we dont car for the hight position of the object only for its genral position on the 2d map).

a mini 3d radar can also be implemented.

i have a 3d pointer that points to the current player target, i will add the ability to target closest target, an abilety to switch to next previous target on the list. or target by priority.

player health shield,ammo and speed, shod also be displayed. maybe enemy stats too.

### friendly orders:

i want the player have the ability to give orders to fighters under his command,orders like: attack target,cover,me,retreat, change formation etc.