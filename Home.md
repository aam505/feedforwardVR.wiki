# Feedforward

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

# Discussion ideas for future

- what is a complex interaction? when is it worth it to create embodied feedforward as opposed to implicit feedforward represented by  other cues.
- what are the desin recommendations for adding signifiers to applications?  what are the benefits of revealing feedforward and allowing users to engage with them as opposed to having a training centered application - i guess its all

# Structure

1. Introduction
2. Feedforward in VR
3. Related work
    1. Knowing what to do and how to do it
    2. Feedforward
    3. Suggesting interactivity in vr
    4. The problem with the solution in VR
    5. Summary
4. Feedforward in theory
    1. Theoretical foundations
        1. Methodology
        2. Vocabulary
    2. Triggering Feedforward
        1. Gaze
        2. Location
        3. Action
        4. Events
        5. Signifier
        6. Relation

ask kasper:

1. discuss user driven and system driven
2. ask about representation
3. change target to actor
4. to look over the structure

add to a figure a legend - circles signal triggers

complexities of dimension of events - user may interact and change the world before arriving at possible feedforwards if these lay dormant in the environment and are not part of a tutorial. 

---

-add to paper

To be able to preview interactions within VR feedforward, designers must think of these interactions in terms of feedforward. Since feedforward involves showing users actions and the outcome of these actions, the designer must (1) identify which VR interactions they would like to preview and (2) how to preview them in terms of outcomes and actions. First, this involves identifying the actions and outcomes within the interactions. Second, this involves identifying the virtual elements involved in showing the interactions (i.e., the previewing targets).

moving the users hand to the location of feedforward This helps in bringing the user's attention to the feedforward.

we chose to interrupt by touch because this signals interest to interact with the object 

rewinding at a different speed This signals to users that rewinding is taking place and they are not seeing a possible interaction.

# 

## future work

detect intent and hessitation and implement pre-trigger feedforward logic

Problems

triggers existing in environment - persistent only if the original states of obecjts are used , they can be latent in the environment like labels without changing any aspect of the interaction

the desgin space is more specific to 3d enivronments rather than vr. vr is an input modality for a 3d environment rather than something completely apart. specific to vr is immersion which means people change the view with their heands, people change the virtual hands with their real hands. anything in the design space is valid for any 3d game

constant trigger, permanent, implicit, encoded, harwired, passive, embedded, integrated

# guidelines

G1: Except for embodied feedforward, we suggest ghosting objects during feedforward whenever possible.

G2: We suggest using embodied feedforward when the interaction requires a high degree of focus.

G3: Use ghosted copies when the user must follow the preview during feedforward. This is especially suitable for long or complex previews.

G4: If there are many objects in the feedforward, we suggest making at least some targets opaque, or a different ghost colour, to help users better perceive what is happening.

G5:We suggest offsetting the ghosts when there is high visual clutter to a place where the user can clearly see the preview.

G6: we recommend avoiding interrupts when using original targets within feedforward.

G7: We recommend using a feedforward lens if object continuity is highly desired and offsetting is problematic.

G8: the feedforward lens is good when targets are comprised of large objects, but the interaction happens only at a small spot.

G9: We recommend offsetting ghost copies when they are occluded by the original objects.

G10: If the actions displayed are too complex the designer may repeating them, decreasing the level of detail or play the previews slower to increase comprehension

G11: Consider having rewinding to ensure comprehension of previewed actions. However, allow users to interrupt rewinding to interact with the objects sooner.

G12:Designers should be careful when changing the feedforward perspective, to avoid causing motion sickness.

G13: We recommend previewing simple interactions and repeating them multiple times when there are more feedforward in the scene.

G14: When actions and outcomes are dislocated, after triggering the feedforward we recommend directing the user's attention to the outcome

[Meetings.](https://www.notion.so/Meetings-d7f87d50fe174703a9db9a420fa0b276)

[TODO Impl ](https://www.notion.so/15f77101f9294f74ab41ee35a0b17510)

[TODO Writing](https://www.notion.so/3880032aa7e6435e9fa46fcf23ffb336)

[Iterations](https://www.notion.so/Iterations-9f98da14f7a54eaba698be7efcca9f7e)

[Outstanding issues](https://www.notion.so/Outstanding-issues-80ce7dc7716745a9ad91e4709f2ea9e8)

[Lit](https://www.notion.so/Lit-1aff8a0005df4900ae55558c27d418ae)

[Similar papers](https://www.notion.so/Similar-papers-02ae4972e0534603a7899b56c146088d)

[Affordance lit](https://www.notion.so/Affordance-lit-383b74c7f84e4da0ba3ac0fe69b5b0e9)

[Doors](https://www.notion.so/Doors-626ef71fbd3745a381bd1588fdfd274c)

- visualization tool for feedforward !!!!
- jarring effect of interrupt....

## Definition of feedforward

1. show actions and their outcome
2. show which action for which outcome
3. show what action has to be performed for which outcome
4. show the actions to be performed for a certain outcome

What is the difference between how and why

- what: hides the how and shows the outcome. Examples are showing what you have to paint instead of how you have to achieve it.
- how: shows the process but not necessarily the outcome. Showing someone how to do something - how to paint a picture - can hide the final product. In the real world, showing how without what does not occur often.

Showing how to close the door - often times what is contained within the how. It describes the how on a high level. It precedes it. 

Can the how exist without the what?

[Reviews CHI21](https://www.notion.so/Reviews-CHI21-276f2332dd674609980410dad5fe310d)

We suggest using embodied feedforward when the interaction requires a high degree of focus

We suggest using embodied feedforward when the interaction requires a high degree of focus

We suggest using embodied feedforward when the interaction requires a high degree of focus