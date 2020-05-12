# Flappy Bird Clone 
# Software development process
 
## What is Flappy Bird? 
Flappy bird is a desktop game in which a player controls a bird’s flight height to avoid columns. Pressing on the mouse multiple times allows the bird to fly higher, while letting go causes the bird to fly lower, until it touches the ground and die.  
## Audience 
* Children 
* Teens 
* Adults 
## Why developing a game? 
Playing games is a cross-generational thing, everybody plays, from children to seniors. One billion people play mobile and PC games globally. 
* Games are fun and source of positive emotions. 
Games help people tap into positive emotions, like curiosity, optimism, creativity.  These emotions stay up hours after people play. 
* Winning games make people (feel) heroic. 
Playing games bring people together, it is the competition among peers that adds adrenaline. After a success in a game, people are more likely to set an ambitious goal for themselves, even outside of gaming. Basically, games can turn players’ superpowers on.  
 
## Aim of the game 
The aim of Flappy Bird is to navigate the bird through the columns. The player scores one point for each set of  columns successfully passed. 

## Development setup 
 
### Installation: 
* Unity 5.5.0f3
* Git Bash
### Management Tools  
* Github 
* PivotalTracker 
* Lucidcharts 

## Game goals 
* Our version of Flappy bird has a ‘cartoon-style’ non-realistic 2D physics using Unity’s built in 2D Physics system. 
* Create performant endless style game by moving the world instead of the player 
* Optimizing the game by using object pooling to create the illusion of many objects, using only a few 

## Gameplay 
[[images/picture1.png]]
Flappy Bird is a side-scrolling Desktop game featuring 2D non-realistic physics style graphics. The objective is to direct a flying bird that moves continuously to the right, between sets of columns. If the player touches the columns, they lose. Restarting the game can be easily done by a simple click. The bird briefly flaps upward each time that the player clicks the mouse; if the mouse is not clicked, the bird falls because of gravity; each pair of columns that it navigates between earns the player a single point. 
The game has a linear pattern progress, as the columns always have the same gap between them and there is no end to the running track. 
 
## Player movement 
The game consists of 3 assets: 
* Bird- which is flapping as the player clicks on the mouse 
* Columns- as the bird goes to the right, new columns are spawned  
* Background- it moves from its position on the left, over to the right, as the bird is flapping, allowing the player to keep going 
 
 
## Score 
The score increases by one as the bird passes by a set of columns. Furthermore, the score is visible for the player  throughout the entire game. When the game is over, the score is reset to 0. 
 
## User stories

1. As a user, I want to play endlessly
2.  As a user, I want to be able to see a score at the end of the game
3.  As a user, I want to replay easily 
4.  As a user, I want a desktop game.
5.  As a user, I want the bird to have enough space to pass through the columns
6.  As a user, I want the bird to be positioned in the middle of the scene so that I can see the columns in due time.
7.  As a user, I want to see the bird flying when I click on the mouse.
8.  As a user, I want to see the bird falling down if I do not click on the mouse.


## Design
 
### Assets Used
### Fonts 
* LuckiestGuy.ttf (true type font type) 
### Sprites 
* BirdHero which has 3 states (Fig. 1) 
* ColumnSprite  
* GrassThinSprite 
* SkyTileSprite 

[[images/picture2.png]]
**Fig. 1**
 
 
## UML

### Bird state diagram

[[images/picture3.png]]

### Class diagram

[[images/picture4.png]]

## Scripting API:  
### Unity data structures used in this project:
**1. Rigidbody2D**
* class in UnityEngine
* Inherits from:Component
* Implemented in:UnityEngine.Physics2DModule
* Description: Rigidbody physics component for 2D sprites.
Adding a Rigidbody2D component to the Bird puts it under the control of the physics engine. By itself, this means that the sprite will be affected by gravity and can be controlled from scripts using forces. By adding the appropriate collider component, the sprite will also respond to collisions with other sprites. This behaviour comes entirely from Unity's physics system; very little code is required to get impressive and authentic physical behaviour and allows for "emergent" gameplay that was not explicitly coded into the game.

