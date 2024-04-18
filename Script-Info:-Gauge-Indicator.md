# Gauge Indicator Script

![Gauge Hand Rotation](https://github.com/solent-group/StudioModule2024/assets/943031/0a923fad-522b-4ef4-bf33-ff26caed0dd8)

This script allows for rotation rotation of a gauge hand forwards and backwards at different increments based on two different scales – one for heating and the other for cooling (the reverse).

## Locations Used

### Level 3

#### Puzzle 3: The Boiler and Ice Wall

- Attached to the gauge pin on the boiler's gauge.

## Inspector Values

### Week 10 Version (Current)
<table>

<tr><th colspan="2">Rotation Parameters</th></tr>
<tr><td>Rotation Axis</td><td>{x: 0, y: 0, z: -1} (back)</td></tr>
<tr><td>Min Degrees Below Start</td><td>90</td></tr>
<tr><td>Fire Percentage [Positive]</td><td>40</td></tr>
<tr><td>Ice Percentage [Negative]</td><td>20</td></tr>
<tr><td>Max Degrees</td><td>180</td></tr>
<tr><td>Heating Speed [Positive]</td><td>40</td></tr>
<tr><td>Cooling Speed [Negative]</td><td>40</td></tr>

<tr><th colspan="2">Location Parameters</th></tr>
<tr><td>Destinations</td><td>1</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0]</td><td>{Name=On, MinPosition=160, MaxPosition=180}</td></tr>
<tr><td>Move To Next Point</td><td>Off</td></tr>
<tr><td>Move To Prev Point</td><td>Off</td></tr>
<tr><td>Reset Pin Location</td><td>Off</td></tr>
<tr><td>Final Pin Location</td><td>Off</td></tr>
<tr><td>Min Location</td><td>Off</td></tr>
<tr><td>Last Movement</td><td>Default Position</td></tr>

<tr><th colspan="2">Repetition Parameters</th></tr>
<tr><td>Fire Calls</td><td>1</td></tr>
<tr><td>Ice Calls</td><td>1</td></tr>
<tr><td>Remaining Fire Calls</td><td>0</td></tr>
<tr><td>Remaining Fire Calls</td><td>0</td></tr>
<tr><td>Previous Stop</td><td>0.0</td></tr>
<tr><td>Current Stop</td><td>0.0</td></tr>
<tr><td>Next Stop</td><td>0.0</td></tr>

<tr><th colspan="2">Scale Parameters</th></tr>
<tr><td>Equal Heat Points</td><td>3</td></tr>
<tr><td>Equal Heat End Point</td><td>210</td></tr>
<tr><td>Equal Cool Points</td><td>7</td></tr>
<tr><td>Equal Cool End Point</td><td>210</td></tr>
<tr><td>Heat Rotation Points</td><td>{0, 70, 140, 210}</td></tr>
<tr><td>Cool Rotation Points</td><td>{0, 35, 70, 105, 140, 175, 210}</td></tr>
<tr><td>Previous Rotation Point </td><td>0.0</td></tr>
<tr><td>Current Rotation Point </td><td>0.0</td></tr>
<tr><td>Next Rotation Point </td><td>0.0</td></tr>

<tr><th colspan="2">Test-Only Rotation Parameters</th></tr>
<tr><td>Auto Cool Delay</td><td>2</td></tr>
<tr><td>Auto Cool (On)</td><td>Off</td></tr>
<tr><td>Auto Cool Trigger (On)</td><td>Off</td></tr>
<tr><td>Instant Rotation</td><td>Off</td></tr>
<tr><td>Runtime Position</td><td>Off</td></tr>
<tr><td>Heat Only Scale</td><td>Off</td></tr>

<tr><th colspan="2">Test-Only Location Parameters</th></tr>
<tr><td>Set Start Position</td><td>Off</td></tr>
<tr><td>Start Position</td><td>{x: 0, y: 0, z: 0}</td></tr>
<tr><td>Set Start Rotation</td><td>Off</td></tr>
<tr><td>Start Rotation</td><td>{x: 0, y: 0, z: 0}</td></tr>

