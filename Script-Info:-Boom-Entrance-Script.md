# Boom Entrance Script

https://github.com/solent-group/StudioModule2024/assets/943031/bfec9616-390a-415b-86a1-175769fe5bbd

This script plays explosion sounds at the start of the level, with accompanying shaking.

## Locations Used

### TestingBoomEntrance Scene

## Inspector Values

<table>
<tr><th colspan="2">Shake Parameters</th></tr>
<tr><td>Shake Seconds</td><td>180%</td></tr>
<tr><td>Shake Horizontal</td><td>80%</td></tr>
<tr><td>Shake Vertical</td><td>150%</td></tr>
<tr><th colspan="2">Audio Parameters</th></tr>
<tr><td>Tracks</td><td>2</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0]</td><td>{name = Track 1, audioClip = null, pitch = 300f, volume = 70f}</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1]</td><td>{name = Track 2, audioClip = null, pitch = 150f, volume = 50f}</td></tr>
<tr><th colspan="2">Action Parameters</th></tr>
<tr><td>Shake</td><td>Off</td></tr>
<tr><td>Play Audio Clips</td><td>Off</td></tr>
</table>

## Descriptions

### Shake Parameters

- **Shake Seconds (0%-1000%)**  – Sets the delay of the shake in seconds in percentages (0-10s).
- **Shake Horizontal (0%-1000%)**  –  Sets the maximum random horizontal offset for the shake.
- **Shake Vertical (0%-1000%)**  –  Sets the maximum random vertical offset for the shake.

### Audio Parameters

- **Tracks** – These can be named. An audio clip is plugged into them. The pitch (%) corresponds to how fast the audio clip is played and the volume (%) how loud. 

### Actions

- **Shake**  – Shakes the camera according to the shake parameters.
- **Play Audio Clips**  – Plays the tracks according to the audio parameters.

## [Link to Script File](https://github.com/solent-group/StudioModule2024/blob/Master/StudioUnityProject/Assets/Scripts/Managers/BoomEntrance/BoomEntrance.cs)

## Features to Implement
- Shake and Play Audio Clip Booleans. 

## Suggestions
- write here.

Feel free to change any variables from private to public and vice versa (bearing in mind some combinations aren't logically valid for structs).