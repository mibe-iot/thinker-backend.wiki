## MQTT Endpoints
### Hello endpoint
`/mibe/actions` - references to [type](https://github.com/mibe-iot/thinker/wiki/Thinker-API-Reference#DeviceActionsDataModel)
### Reports endpoint
`/mibe/reports/${deviceIdentifier}` - references to [type](https://github.com/mibe-iot/thinker/wiki/Thinker-API-Reference#DeviceReportModel)
### Actions request endpoint
`/mibe/${deviceIdentifier}/${actionName}`

# ESP32 (DHT)
## Actions:
* temperature + humidity (+ uptime)

# ESP32 (Door)
## Actions:
* __pass-door__ -> 3s -> lock (automaticly) 
* __unlock-door__