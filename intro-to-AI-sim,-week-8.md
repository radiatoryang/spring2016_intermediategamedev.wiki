### summary:

Make an "AI simulation" tech demo, consisting of a Cat and a Mouse.
* If the Mouse sees the Cat, it will run away.
* If the Cat sees the Mouse, it will run toward the Mouse.
* If the Cat catches the Mouse, destroy the Mouse object.

# prototype - basic movement

Both the Cat and the Mouse will use the same basic movement script. Translate this pseudocode into C#:

<pre>
Movement.cs script:

FIXED UPDATE:
set rigidbody velocity equal to [current forward direction] * 10f + Physics.gravity
declare a var of type Ray, called "moveRay" that starts from [current position] and goes [current forward direction]
if Raycast with moveRay for 3 units is TRUE... (if there is an obstacle in front of us...)
     then randomly turn 90 degrees left or right (around Y axis)
</pre>

* Put the script on a SPHERE with a Rigidbody.
* Configure Rigidbody constraints (FREEZE X/Y/Z ROTATIONS!). Set rigidbody's Collision Detection to "Continuous Dynamic". Test with this script.
* Make a Physics Material with very low friction values, and set friction combine to "minimum", then assign the physics material to the sphere collider. This will help prevent it from getting stuck on walls.
* Make a simple maze using Unity cubes.
* If you are having a lot of problems with Spheres getting stuck on walls, and it's bothering you a lot, then try using Spherecast instead, which is like a "thick Raycast"... use Physics.Spherecast( Ray ray, float radius, float distance ) instead of Physics.Raycast()

***

# prototype - AI senses

1) Make two copies of the Sphere you prototyped... we are using it as a base for 2 different prefabs:
"Cat" and "Mouse"... Give the Cat a "Cat" tag, and give Mouse a "Mouse" tag.

2) Then translate this pseudocode into C#, prototype, and test.
* TIP: To calculate the angle between two directions, use Vector3.Angle() ... look it up

The MOUSE should have a "Movement.cs" script AND a "Mouse.cs" script on it!
* On your Mouse GameObject, MAKE SURE MOUSE.CS IS BELOW MOVEMENT.CS !!! (in Unity inspector, click on Mouse.cs gear icon, and click Move Down)
* ALSO, make sure you assign the Mouse.cs "cat" variable in the Unity inspector

<pre>
Mouse.cs script:

declare a public variable, of type Transform, called "cat"

FIXED UPDATE:
declare a var of type Vector3, called "directionToCat", set to a vector that goes from [current position] to [cat's current position]
if the angle between [current forward direction] vs. [directionToCat] is less than 180 degrees, then...
	declare a var of type Ray, called "mouseRay" that starts from [current position] and goes along [directionToCat]
	declare a var of type RaycastHit, called "mouseRayHitInfo"
	if raycast with mouseRay and mouseRayHitInfo for 100 units is TRUE, then... 
		if mouseRayHitInfo.collider.tag is exactly equal to the word "Cat"... (mouse sees cat!)
			add force on rigidbody, along [-directionToCat.normalized * 1000f] (run away!)
</pre>

The CAT should have a "Movement.cs" script AND a "Cat.cs" script on it!

<pre>
Cat.cs script:

declare a public variable, of type Transform, called "mouse"

FIXED UPDATE:
if mouse is equal to NULL
       then: return (note: "return;" will end the function early)

declare a var of type Vector3, called "directionToMouse", set to a vector that goes from [current position] to [mouse's current position]
if the angle between [current forward direction] vs. [directionToMouse] is less than 90 degrees, then...
	declare a var of type Ray, called "catRay" that starts from [current position] and goes along [directionToMouse]
	declare a var of type RaycastHit, called "catRayHitInfo"
	if raycast with catRay and catRayHitInfo for 100 units is TRUE...
		if catRayHitInfo.collider.tag is exactly equal to the word "Mouse"... (Cat sees the mouse!)
			if catRayHitInfo.distance is less than or equal to 5...
				then destroy the mouse gameObject (we caught the mouse!)
			else...
				add force on rigidbody, along [directionToMouse.normalized * 1000f] (chase it!)
</pre>

Configure, test, and tune in Unity. Make sure they're working.
You might have to make the maze simpler or more complex for your tests.

***

# tune it
- give the Mouse and Cat different basic movement speeds, but keep them using the same Movement.cs script! DO NOT make copies like "MouseMovement.cs" etc. that is exactly the opposite of what we're trying to learn to do... (HINT: public variables?...)
- tune the Cat and Mouse vision cones... what variable controls how widely they can see? which values feel good to you?
- give the Cat and/or Mouse an additional distance check, so that they only react if their line-of-sight raycast distance was within __ units
		
***
		
# personalize it / art pass it
- move the Main Camera into a top-down view so we can get a good view of the action
- in Maya, model and paint a "CAT" and a "MOUSE"... be creative!!!! for example, the CAT can be a DONALD TRUMP and the MOUSE can be TRUMP'S DAD'S MONEY, etc. (TIP: parent your Maya model to your Cat or Mouse object, then just hide the Sphere Mesh Renderer!)
- add a Restart button with a UI Button element, that the player can click to restart the whole thing (if you need to refresh how to use UI Buttons, see https://www.youtube.com/watch?v=J5ZNuM6K27E ) ... REMEMBER that Unity Editor is crashing when you Destroy the mouse and it will PAUSE on error, if you want to disable this go to the Console tab and click "ERROR PAUSE" to disable it.
- add a cat sound for when it sees the mouse (find on FreeSound.org, generate with BFXR, or record on your own mic with Audacity) ... if it's not a cat, this doesn't not have to be a literal cat sound, etc.
- add a mouse sound for when it sees the cat
- add a sound for when the cat catches the mouse