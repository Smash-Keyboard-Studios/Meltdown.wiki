# Gauge Indicator Script

## Locations Used

### Level 3

#### Puzzle 3: The Boiler and Ice Wall

* Used on the gauge pin on the boiler's gauge.

## Inspector Values

### Current (V2)

#### Rotation Parameters
* Rotation Points: {0, 35, 70, 105, 140, 175}
* Heating Speed: 40.0f
* Cooling Speed: 40.0f

#### Location Parameters
* Move To Next Point: Off (Triggered by Fire Bullets)
* Move to Prev Point: Off (Triggered by Ice Bullets)
* Reset Pin Location: Off (Triggerable)
* Final Pin Location: Off (Triggerable)

#### Test-Only Rotation Paramters 
* Auto Cool Delay (On) : Off (Triggerable)
* Auto Cool Trigger (On): Off (Triggerable)
* Instant Rotation: Off (Triggerable)

## Features to Implement

* Allow Ice bullets to trigger Move to Prev Point.
* Split Rotation Points into Heating and Cooling
