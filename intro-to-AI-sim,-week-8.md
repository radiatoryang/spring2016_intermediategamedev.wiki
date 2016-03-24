### summary:

Make an "AI simulation" tech demo, consisting of a Cat and a Mouse.
* If the Mouse sees the Cat, it will run away.
* If the Cat sees the Mouse, it will run toward the Mouse.
* If the Cat catches the Mouse, destroy the Mouse object.

# prepare the scene

1. Make a simple maze using Unity cubes.
2. Make a Sphere, name it "Cat" with a tag of "Cat", add a Rigidbody and Freeze Constraints on all XYZ Rotations; set rigidbody's Collision Detection to "Continuous Dynamic"
3. Make a Cube, name it "Mouse" with a tag of "Mouse", add a Rigidbody and configure it the same way

***

# prototype basic movement

Both the Cat and the Mouse will use the same basic movement script. Translate this pseudocode into C#:

<pre>
// Movement.cs script:
FIXED UPDATE:
set rigidbody velocity equal to [current forward direction] * 10f + Physics.gravity
declare a var of type Ray, called "moveRay" that starts from [current position] and goes [current forward direction]
// a spherecast is like a thick raycast... google it!
if Physics.Spherecast with moveRay of radius 1 for distance 3 is TRUE... (if there is an obstacle in front of us...)
     then randomly turn 90 degrees left or right (around Y axis)
</pre>

***

# prototype - AI senses

both Cat and Mouse will have a basic Movement.cs script (above), but the Cat will have a Cat.cs and the Mouse will have a Mouse.cs... these scripts should go AFTER Movement.cs (to adjust order in the Inspector, click on the gear menu for the component, select Move Up or Move Down)

<pre>
Mouse.cs script:

declare a public variable, of type Transform, called "cat" (and assign this in the Inspector)

FIXED UPDATE:
declare a var of type Vector3, called "directionToCat", set to a vector that goes from [current position] to [cat's current position]
// to determine angle between two directions, google "Vector3.Angle"
if the angle between [current forward direction] vs. [directionToCat] is less than 180 degrees, then...
	declare a var of type Ray, called "mouseRay" that starts from [current position] and goes along [directionToCat]
	declare a var of type RaycastHit, called "mouseRayHitInfo"
	if raycast with mouseRay and mouseRayHitInfo for 100 units is TRUE, then... 
		if mouseRayHitInfo.collider.tag is exactly equal to the word "Cat"... (mouse sees cat!)
			add force on rigidbody, along [-directionToCat.normalized * 1000f] (run away!)
</pre>

<pre>
Cat.cs script:

declare a public variable, of type Transform, called "mouse" (and assign this in the Inspector)

FIXED UPDATE:
if mouse is equal to NULL
       then: return (note: "return;" will end the function early)

declare a var of type Vector3, called "directionToMouse", set to a vector that goes from [current position] to [mouse's current position]
// to determine angle between two directions, google "Vector3.Angle"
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
- give the Mouse and Cat different basic movement speeds, but DO NOT make copies like "MouseMovement.cs" (HINT: public variables?...)
- tune the Cat and Mouse vision cones... what variable controls how widely they can see? which values feel good to you?
- give the Cat and/or Mouse an additional distance check, so that they only react if their line-of-sight raycast distance was within __ units
		
***
		
# usability pass
- let us press [R] to restart the simulation, add UI Text label to tell user they can press [R]
- move the Main Camera into a top-down view so we can get a good view of the action
- change some default Unity colors, make sure cat and mouse are different colors

***

# art pass
- in Maya, model and paint a "CAT" and a "MOUSE"... be creative!!!! for example, the CAT can be a DONALD TRUMP and the MOUSE can be TRUMP'S DAD'S MONEY, etc. (TIP: parent your Maya model to your Cat or Mouse object, then just hide the Sphere Mesh Renderer!)
- add a cat sound for when it sees the mouse (find on FreeSound.org, generate with BFXR, or record on your own mic with Audacity) ... if it's not a cat, this doesn't not have to be a literal cat sound, etc.
- add a mouse sound for when it sees the cat
- add a sound for when the cat catches the mouse
