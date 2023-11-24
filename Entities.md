![Paranoia - An experimental horror mod for BONELAB.](https://i.imgur.com/F7dsyJn.png)

# Entity Scripts
## Moving
Entities that move in some way.
### Chaser
![Chaser](https://github.com/Not-Enough-Photons/Paranoia/assets/30084485/ec31e202-2229-49dd-92c0-1d1c245dbc03) 

Chases the player down, playing a random noise.
***
* Movement Speed (Float) : How fast it moves.
* Shootable (Bool) : Disables it disappearing when near. You have to set up the shooting logic.
* Possible Sound (AudioClip[]) : All possible sounds to play.
* Audio Source (AudioSource) : The audio source to play the sounds from.
### Follower
![Follower](https://github.com/Not-Enough-Photons/Paranoia/assets/30084485/f1cfa1be-0e53-434e-8955-c79d801c1bb0)

Follows the player slowly.
***
* Movement Speed (Float) : How fast it moves.
* Shootable (Bool) : Disables it disappearing when near. You have to set up the shooting logic.
### Mirage
![Mirage](https://github.com/Not-Enough-Photons/Paranoia/assets/30084485/29d2ce1f-3910-4f22-acf5-6ba2fea6c33b)

Rapidly darts around the map.
***

### Vanisher
### Crasher
![Crasher](https://github.com/Not-Enough-Photons/Paranoia/assets/30084485/bc38ab70-4734-43d8-b370-51240f782cd8)

Like a chaser, but crashes the game once near. Must be shot.
***
### Weeping Angel
![WeepingAngel](https://github.com/Not-Enough-Photons/Paranoia/assets/30084485/9c8c976a-cb11-45c3-8a82-8564a7315090)

You should know what this does.
***
## Static
Entities that are instructed to stay still.
### Watcher
![Watcher](https://github.com/Not-Enough-Photons/Paranoia/assets/30084485/8ffb62c5-7f3d-4c29-a897-61a90145e2ec)

Watches, waits. You are alone.
***
### Crying
Crybaby.
***
## Special
Special entities that don't follow typical procedure.
### Paralyzer
![Paralyzer](https://github.com/Not-Enough-Photons/Paranoia/assets/30084485/f9eef20c-0e51-4f0b-8378-2c3b97b4b331)

Appears in front of the player and freezes them in place until gone.
***
### Radio
![Radio](https://github.com/Not-Enough-Photons/Paranoia/assets/30084485/78f3be38-3406-4774-b6a1-5ef9f197f680)

Plays music and sometimes attracts Fords.
***
### AudioEvent
Random noise.
***
### Stalker
![Stalker](https://github.com/Not-Enough-Photons/Paranoia/assets/30084485/4fa8eca8-678d-43f2-9697-97aedf315fa3)

Appears in a random place near the player, stares, and leaves.
***

***
# Extra Scripts
## Seasonal Entity
![SeasonalEntity](https://github.com/Not-Enough-Photons/Paranoia/assets/30084485/6cb96e1f-b7cb-43ec-9baa-886db94d0970)

Changes the material of the entity depending on if it's Christmas or Aprils Fools.