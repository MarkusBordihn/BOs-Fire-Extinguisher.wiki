# Fire Alarm

To protect your house from fire, there are different types of fire alarms available.

## Fire Alarm Siren

![Fire Alarm Siren](images/screenshots/fire_alarm_siren.png)

The fire alarm siren is the standard fire alarm. It will emit a loud sound when it is powered by
redstone.

<details>
   <summary>Crafting Recipe</summary>
   <img src="images/recipes/recipe_fire_alarm_siren.png">
</details>

## Fire Alarm Bell

![Fire Alarm Bell](images/screenshots/fire_alarm_bell.png)

The fire alarm bell is the retro-themed fire alarm. It will emit a loud sound when it is powered by
redstone.

<details>
   <summary>Crafting Recipe</summary>
   <img src="images/recipes/recipe_fire_alarm_bell.png">
</details>

## Fire Alarm Switch

![Fire Alarm Switch](images/screenshots/fire_alarm_switch.png)

The fire alarm switch is a switch that can be placed on the wall. It can be used to turn on/off the
fire alarm. It will act like a lever and will provide a redstone signal when it is turned on.

<details>
   <summary>Crafting Recipe</summary>
   <img src="images/recipes/recipe_fire_alarm_switch.png">
</details>

## Smoke Detector

![Smoke Detector](images/screenshots/smoke_detector.png)

The smoke detector is a device that can be placed on the ceiling. It will emit a redstone signal
when it detects smoke.

<details>
   <summary>Crafting Recipe</summary>
   <img src="images/recipes/recipe_fire_alarm_smoke_detector.png">
</details>

### Status of the Smoke Detector

The smoke detector has 3 different states:

- **Green**: The smoke detector is calibrated and does not detect any smoke.
- **Orange**: The smoke detector is not calibrated and does not detect any smoke.
- **Red**: The smoke detector is calibrated and detects smoke.

### Placing the Smoke Detector

If you place the smoke detector on the ceiling, it needs some time to calibrate itself. During this
time, the smoke detector will not detect any smoke and will flash orange.

### Detecting Smoke

If the smoke detector detects smoke, it will flash red, emit a piep and a redstone signal. This
signal will be turned off when the smoke detector does not detect smoke anymore.

![Smoke Detector in Action](images/screenshots/smoke_detector_active.png)

### Silent Mode

There is a silent smoke detector available. It will not emit any sound when it detects smoke.

## Fire Sprinkler

![Fire Sprinkler](images/screenshots/sprinkler_active.png)

The fire sprinkler is a device that can be placed on the ceiling and activated by redstone signal.
It will extinguish fires in a specific radius and shows a water particle effect.

<details>
   <summary>Crafting Recipe</summary>
   <img src="images/recipes/recipe_fire_sprinkler.png">
</details>

### Placing the Fire Sprinkler

If you place the fire sprinkler next to a smoke detector, it will be automatic activated if the
smoke detector detects smoke. Additionally, you can activate the fire sprinkler by any redstone
signal from a redstone torch, a lever, a button, a pressure plate, ...
