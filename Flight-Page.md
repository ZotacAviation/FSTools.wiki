# Information
## Discord Presence
### Connecting to the Simulator
[--Install the following--](https://fstoolsza.weebly.com/downloads.html)<br/>
FSTools.zip: Install by running *setup.exe*. Follow through the installation wizard.<br/>
XP11.FSToolsConnector.lua: Place it in your [FlyWithLua](https://forums.x-plane.org/index.php?/files/file/38445-flywithlua-ng-next-generation-edition-for-x-plane-11-win-lin-mac/) scripts folder. [FlyWithLua](https://forums.x-plane.org/index.php?/files/file/38445-flywithlua-ng-next-generation-edition-for-x-plane-11-win-lin-mac/) is required.<br/>
<br/>
Once these are installed, just run your simulator and the main program and you're ready to roll.

### Connecting a Flight Plan
**Discord Presence will not display flight information without your simulator and a loaded flight plan.**

To connect a flight plan manually:
1. Make sure any active flight plans are unloaded (when the *Load FP* button is visible).
2. Empty all callsign input boxes.
2. Fill in all input boxes in the rows **above** the *Load FP*/*Unload FP* and *Reset Flight* buttons.
3. Click *Load FP*.

To connect a flight plan via [VATSIM](https://www.vatsim.net/):
1. File (or pre-file) a flight plan on the VATSIM network.
2. Enter your callsign into the callsign input box.
3. Press enter (or click *Load FP*).

### Resetting the Flight Stage
When one clicks the *Reset Flight* button, the flight stage and statuses will reset. Active flight plans will remain active, and existing landing rates will remain.

### Skipping the Active Flight Stage
Double click the green text displaying the active flight stage to skip to the next average flight stage. This feature is also implemented in the [Popout Window]. This shall be used only when your flight stage is stuck, as flight stages are automatic.

## Calculations
### Changeable Values
A negative without a number can invert the default value.<br/>
**Field Elev (Field Elevation):** 0 when empty **|** Double-click the unit to switch units<br/>
**Baro (Barometer):** 29.92 when empty **|** Use a decimal for _inhg_ and hundreds for _hpa_<br/>
**Temp (Temperature):** 22.5°C when empty **|** Double-click the unit to switch units<br/>
### Pressure & Density Altitudes
Requires field elevation, barometer, and temperature.