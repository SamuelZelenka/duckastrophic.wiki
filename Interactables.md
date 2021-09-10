## About

interactable objects are props which the player can interact with. The closest interactable object within range (default range: 1 unity unit) is highlighted by yellow markers around the object. 

The highlighted object is interacted with using "Space" or corresponding key for action specific usage. 

There are two main types of interactables. **Buttons** and **props**.

**Button interactables** are to swap the controls and action of the player visualized in the action bar.

**Prop interactables** are props that can be interacted with using action specific triggers.

## FYI
* Interactable marker radius and count can be adjusted in the inspector on the individual object which is also visualized using Gizmos in the Scene view.
* The marker Offset(Default X:0 Y:0) can be used to offset the origin of the marker in the inspector to make sure the highlight is placed correctly.