**Settings for the Bird using Rigidbody2D:**
* BodyType: Dynamic (The physical behaviour type of the Rigidbody2D)
* Material: None (Physics Material 2d)
* Simulated: true (Indicates whether the rigid body should be simulated or not by the physics system)
* UseAutoMass: false (Should the total rigid-body mass be automatically calculated from the [[Collider2D.density]] of attached colliders?)
* Mass: 1 (Mass of the Rigidbody)
* LinearDrag: 0 (Coefficient of linear drag)
* AngularDrag: 0.05 (Coefficient of angular drag)
* GravityScale: 1 (The degree to which this object is affected by gravity)
* CollisionDetection: Discrete (The method used by the physics engine to check if two objects have collided)
* SleepingMode: Start Awake (The sleep state that the bird will initially be in)
* Interpolate: None (Physics interpolation used between updates)

**2. Animator**
* class in UnityEngine
* Inherits from:Behaviour
* Implemented in:UnityEngine.AnimationModule
* Description:Interface to control the Mecanim animation system.

**3. SpriteRenderer**
* class in UnityEngine
* Inherits from:Renderer
* Implemented in:UnityEngine.CoreModule
* Description: Renders a Sprite for 2D graphics.
* The Sprite Renderer component renders the Bird and controls how it visually appears in the scene.When you create a Sprite (GameObject > 2D Object > Sprite), Unity automatically creates a GameObject with the Sprite Renderer component attached. 
[[images/picture5.png]]

**4. PolygonCollider2D**
* class in UnityEngine
* Inherits from: Collider2D
* Implemented in: UnityEngine.Physics2DModule
* Description: Collider for 2D physics representing an arbitrary polygon defined by its vertices.
[[images/picture6.png]]

**5. BoxCollider2D**
* class in UnityEngine
* Inherits from:Collider2D
* Implemented in:UnityEngine.Physics2DModule
* Description: Collider for 2D physics representing an axis-aligned rectangle.

**6. GameObject**
* class in UnityEngine
* Inherits from:Object
* Implemented in:UnityEngine.CoreModule
* Description: Base class for all entities in Unity Scenes.

**7. Vector2**
* struct in UnityEngine
* Implemented in:UnityEngine.CoreModule
* Description: Representation of 2D vectors and points.
* This structure is used in some places to represent 2D positions and vectors (e.g. texture coordinates in a Mesh or texture offsets in Material).

## Test Automation
Unity test runner:

## Bug reporting

## Design patterns

In our project we used a design pattern named **‘Object Pooling’**. The object pool design pattern creates a set of objects that may be **reused**. When a new object is needed, it is requested from the pool. If a previously prepared object is available it is returned immediately, avoiding the instantiation cost. If no objects are present in the pool, a new item is created and returned. When the object has been used and is no longer needed, it is returned to the pool, allowing it to be used again in the future without repeating the computationally expensive instantiation process. It is important to note that once an object has been used and returned, existing references will become invalid.

Object pools are primarily used for **performance**: in some circumstances, object pools significantly improve performance. Object pools complicate object lifetime, as objects obtained from and returned to a pool are not actually created or destroyed at this time, and thus require care in implementation. (Wikipedia)

We used an Object pool in our game in order to spawn a set of columns, and then reposition them once we needed new ones. Instead of spawning hundreds of columns, we spawned 5 columns and recycle them once they become invisible. We’ve done that by generating random positions along the y-axis, so that the columns have different ‘heights’, but the distance between 2 consecutive columns remains the same. When the number of columns is greater than the pool size, reset the currentColumn to zero (which means the columns is returned to the pool, allowing it to be used again in the future).

[[images/picture7.png]]
In this picture it is shown the scene (above), as the developer can see it, and the game (below), as it seen by the player. In the scene, the columns are spawned as a set of 5, at different positions on y-asix.   



 

