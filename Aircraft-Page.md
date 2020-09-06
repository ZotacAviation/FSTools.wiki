# Information
## Aircraft
### Importing an Aircraft Type
When adding an aircraft type, users are able to select several properties for that type. This program uses the same format as [SimToolKitPro](https://simtoolkitpro.co.uk/) to import aircraft types (_.airframe_ files). To use these types in a fleet, see [FleetPage](https://github.com/ZotacAviation/FSTools/wiki/Fleet-Page/).

#### Errors
- '{directory}' doesn't have enough information: Both (_acdata_ and _sbprofileid_) or (_icao_, _text_, or _value_) are missing.<br/>
- '{directory}' already exists: _value_ already exists<br/>
- '{directory}' contains values with invalid characters: _icao_, _text_, or _value_ must be a letter from A-Z, ".", or " ". Duplicate "."'s or " "'s are prohibited. _text_ has more leaniency.<br/>

### Removing an Aircraft Type
Hover over the entry. Double click the red _X_. It is there to prevent you from accidentally deleting your entries.

### Clearing All Custom Aircraft Types
To remove all custom aircraft types from FSTools, delete _AppData/Roaming/FSTools/aircraft.txt_.