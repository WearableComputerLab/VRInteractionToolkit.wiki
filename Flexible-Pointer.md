**Overview**

Flexible pointer is an extension of the ray cast. It allows the user to manipulate and bend the projected ray to select obscured objects. It utilises two controllers to control it and the curvature is based on a quadratic bezier curve. 

![](https://github.com/WearableComputerLab/VRInteractionToolkit/blob/master/ImagesForWiki/FlexiblePointer.gif)

The quadratic bezier curve utilizes two positions and a control point as shown below:
![](https://github.com/WearableComputerLab/VRInteractionToolkit/blob/master/ImagesForWiki/Flexible%20pointer%20-%20Olwal%2C%20Alex%20%26%20Feiner%2C%20Steven.%20(2012).png)

* Position 1 is controlled via one VR controller which the laser will project from.
* Position 2 is controller via the other VR controller which you point ahead of yourself.
* The position of the control point is manipulated by the location of the users finger on the touch pads of each controller.
* A scaling factor can be set to configure how far you want the pointer to be able to reach.

**This may be changed later**

**Source paper of the technique:**

Olwal, Alex & Feiner, Steven. (2012). The Flexible Pointer: An Interaction Technique for Augmented and Virtual Reality. 

***

**Use by manually attaching**

To manually attach the Flexible Pointer to the Camerarig VR components if the auto-attach fails for each hand:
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

***

**Test/Example scenes**

Major example scene under:
* Assets/
