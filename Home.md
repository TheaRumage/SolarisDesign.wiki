Welcome to the SolarisDesign wiki!
#**Objective**#
To protect and grow your planet into the ultimate solar entity. Each game play includes defending the planet from incoming astroids and spaceships, and allowing certain elements into the planet. Players can choose their planet from a set list, and unlock new planets with high scores. Each planet has three lives for a game play, before in explodes. Each extra moon gained gives a multiplayer to an overall score for a period of time. High scores are collected.  

#**Gameplay Mechanics**#
The planet pulls in different objects with the speed matching its size. As the circumference of the plant and surrounding moons gets bigger, the attraction grows. When the planet reaches two thirds of the screen, the screen enlarges shrinking the planet and company, while keeping the same sped up gravitational pull. Objects like astroids and astronauts should be flicked away with a finger. Spaceships should be guided into gravitation pull with a finger and are later pushed away after one rotation.  
Power ups occur with gained points. After 100 points, users can use a power up. Coin collection is random but in general smaller tasks and object give smaller coin values. There are also random gems that float by. Gems allow for the user to immediately use their power up, unlock new planets, and destroy an incoming space ship.   
#**Level Design**#
Each game play has basic elements, which slowly become harder and harder. 
#**Technical** 
##Controls 
Touch, flick, and drag elements. Push button for power up. 
##Scenes#
##Classes/CCBs#
#**MVP Milestones**#
### Level Design


Levels should be focused around a single puzzle that either introduces a new mechanic, tests the players recall of an old mechanic, or combines mechanics to create a more challenging experience.

Since the controls rely on swipes and not a joystick like normal platformers, levels should be laid out horizontally. Levels should not force a player to backtrack. It is best to design levels so the player can flow through them without having to repeatedly stop.


## Technical
### Scenes
* Main Menu (needs continue button to avoid level select when possible)
* Level Select
* Gameplay

### Controls/Input
* Swipe based controls
  * Swipe left/right to move left/right
  * Swipe up to jump
  * Tap to cancel movement
  * When near ladder, swipe up/down to climb
  * Tap and hold to rewind time

### Classes/CCBs
* Scenes
  * Main Menu
  * Level Select
  * Gameplay
* Nodes/Sprites
  * Entity (abstract superclass)
    * Player
    * Enemy
  * WorldObject (abstract superclass)
    * Bacon
    * Keys
    * Gates


## MVP Milestones
### Week 1 (7/7 - 7/11/2014)
* Implement platformer physics
  * Add gravity to all entities/objects
  * Entity movement
    * Jump
    * Climbing
    * Resolve player/enemy death
* Control scheme for player

### Week 2 (7/14 - 7/18/2014) - _finishing a playable build_
* Implement keys and gates
* Rewind implementation -- get started on this ASAP!!
  * Start implementing objects immune to rewind

### Week 3 (7/21 - 7/25/2014)
* Finish and polish rewind implementation
* Level design -- playtest often!!
* Save user data -- how many bacon collected in each level

### Week 4 (7/28 - 8/1/2014) - _finishing core gameplay_
* Refine levels -- playtest even more often!!
* Refine control scheme

### Week 5 (8/4 - 8/8/2014)
* Level select scene
* Determine what other polish is needed

### Week 6 (8/11 - 8/15/2014) - _finishing the polish_
* Work on rewinding particle effects
* Integrate analytics
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible