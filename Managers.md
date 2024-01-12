# Logic Managers
This page is dedicated to the different managers in the mod, that run the logic of Paranoia entities, and events.

## Paranoia Manager
![ParanoiaManager](https://github.com/Not-Enough-Photons/Paranoia/assets/30084485/bf83573a-9abc-4738-8362-685d2df5217a)

The driving force of the entities.

***

* ManagerType: The type of manager. Keep this as Paranoia, the other 2 types are only ever used internally.

### Event Settings

* Event Timer Min: The minimum time to select for event ticks
* Event Timer Max: The maximum time to select for event ticks
* Lights ([Light[]](https://docs.unity3d.com/2021.3/Documentation/Manual/Lights.html)): All realtime lights in the scene, for switching on/off lights.
* NPC Move Locations ([Transform[]](https://docs.unity3d.com/2021.3/Documentation/Manual/class-Transform.html)): Places where NPCs can walk to for walk events.
* Grab Sounds ([AudioClip[]](https://docs.unity3d.com/2021.3/Documentation/Manual/class-AudioClip.html)): Sounds to play when an NPC is grabbed from a grab event.

### Entity Settings

### Door Settings

### Extra Settings

