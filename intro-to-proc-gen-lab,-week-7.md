### you will be making something kind of like what Vlambeer did for "Nuclear Throne"... read this: http://www.vlambeer.com/2013/04/02/random-level-generation-in-wasteland-kings/

![](http://www.vlambeer.com/wp-content/uploads/2013/04/level3.gif)

***

# STEP 1) make a simple floor tile mesh "placeholder" in Maya

### Make a floor module (5x1x5 flat cube)
- place pivot in the center of the flat floor cube (hint: use Modify > Center Pivot)

# STEP 2) make modules into prefabs in Unity

Drag the floor object into a scene, then make it into a prefab by dragging it into the Project tab. The object names should now appear in blue in the Hierarchy tab. Prefabs are GameObjects that live outside of scenes. More info on Prefabs: http://docs.unity3d.com/Manual/Prefabs.html // short video tutorial: https://unity3d.com/learn/tutorials/modules/beginner/editor/prefabs-concept-usage

# STEP 3) make a new script called "Pathmaker.cs", and translate this pseudocode into C# code:

More info on "instantiate": http://docs.unity3d.com/Manual/InstantiatingPrefabs.html

<pre>
// put this on a small sphere, it will drop a "breadcrumb" trail of floor tiles
DECLARE CLASS MEMBER VARIABLES:
Declare a private integer called counter that starts at 0;
Declare a public Transform called floorPrefab, assign the prefab in inspector;
Declare a public Transform called pathmakerPrefab, assign the prefab in inspector; 
// you'll have to make a "pathmaker" prefab later

UPDATE:
If counter is less than 50, then:
    Generate a random number from 0.0f to 1.0f;
    If random number is less than 0.25f, then rotate 90 degrees;
    ... Else if number is 0.25f-0.5f, then rotate -90 degrees;
    ... Else if number is 0.99f-1.0f, then instantiate a pathmakerPrefab clone at current position;

    Instantiate a floorPrefab clone at current position;
    Move forward (in local space, relative to direction I'm facing) by 5 units;
    Increment counter;
Else:
    Destroy self;
</pre>

# STEP 4) test it, tune it
- put pathmaker.cs on a sphere, configure all the prefabs, and test it to make sure it works
- tweak all the probabilities that you want
- what % chance is there for a pathmaker to make a pathmaker? is that too high or too low?
- randomize 2 more variables in Pathmaker.cs, made do it in "Start()" ?

# STEP 5) art pass, usability pass
- move the game camera to a position high in the world, and then point it down, so we can see your world
- CHANGE THE DEFAULT UNITY COLORS
- add more detail to your original floorTile model in Maya -- or, let it randomly pick one of 3 different floorTile models, etc.
- add a simple in-game restart button, let us press [R] to reload the scene and see a new level
- with UI Text, name your proc generation system ("AwesomeGen", "RobertGen", etc.) and display text that tells us we can press [R]