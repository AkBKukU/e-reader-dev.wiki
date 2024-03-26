Sound is the most difficult resource to include on cards due to the storage requirements. I'm not currently sure that there is a way intended to play raw sound samples. Instead the E-Reader includes *hundreds* of built in sounds and music sequences that games can use.

## System
### ERAPI_SetSoundVolume(a,b) 
### ERAPI_SetSoundSpeed(a,b)

## Built in Sounds
#define ERAPI_PlaySoundSystem(a)
- a: Sound Index
### ERAPI_PlaySoundSystemEx(a,b)
### ERAPI_SoundPause(a) 
- a: Sound Index
### ERAPI_SoundResume(a)
- a: Sound Index
### ERAPI_IsSoundPlaying(a,b) 

## Custom Sequences

The E-Reader ships with Nintendo's SDK for music sequencing on the GBA called [MusicPlayer2000](https://loveemu.github.io/vgmdocs/Summary_of_GBA_Standard_Sound_Driver_MusicPlayer2000.html) (AKA, [snappy](https://s3-external-1.amazonaws.com/romhacking-hacks/documents/%5B462%5Dsappy.txt)). These use byte command sequences and pointer offsets to play multiple tracks at once.

### ERAPI_PlaySoundCustom(a,b)
- a: Pointer to start of sequence
- b: Size of sequence in bytes
### ERAPI_PlaySoundCustomEx(a,b,c)