</table></details>

<details>
<summary><b>Week 9 Version</b></summary>

<table>

<tr><th colspan="2">Rotation Parameters</th></tr>
<tr><td>Rotation Axis</td><td>{x: 0, y: 0, z: -1} (back)</td></tr>
<tr><td>Min Degrees Below Start</td><td>90</td></tr>
<tr><td>Fire Percentage [Positive]</td><td>40</td></tr>
<tr><td>Ice Percentage [Negative]</td><td>20</td></tr>
<tr><td>Heating Speed [Positive]</td><td>40</td></tr>
<tr><td>Cooling Speed [Negative]</td><td>40</td></tr>

<tr><th colspan="2">Location Parameters</th></tr>
<tr><td>Destinations</td><td>1</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0]</td><td>{Name=On, MinPosition=0, MaxPosition=0}</td></tr>
<tr><td>Move To Next Point</td><td>Off</td></tr>
<tr><td>Move To Prev Point</td><td>Off</td></tr>
<tr><td>Reset Pin Location</td><td>Off</td></tr>
<tr><td>Final Pin Location</td><td>Off</td></tr>
<tr><td>Min Location</td><td>Off</td></tr>

<tr><th colspan="2">Test-Only Rotation Parameters</th></tr>
<tr><td>Heat Rotation Points</td><td>{0, 70, 140, 210}</td></tr>
<tr><td>Cool Rotation Points</td><td>{0, 35, 70, 105, 140, 175, 210}</td></tr>
<tr><td>Equal Heat Points</td><td>3</td></tr>
<tr><td>Equal Heat End Point</td><td>210</td></tr>
<tr><td>Equal Cool Points</td><td>7</td></tr>
<tr><td>Equal Cool End Point</td><td>210</td></tr>
<tr><td>Auto Cool Delay</td><td>2</td></tr>
<tr><td>Auto Cool (On)</td><td>Off</td></tr>
<tr><td>Auto Cool Trigger (On)</td><td>Off</td></tr>
<tr><td>Instant Rotation</td><td>Off</td></tr>
<tr><td>Runtime Position</td><td>Off</td></tr>
<tr><td>Heat Only Scale</td><td>Off</td></tr>
<tr><td>Fire Calls</td><td>1</td></tr>
<tr><td>Ice Calls</td><td>1</td></tr>

<tr><th colspan="2">Test-Only Location Parameters</th></tr>
<tr><td>Set Start Position</td><td>Off</td></tr>
<tr><td>Start Position</td><td>{x: 0, y: 0, z: 0}</td></tr>
<tr><td>Set Start Rotation</td><td>Off</td></tr>
<tr><td>Start Rotation</td><td>{x: 0, y: 0, z: 0}</td></tr>

</table></details>

<details>
<summary><b>Week 7 Version</b></summary>

<table>

<tr><th colspan="2">Rotation Parameters</th></tr>
<tr><td>Rotation Axis</td><td>{x: 0, y: 0, z: -1} (back)</td></tr>
<tr><td>Heat Rotation Points</td><td>{0, 70, 140, 210}</td></tr>
<tr><td>Cool Rotation Points</td><td>{0, 35, 70, 105, 140, 175, 210}</td></tr>
<tr><td>Equal Heat Points</td><td>3</td></tr>
<tr><td>Equal Heat End Point</td><td>210</td></tr>
<tr><td>Equal Cool Points</td><td>7</td></tr>
<tr><td>Equal Cool End Point</td><td>210</td></tr>
<tr><td>Heating Speed [Positive]</td><td>40</td></tr>
<tr><td>Cooling Speed [Negative]</td><td>40</td></tr>

