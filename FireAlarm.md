# Fire Alarm

The mod adds several fire alarm blocks.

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

### Fire Alarm Call Point (EU) and Push Button (Japan)

![Fire Alarm Control Panel and Call Point (EU)](images/screenshots/fire_alarm_control_panel.png)

The EU call point and the Japanese push button work like the fire alarm switch and only look
different. Once pressed, they stay active until they are pressed again or a fire alarm control panel
in range is reset.

![Japanese Push Button triggering the alarm](images/screenshots/fire_alarm_switch_jp_active.png)

| Result                         | Shapeless ingredients            |
|--------------------------------|----------------------------------|
| Fire Alarm Call Point (EU)     | Fire Alarm Switch + Glass Pane   |
| Fire Alarm Push Button (Japan) | Fire Alarm Switch + Stone Button |

Both variants can be crafted back into a fire alarm switch.

## Fire Alarm Light

![Fire Alarm Light on wall, ceiling and floor](images/screenshots/fire_alarm_light.png)

The fire alarm light flashes red while it is powered by redstone or triggered by a fire alarm
control panel. It can be placed on walls, ceilings and floors, and emits a redstone signal while it
is active.

| Recipe | Key                        |
|--------|----------------------------|
| ` G `  | G = Red Stained Glass Pane |
| `GRG`  | R = Redstone Lamp          |
| ` I `  | I = Iron Ingot             |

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

If the smoke detector detects smoke, it will flash red, beep and emit a redstone signal. This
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

If you place the fire sprinkler next to a smoke detector, it will be activated automatically when
the smoke detector detects smoke. Any other redstone signal, such as a redstone torch, lever, button
or pressure plate, also activates it.

## Fire Alarm Control Panel

![Alarm network triggered by an EU call point](images/screenshots/fire_alarm_network_active.png)

The fire alarm control panel connects the alarm devices around it without redstone wiring. When a
fire alarm switch, call point or smoke detector in range activates, the panel turns on all bells,
sirens, lights and sprinklers in range. A redstone signal into the panel triggers the alarm as well.
The panel is placed on a wall and emits a redstone signal while the alarm is active, so it can also
drive your own redstone circuits.

Right-click the active panel to reset it. This turns the alarm off and releases all pressed
switches and call points in range.

| Recipe | Key            |
|--------|----------------|
| `III`  | I = Iron Ingot |
| `IGI`  | G = Glass Pane |
| `IRI`  | R = Redstone   |

### Configuration

| Option                             | Default | Description                                             |
|------------------------------------|---------|---------------------------------------------------------|
| `fireAlarmControlPanelRadiusX/Y/Z` | 16/8/16 | Range of the panel in blocks around it.                 |
| `fireAlarmControlPanelLatching`    | false   | Keep the alarm active until the panel is reset by hand. |
