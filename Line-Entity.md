# Line Entity

| Table Of Content  |
| :-------------: |
| 1. [Syntax](#syntax)|
| 2. [Usage](#usage)|
| 3. [Headache section](#headache-section-aka-technical-stuff)|
| 4. [See Also](#see-also)|

## Syntax


``Spawn( Number of lines, Entity ID, Lenght of the line(s), n/a, n/a, n/a, facing identifier ); ``

| Example name  | In-Engine variable | Meaning  | Accepted values |
| ------------- |:-------------:     | :-----:  | --------------- |
| Number Of Lines| int entCount      |How many lines does spawn() create    | 1-1000 (techincally works with more[*] (#headache-section-aka-technical-stuff))|
| Entity ID     | int entId          |   Identifier for entity type, 1 for line    | 1 |
| Lenght Of Line(s)  | int entVar    |   How many pixels long will the line be    | 1-800    |
| n/a           | int r                  | n/a (color is random with this entity) | n/a|
| n/a           | int g                  | n/a (color is random with this entity)| n/a|
| n/a           | int b                  | n/a (color is random with this entity) | n/a|
| Facing Identifier| int f      | Which side will line lenght be added | 0: Up, 1: Right, 2: Down, 3:Left |

## Usage

Line entity is same as [line()](line()) but as it is spawned as entity, it has some extra features like collision with player, entity id and random spawn. At the moment (pre_alpha0.2) touching line entity's hitbox will result as "Game Over" message.

In testing I normally use about three lines so let pick it for ``ent Count``. Entity ID is static 1 becase changing this will spawn diffrent thing. Lenght can be everthing as long as it will not go over windows borders, let's pick 30. Color is randomized by ``Spawn()`` function, so we can leave next three variables 0. Last variable defines the facing of line, or techincally which side of starting point will the lenght ammount of pixels be added. I like when lines go to left so identifier will be 3. So we get following function call:

``Spawn( 3,1,30,0,0,0,3 );``

Result:

![example](http://puu.sh/nmjzY/70d7af875c.png)

## Headache Section (aka technical stuff)

*) You can teorically spawn as many as you want but ``entMem[]`` is only 1000 slots so over 1000 will never be saved anywhere=No more lines

Random spawn uses pseudoradom ``rand()`` function so first spawn location will allways be same becase pseudorandom clock will be read at same point allways. Adding random delay will change this, see time.h.

## See Also
- [Spawn()](Spawn())