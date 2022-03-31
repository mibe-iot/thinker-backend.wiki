# Thinker API Reference
Based on REST API

## Endpoints
### Devices
`/devices`
* `GET` return list of devices
* `POST` register new device (also bit device register their own type)

`/devices/{id}`
* `GET` gets status, IP address and etc.
* `PATCH` sets description, name
* `DELETE` delete device

`/devices/{id}/reports?page&size`
* `GET` returns collected information from selected bit device
* `POST` uploads last bit device measurements 

`/devices/{id}/reports/last`
* `GET` returns current data from bit device

## Data models
### DeviceActionsDataModel
DeviceActionsDataModel is being used to share actions from device to thinker

* `deviceId` - id of the device
* `deviceClass` - specific device class. Identifier of the device's model if it exists at all.
* `actions` - an array of supported actions. Each action sent in this list can be triggered by user.
* `--->action` - object that contains action name. This value will be used to trigger action.
* `reportTypes` - array of supported report types. Unique for each device

``` json
{
    "deviceId": "String",
    "deviceClass": "String",
    "actions": [
        {"name": "String"}
    ],
    "reportTypes": [
        "String"
    ]
}
```

### DeviceReportModel
Represents distinct device report

* `reportType` - type of the report. Can be any string, but for proper work must be among shared `reportTypes`. [See DeviceActionsDataModel (#DeviceActionsDataModel).
* `reportData` - key-value stored report data. Can be with absolutely any content. But if you support device class, than you should stick to the documented reportData format, so it will render on UI properly.
``` json
{
    "reportType": "String",
    "reportData": {
        "key": "value"
    }
} 
```