This page of the wiki explains the script pick up controller. This script is attached to the player prefab. 

<img width="296" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/16270124-555d-4452-98fb-de33d592a7d3">

The Hold Area is a empty game object which is also attached to the PlayerHolder prefab. 

<img width="179" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/7ce6508d-03e5-406c-b4a4-658b5d38fc39">

This is what the pick up object will be attached/linked to when the player picks up the object of choice. This could be anything to a puzzle cube, to a chair as long as the object is within the player weight limit.

The pickup Range is simply as it states, it is the range the Hold Area game object has to be from the object to pick up the object. 

Pickup force is how fast the object will move towards the hold area game object when and/if the player uses the interaction button (E Key) on the object.

Player distance is how far the player has to be to the object they are trying to pick up.

minMassObject is how much mass the object has to have in order to be able to pick up the object of choice.

Of course you cannot pick up any object in the game as the game object needs to have a few things in order for the player to pick up the object. These things are the tag known as MoveableObject and a label which is called NoPlayerCollide. 

<img width="292" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/f5967532-6af6-4878-94ef-b125a915a57b">

NoPlayerCollide is a label which essentially allows the object to not collide with the player. This is needed as players can originally use the game object if it has the right tag, to fly if they press the interaction key in a fast pace. It also caused the game to break as the object could clip through the floor.

The mainGun game object is a game object which is attached to the script. This object will become visible depending on if the player picks or drops the object.

The player game object also needs to be linked to the script as it allows another script to be linked with the Pick Up Controller script. All the link does it allows if the player can still fire the gun when they pick up or drop a object.

This is the script

[Script File](https://github.com/Smash-Keyboard-Studios/Meltdown/blob/Staging/MeltdownUnity/Assets/Scripts/Player/Item%20Grab/PickupController.cs)

This video demonstrates how someone can use the script.
