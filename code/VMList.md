# VMList



Opens a websocket and puts virtual machine list and updates in it

## Format
| Property       | Value       |
| -------------- | ----------- |
| path           | `/vmlist`   |
| arguments      | None        |
| authentication | user, admin |

This methods puts a stream of JSON entries of the following form:
```json
{
  "power_state": "Halted",
  "name_label": "test",
  "network": [
    "920b8d47-9945-63d8-4b04-ad06c65d950a"
  ],
  "disks": [
    "7194d7d6-5600-4229-969b-8a8b73c15c11"
  ],
  "access": [
    {
      "userid": "users/1",
      "access": [
        "all"
      ]
    }
  ],
  "type": "initial",
  "uuid":  "d3599245-05d2-cdd8-11b4-dcac820e90ce"
}
```

## Fields description
### uuid : string
**UNIQUE** virtual machine ID

## name_label : string
Human-readable virtual machine name

## network : array of strings
Array of **Network** *uuids*, connected to this
machine

## disks : array of strings
Array of **VDI** *uuids* connected to this machine

## access : array of AccessObjects
Array of objects with the following fiels:

### AccessObject

| Field  | Type   | Description        |
| ------ | ------ | ------------------ |
| userid | string | **unique** user id |
| access | array  | Array of *[access rights](AccessRights)*  |