<tr><th colspan="2">Location Parameters</th></tr>
<tr><td>Destinations</td><td>2</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0]</td><td>{Name=On, Position=180, Tolerance=20}</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1]</td><td>{Name=Off, Position=90, Tolerance=20}</td></tr>
<tr><td>Move To Next Point</td><td>Off</td></tr>
<tr><td>Move To Prev Point</td><td>Off</td></tr>
<tr><td>Reset Pin Location</td><td>Off</td></tr>
<tr><td>Final Pin Location</td><td>Off</td></tr>

<tr><th colspan="2">Test-Only Rotation Parameters</th></tr>
<tr><td>Auto Cool Delay</td><td>2</td></tr>
<tr><td>Auto Cool (On)</td><td>Off</td></tr>
<tr><td>Auto Cool Trigger (On)</td><td>Off</td></tr>
<tr><td>Instant Rotation</td><td>Off</td></tr>
<tr><td>Runtime Position</td><td>Off</td></tr>
<tr><td>Heat Only Scale</td><td>Off</td></tr>
<tr><td>Fire Calls</td><td>1</td></tr>
<tr><td>Ice Calls</td><td>1</td></tr>

<tr><th colspan="2">Test-Only Location Parameters</th></tr>
<tr><td>Set Start Position</td><td>Off</td></tr>
<tr><td>Start Position</td><td>{x: 0, y: 0, z: 0}</td></tr>
<tr><td>Set Start Rotation</td><td>Off</td></tr>
<tr><td>Start Rotation</td><td>{x: 0, y: 0, z: 0}</td></tr>
<tr><td>Min Location</td><td>Off</td></tr>

</table></details>

<details>
<summary><b>Week 6 Version</b></summary>

<table>

<tr><th colspan="2">Rotation Parameters</th></tr>
<tr><td>Rotation Axis</td><td>{x: 0, y: 0, z: -1} (back)</td></tr>
<tr><td>Heat Rotation Points</td><td>{0, 70, 140, 210}</td></tr>
<tr><td>Cool Rotation Points</td><td>{0, 35, 70, 105, 140, 175, 210}</td></tr>
<tr><td>Equal Heat Points (Overrides previous points)</td><td>5</td></tr>
<tr><td>Equal Cool Points (Override previous points)</td><td>10</td></tr>
<tr><td>Equal End Point</td><td>180</td></tr>
<tr><td>Heating Speed [Positive]</td><td>40</td></tr>
<tr><td>Cooling Speed [Negative]</td><td>40</td></tr>

<tr><th colspan="2">Location Parameters</th></tr>
<tr><td>Destination Degrees</td><td>175</td></tr>
<tr><td>Destination Tolerance</td><td>20</td></tr>
<tr><td>Move To Next Point</td><td>Off</td></tr>
<tr><td>Move To Prev Point</td><td>Off</td></tr>
<tr><td>Reset Pin Location</td><td>Off</td></tr>
<tr><td>Final Pin Location</td><td>Off</td></tr>

<tr><th colspan="2">Test-Only Rotation Parameters</th></tr>
<tr><td>Auto Cool Delay</td><td>2</td></tr>
<tr><td>Auto Cool (On)</td><td>Off</td></tr>
<tr><td>Auto Cool Trigger (On)</td><td>Off</td></tr>
<tr><td>Instant Rotation</td><td>Off</td></tr>
<tr><td>Runtime Position</td><td>Off</td></tr>
<tr><td>Heat Only Scale</td><td>Off</td></tr>

<tr><th colspan="2">Test-Only Location Parameters</th></tr>
<tr><td>Set Start Position</td><td>Off</td></tr>
<tr><td>Start Position</td><td>{x: 0, y: 0, z: 0}</td></tr>
<tr><td>Set Start Rotation</td><td>Off</td></tr>
<tr><td>Start Rotation</td><td>{x: 0, y: 0, z: 0}</td></tr>
<tr><td>Min Location</td><td>Off</td></tr>

