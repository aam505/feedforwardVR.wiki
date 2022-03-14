This repo contains the implementation for VR feedforward and three demos showcasing practical applications of feedforward. The implementation is made in Unity for Oculus Quest 1&2.

 Folder builds\ contains 2 apks which can be installed on the Oculus headset to load a demo application of feedforward. The demo shows users how to start a car in VR using feedforward. One apk includes interrupts, which means the user can stop feedforward once they touch the previewing objects. To make the implementation open access, feedforward lens has been removed.

**Requirements to run in Unity:**

Unity 2019.3.15f1

HPTK 0.5.0 [https://github.com/jorgejgnz/HPTK/wiki/Getting-started](https://github.com/jorgejgnz/HPTK/wiki/Getting-started)

Oculus XR plugin 1.3.4 [https://docs.unity.cn/Packages/com.unity.xr.oculus@0.8/manual/index.html](https://docs.unity.cn/Packages/com.unity.xr.oculus@0.8/manual/index.html)

XR Plugin Management 3.2.15

Text Mesh Pro 2.0.1

**Scenes**

In Assets\Scenes you can find the demo applications.

1. Car demo
2. Car demo travel
3. Car demo with offset
4. Kitchen demo
5. Norman door demo

**Trigger variables**

Trigger class allows you to adjust most of the variables for feedforward. You can see the description of each variable on hover.

- Repeat : how the previews repeat: Continuous - continually repeat the same preview a set number of times or until interrupt, OnTrigger - this preview is triggered a set number of times. Recommended for repeating once.
- RewindType: On - Select whether the preview rewinds at the end, bringing all objects to their initial state by playing back the interactions, or None - the preview simply ends and does not rewind objects, simply snaps them at the initial positions.
- FeedforwardTarget: this option selects which feedforward targets move during previewing: All - both avatar and objects move, Avatar - only the avatar previews the interaction, Objects- only objects move and preview the interactions.
- DuplicationType: Select here which targets are duplicated. The preview will show on the duplicated targets, if any duplication is selected. All - duplicate avatar and objects, None - use the original objects and avatar, Avatar - duplicate the avatar, Objects - duplicate the objects.
- GhostType: Select which targets have a ghosted appearance: None - all objects and avatar are original i.e. embodied feedforward, Avatar - the avatar is ghosted, Object - the objects are ghosted, All - all targets are ghosted. Note: duplicates are always ghosted. This option is useful when there are no duplciates to ghost the original targets.

For example, for embodied feedforward the following are selected: FeedforwardTarget all,  duplicationType none, GhostType none.  Offsetting is achieved by moving the ghosted copies in the implementation. 

**To record an interaction:**

Class  HandInteractionManager records, plays and keeps track of feedforward. In the implementation there is no feedforward class. The important classes are Interaction and Trigger. Interactions are recorded movements between objects and the user. Interactions are made of getures. A gesture is a static position of the hand, the angle of fingers and joings, and it’s position in space. The trigger class plays interaction according to some condition like distance to certain object or gaze.

The class HandInteractionManager can be found on the Controller object in the scene. It is the first object of the scene. 

(1) In recording settings in the Inspector select the handedness of the recorded interaction - you want to record an interaction with the left hand or right hand.

(2) In moving parts, add all objects (and sub-objects/children) that move in the interaction you wish to record. For example. to move a door you would add the door frame and the door handle here.

(3) If you want to have ghost duplicates, copy and paste all MovingParts above.

(4) Optional: offset the moving parts copies if the overlap generates visual comprehension issues.

(5) Add parent of duplicated moving parts in, Ghost Object Duplicate.

(6) Add the size of the ghost moving parts, then add the duplicated parts from (3).

(7) Optional: To make sure things run smoothly, remove any scripts that alter movement from the ghost moving parts/ the copies of the moving parts. Leave scripts that implement outcome login, e.g. like turning on a light.

(8) Go to Interaction.cs and add a new id in the enum InteractionId. This will be the unique identifier of you interaction. Recommended format: Handedness_Objects, e.g. Left_CarWheel.

(9) Arrange the object OVRCameraRig so you face the objects as the user normally would when interacting with them, or so you are in the position desirable for a recording.

(10) Play scene and press A to start recoding gesture - have the hand you are not recording an interaction with on standby over the keyboard, over A and S. Recordings are done during runtime.

(11) Interact with the objects

(12) Press S to stop recording gestures.

(13) Press F to preview your interaction.

(14) To save the new interaction after runtime, while still playing hover over HandInteractionManager, press right click and select Copy component.

(15) Stop the scene and over HandInteractionManager, press right click and select Paste Component as Values. Your new interaction should appear in the interaction list within this component.