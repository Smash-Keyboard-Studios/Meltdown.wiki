# Gauge Indicator Script

## Locations Used

### Level 3

#### Puzzle 3: The Boiler and Ice Wall

* Attached to the gauge pin on the boiler's gauge.

## Inspector Values

<h3>Week 5 Version</h3>
<table>

<tr><th colspan="2">Rotation Parameters</th></tr>
<tr><td>Heat Rotation Points</td><td>{0.0f, 70f, 140.0f, 210.0f}</td></tr>
<tr><td>Cool Rotation Points</td><td>{0.0f, 35.0f, 70.0f, 105.0f, 140.0f, 175.0f, 210.0f}</td></tr>
<tr><td>Heating Speed [Positive]</td><td>40</td></tr>
<tr><td>Cooling Speed [Negative]</td><td>40</td></tr>

<tr><th colspan="2">Location Parameters</th></tr>
<tr><td>Destination Degrees</td><td>175.0f </td></tr>
<tr><td>Move To Next Point</td><td>Off</td></tr>
<tr><td>Move To Prev Point</td><td>Off</td></tr>
<tr><td>Reset Pin Location</td><td>Off</td></tr>
<tr><td>Final Pin Location</td><td>Off</td></tr>

<tr><th colspan="2">Test-Only Rotation Parameters</th></tr>
<tr><td>Auto Cool Delay (On)</td><td>Off</td></tr>
<tr><td>Auto Cool Trigger (On)</td><td>Off</td></tr>
<tr><td>Instant Rotation</td><td>Off</td></tr>
<tr><td>Runtime Position</td><td>Off</td></tr>
<tr><td>Heat Only Scale</td><td>Off</td></tr>
</details>

</table>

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
<tr><td>Auto Cool Delay (On)</td><td>Off</td></tr>
<tr><td>Auto Cool Trigger (On)</td><td>Off</td></tr>
<tr><td>Instant Rotation</td><td>Off</td></tr></details>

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

## [Link to Script File](https://github.com/solent-group/StudioModule2024/blob/Master/StudioUnityProject/Assets/Scripts/Puzzle%20Elements/Steam%20Generator/GaugeIndicator.cs)

## Features to Implement

### Week 5 Version
* Allow Ice bullets to trigger Move to Prev Point [TRIVIAL]
* Split Rotation Points into Heating and Cooling.
* Add robustness to changing arrays during runtime.

## Suggestions
* write here