</table></details>

<details>
<summary><b>Week 5 Version</b></summary>
<table>

<tr><th colspan="2">Rotation Parameters</th></tr>
<tr><td>Heat Rotation Points</td><td>{0, 70, 140, 210}</td></tr>
<tr><td>Cool Rotation Points</td><td>{0, 35, 70, 105, 140, 175, 210}</td></tr>
<tr><td>Heating Speed [Positive]</td><td>40</td></tr>
<tr><td>Cooling Speed [Negative]</td><td>40</td></tr>

<tr><th colspan="2">Location Parameters</th></tr>
<tr><td>Destination Degrees</td><td>175</td></tr>
<tr><td>Move To Next Point</td><td>Off</td></tr>
<tr><td>Move To Prev Point</td><td>Off</td></tr>
<tr><td>Reset Pin Location</td><td>Off</td></tr>
<tr><td>Final Pin Location</td><td>Off</td></tr>

<tr><th colspan="2">Test-Only Rotation Parameters</th></tr>
<tr><td>Auto Cool Delay</td><td>2</td></tr>
<tr><td>Auto Cool (On)</td><td>Off</td></tr>
<tr><td>Auto Cool Trigger (On)</td><td>Off</td></tr>
<tr><td>Instant Rotation</td><td>Off</td></tr>
<tr><td>Runtime Position</td><td>Off</td></tr>
<tr><td>Heat Only Scale</td><td>Off</td></tr>
</table>
</details>

<details>
<summary><b>Week 4 Version</b></summary>
<table>

<tr><th colspan="2">Rotation Parameters</th></tr>
<tr><td>Rotation Points</td><td>{0, 35, 70, 105, 140, 175}</td></tr>
<tr><td>Heating Speed [Positive]</td><td>40</td></tr>
<tr><td>Cooling Speed [Negative]</td><td>40</td></tr>

<tr><th colspan="2">Location Parameters</th></tr>
<tr><td>Move To Next Point</td><td>Off</td></tr>
<tr><td>Move To Prev Point</td><td>Off</td></tr>
<tr><td>Reset Pin Location</td><td>Off</td></tr>
<tr><td>Final Pin Location</td><td>Off</td></tr>

<tr><th colspan="2">Test-Only Rotation Parameters</th></tr>
<tr><td>Auto Cool Delay</td><td>2</td></tr>
<tr><td>Auto Cool (On)</td><td>Off</td></tr>
<tr><td>Auto Cool Trigger (On)</td><td>Off</td></tr>
<tr><td>Instant Rotation</td><td>Off</td></tr>

</table>
</details>

<details>
<summary><b>Week 3 Version</b></summary>
<br>
<table>

<tr><th colspan="2">Rotation Parameters</th></tr>
<tr><td>Rotation Points</td><td>{0, 50, 100, 150, 200, 250}</td></tr>
<tr><td>Rotation Speed [Positive]</td><td>40</td></tr>
<tr><td>Cool Off Speed [Negative]</td><td>5</td></tr>

<tr><th colspan="2">Location Parameters</th></tr>
<tr><td>Move To Next Point</td><td>Off</td></tr>

</table></details>

<details>
<summary><b>Week 2 Version (Creation)</b></summary>
<br>
<table>

<tr><th colspan="2">Rotation Parameters</th></tr>
<tr><td>Rotation Points</td><td>{0, 50, 100, 150, 200, 250}</td></tr>
<tr><td>Rotation Speed [Positive]</td><td>40</td></tr>

<tr><th colspan="2">Location Parameters</th></tr>
<tr><td>Move To Next Point</td><td>Off</td></tr>

</table></details>

## Descriptions

### (General) Rotation Features

- **Rotation Axis** – Allows the setting of the axis to rotate around. The arguments should be 1, 0, or -1 for X, Y, & Z. The default rotation for the gauge pin/hand’s X, Y & Z degrees should be in whole numbers.

