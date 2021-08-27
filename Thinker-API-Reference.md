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


`/devices/{id}/reports/last`
* `GET` returns current data from bit device
* `POST` uploads last bit device measurements 

