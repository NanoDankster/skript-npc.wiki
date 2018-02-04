## Summary
  * [Events](#events)
  * [Conditions](#conditions)
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Events
 
### On Citizen Create
Called when a citizen is created.
 
```java
on citizen create:
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] (citizen|npc) create
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-citizen
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Citizen Despawn
Called when a citizen is despawned.
 
```java
on citizen despawn:
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] (citizen|npc) despawn
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-citizen
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>true</td>
</table>
 
---
 
### On Citizen Left Click
Called when a citizen is left clciked.
 
```java
on citizen leftclick:
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] (citizen|npc) left[ ]click
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-citizen
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>true</td>
</table>
 
---
 
### On Citizen Right Click
Called when a citizen is right clciked.
 
```java
on citizen rightclick:
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] (citizen|npc) right[ ]click
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-citizen
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>true</td>
</table>
 
---
 
### On Citizen Spawn
Called when a citizen is spawned.
 
```java
on citizen spawn:
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] (citizen|npc) spawn
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-citizen
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>true</td>
</table>

## Conditions
 
### Citizen Is Navigating
Checks if a citizen is navigating.
 
```java
if the last citizen is navigating:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] %citizen% (is (navigating|moving)|has [a] navigation)
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
</table>
 
---
 
### Citizen Is Paused
Checks if a citizen is paused.
 
```java
if the last citizen is paused:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] %citizen% is paused
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
</table>

## Effects
 
### Animate Citizen
Makes a citizen do the given animation.
 
```java
make the last citizen sneak
```
<details><summary>Syntaxes</summary><p>
 
```java
make %citizen% [do] [anim[ation]] %npcanimation%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
</table>
 
---
 
### Cancel Citizen Navigation
Cancels/Stops the navigation of a citizen.
 
```java
cancel navigation of the last citizen
```
<details><summary>Syntaxes</summary><p>
 
```java
(cancel|stop) navigation of %citizen%
(cancel|stop) %citizen%'s navigation
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
</table>
 
---
 
### Citizen Attack/Follow
Makes a citizen attack or follow an entity.
 
```java
make the last citizen follow player
make the last citizen attack player
```
<details><summary>Syntaxes</summary><p>
 
```java
make %citizen% (0¦attack|1¦follow) %livingentity%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
</table>
 
---
 
### Create Citizen
Creates a citizen with name, type and optional location.
 
```java
create npc named "Nano" with type player at player's location
```
<details><summary>Syntaxes</summary><p>
 
```java
create [a] (citizen|npc) [(named|with name)] %string% [and] [with] [entity] type %entitytype% [at %-location%]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
</table>
 
---
 
### Despawn Citizen
Despawns a spawned citizen.
 
```java
despawn the last created citizen
```
<details><summary>Syntaxes</summary><p>
 
```java
despawn %citizen%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
</table>
 
---
 
### Despawn Citizen
Despawns a spawned citizen.
 
```java
despawn the last created citizen
```
<details><summary>Syntaxes</summary><p>
 
```java
destroy %citizen%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
</table>
 
---
 
### Move Citizen
Makes a citizen move to a specific location with optional speed.
 
```java
make the last citizen move to player's location at speed 2
```
<details><summary>Syntaxes</summary><p>
 
```java
make %citizen% (go|move|travel) to [the] %location% [(at|with) speed %-number%]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
</table>
 
---
 
### Pause/Continue Citizen Navigation
Pauses/Continues the navigation of a citizen.
 
```java
pause navigation of the last citizen
```
<details><summary>Syntaxes</summary><p>
 
```java
(0¦pause|1¦continue) navigation of %citizen%
(0¦pause|1¦continue) %citizen%'s navigation
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
</table>
 
---
 
### Spawn Citizen
Spawns a citizen at specific location.
 
```java
spawn the last created citizen at player's location
```
<details><summary>Syntaxes</summary><p>
 
```java
spawn %citizen% at %location%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
</table>

## Expressions
 
### All Citizens
Returns all citizens.
 
```java
set {_x::*} to all created citizens
```
<details><summary>Syntaxes</summary><p>
 
```java
all [created] (citizen|npc)s
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>citizen</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Citizen Entity
Returns the entity of a citizen
 
```java
set {_x} to the npc entity of the last citizen
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (citizen|npc) entity of %citizen%
[the] %citizen%'s (citizen|npc) entity
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Entity</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>add, remove and remove all</td>
</table>
 
---
 
### Citizen ID
Returns the ID of a citizen.
 
```java
set {_x} to npc id of the last citizen
```
<details><summary>Syntaxes</summary><p>
 
```java
(citizen|npc) id of %citizen%
%citizen%'s (citizen|npc) id
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Number</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Citizen Name
Returns a citizen's name
 
```java
set {_x} to the npc name of the last citizen
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (citizen|npc) name of %citizen%
[the] %citizen%'s (citizen|npc) name
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Text</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>set</td>
</table>
 
---
 
### Citizen Skin
Returns a citizen's skin name
 
```java
set {_x} to the npc skin of last citizen
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (citizen|npc) skin [name] of %citizen%
[the] %citizen%'s (citizen|npc) skin [name]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Text</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>set, delete and reset</td>
</table>
 
---
 
### Citizen Vulnerability
Returns the vulnerability of a citizen.
 
```java
set {_x} to npc vulnerability of the last citizen
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (citizen|npc) vulnerability of %citizen%
[the] %citizen%'s (citizen|npc) vulnerability
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Boolean</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>set, delete and reset</td>
</table>
 
---
 
### Citizen from ID
Returns a citizen from its ID.
 
```java
set {_x} to the citizen from npc id 1
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (citizen|npc) from id[entifier] %number%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>citizen</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Entity Citizen
Returns the citizen of an entity.
 
```java
set {_x} to the citizen of target entity
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (citizen|npc) of %entity%
[the] %entity%'s (citizen|npc)
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>citizen</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Last Created Citizen
Returns the last created citizen.
 
```java
set {_x} to the last created citizen
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] last[ly] [created] (citizen|npc)
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>0.1</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>citizen</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>