- **Min Degrees Below Start (0-360)** – Sets the degrees below the start at which the minimum rotation point should be. The position/orientation of the gauge hand in the inspector is assumed the starting position. It has to be less than the Max Degrees.

- **Fire/Ice Percentage (0-100)**  – Splits the scale according to Max Degrees below into hundredths and then rotates forwards/backwards by the fire/ice amounts.

- **Max Degrees (0-360)** – Sets the degrees at which a unified heat and cool scale should end at.

- **Heating/Cooling Speed (0-100)** – Allows you to specify arbitrary values for speeds which can be determined during testing and which equate to the speed of either the heating or cooling rotation.

### Location Features

- **Destinations** – Allows you to set points on the scales which can trigger events if the point is stopped on. There is also a tolerance value which you can set, allowing for a range of values either side to trigger a corresponding event. For instance, if the tolerance was 10, 10 degrees either side of the degrees of the actual position (relative to the starting point) would trigger the event in question.

- **Move To Next Point** – This corresponds to a single heating rotation (normally in the positive direction).

- **Move to Prev Point** – This corresponds to a single cooling rotation (normally in the negative direction).

- **Reset Pin Location** – This resets the location of the gauge hand/pin to the starting position.

- **Final Pin Location** – This moves the location of the gauge hand/pin to the final (heat rotation) position.

- **Min Location** – This moves to the location of the first cool rotation point (in other words, the minimum location of the scale).

- **Last Movement** - Displays the latest movement (Next, Previous, Default, Final or Min Points).

### Repetition Features

- **Fire/Ice Calls (0-50)** – Determines the number of times a heat or cool rotation happens in succession.
- **Remaining Fire/Ice Calls (0-50)** – The real-time number of heat or cool rotations to do after the current one.
- **Prev/Current/Next Stop** – Displays the previous, current and next rotation points when factoring in repetition.

### Scale Features

- **Equal Heat/Cool Points (0-50)** – For this feature, you specify a number of equal proportions in which the heat or cool scale can be divided into. If this value is 0, the custom points below are used, otherwise this feature overrides them with points equally spaced apart based on a value for each scale. For each scale, there is also an end point (20–360 in degrees) which determines the size of the scale.

- **Heat/Cool Rotation Points** – Allows for the custom setting of points to rotate to along the way (in degrees). The first heat rotation point corresponds to the start point and the final heat point marks the last point the device can be heated to. The first cool rotation point is the furthest point the device can be cooled to, which can be the same as the start point. Note that these settings are overridden by the Equal Heat/Cool Points feature. These points can also be negative, but may not work as expected in some cases.

- **Prev/Current/Next Rotation Point** – Displays the literal previous, current and next rotation points without factoring in repetition.

### Test Features

- **Auto Cool Delay (0-100)** – Sets the delay in seconds for autocooling to trigger.

- **Auto Cool On** – Sets whether the autocooling is currently happening or not.

- **Auto CoolTrigger On** – Sets whether autocooling is triggered or not.

- **Instant Rotation** – Allows for rotations to happen at the fastest possible speed, akin to teleporting.

- **Run Time Reposition** – Allows for the custom rotation points to be adjusted, and for them to adapt to the new points after the next rotation. Currently not functional for cooling points.

- **Heat Only Scale** – if turned on, ignores the cool rotation points and uses the heat rotation points for when cooling happens.

- **Starting Position/Rotation** – Allows the overriding of the starting position and starting rotation with Euler angles, respectively, if turned on.

## [Link to Script File](https://github.com/Smash-Keyboard-Studios/Meltdown/blob/Master/MeltdownUnity/Assets/Scripts/Puzzle%20Elements/Steam%20Generator/GaugeIndicator.cs)

## Features to Implement
- none

## Suggestions
- write here

Feel free to change any variables from private to public and vice versa (bearing in mind some combinations aren't logically valid for structs).