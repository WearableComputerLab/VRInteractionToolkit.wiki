**Overview**

The 3D Bubble Cursor is a re-designed version of the bubble cursor by Vanacken et al (2007) it was extended from the 2D Bubble Cursor which was originally developed by Grossman and Balakrishnan (2005). The 3D Bubble Cursor is a single-target selection technique which consists of a spherical semitransparent sphere which dynamically changes it's radius always to encapsulate the nearest virtual object. When the virtual object is not fully encapsulated in the radius, an additional semitransparent sphere appears around the nearest virtual object.

Current implementation of 3D Bubble Cursor as of 3/06/2018 (NOTE: This may be modified/changed later)

![Alt Text](https://i.imgur.com/eppxhGd.gif)

**Source paper of the technique:**

Original Bubble Cursor

T. Grossman, R. Balakrishnan. [2005] The bubble cursor: enhancing target acquisition by dynamic resizing of the cursor's activation area


**Use by manually attaching**

To manually attach the 3D Bubble Cursor to the Camerarig VR components if the auto-attach fails for each hand:
* Drag onto x script:
    * blah

***

**Inspector parameters**

For x Script:

Parameter  |    Default    |    Description
-----------| ------------- | ---------------
One | Two | Three

***

**Class methods**

**FindClosestObjects()** - Loops through the interactable GameObjects within the scene, stores them into a 2 Dimensional array. The 2D array is used to store the gameObjects distances as well as keep track of their index. ex [0][0] would return objects distance, [0][1] would return objects index. Using Linq, the 2D array is sorted based on the closest distance.

**PadScrolling()** - Used to track the axis of the users finger on the touchpad.

**moveCursorPosition()** - Increases or decreases the extension of the users cursor in the scene.

***

**Test scenes**

***

**Example scenes**

A 2D mouse-only version of the bubble cursor implementation which I made as a prototype before implementing the 3D Bubble Cursor in VR.
* 3D Bubble Cursor/Scenes/2DBubbleCursorMouseOnly

y 3D implementation of the bubble cursor, the scene consists of some basic objects simulating a non-dense environment.
* 3D Bubble Cursor/Scenes/3DBubbleCursorTestScene1

My 3D implementation of the bubble cursor, similar to 3DBubbleCursorTestScene1 the scene consists of some basic objects but instead simulates a more dense environment.
* 3D Bubble Cursor/Scenes/3DBubbleCursorTestScene2

Major example scene under:
* Assets/Technique Example Scenes/Scenes/BubbleExample
