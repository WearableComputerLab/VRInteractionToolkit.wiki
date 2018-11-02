**Overview**

This VR interaction technique allows the user to extend their reach beyond their arm length. It does this by utilizing a non-linear mapping of the between the real location of the remote and the virtual remote. As the user extends out their arm the virtual remote will extend further following this mapping.

![](https://github.com/WearableComputerLab/VRInteractionToolkit/blob/master/ImagesForWiki/Gogo.gif)

![](https://github.com/WearableComputerLab/VRInteractionToolkit/blob/master/ImagesForWiki/GoGoExample%20-%20Poupyrev%2C%20Ivan%20%26%20Billinghurst%2C%20Mark%20%26%20Weghorst%2C%20Suzanne%20%26%20Ichikawa%2C%20Tadao.%20(1998).PNG)

**Source paper of the technique:**

_Poupyrev, Ivan & Billinghurst, Mark & Weghorst, Suzanne & Ichikawa, Tadao. (1998). The Go-Go Interaction Technique: Non-linear Mapping for Direct Manipulation in VR. Proc. of UIST'96._

**Our implementation**

Our implementation of this technique in unity follows the papers method exactly as there was plenty of information describing how this technique was built with no technical limitations. 
To do it we utilized a "Shadow controller" for each hand which matches the position/rotation of the real controller positions. These shadow controllers would then steal the model of the real controllers and take their place as the visible hands. They then utilizes the non-linear mapping function to make the go-go work.

**Selection**

This technique has an option to be utilized purely for selection (Adding selected Item to an array).
A toggle option to allow the go-go pick up and manipulate objects is available (Set on as default).

***

**Use by manually attaching**

To manually attach the GoGo to the Camerarig VR components if the auto-attach fails for each hand:
* Drag onto GoGoShadow script: 
    * The CameraRig onto camerarig
    * The relevant controller onto "The Controller" and "Tracked Obj"
    * The controller model in the scene under the controller onto the Model
* Drag onto the GrabObject script:
    * The relevant controller onto the "Tracked Obj"
***

**Inspector parameters**

***

**Class methods**

***

**Test/Example scenes**

Basic test scene with a couple of objects and technique under: 
* Assets/GoGo/Scenes

Major example scene under: 
* Assets/Technique Example Scenes/Scenes/GoGoexample
