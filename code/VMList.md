# VMList



Opens a websocket and puts virtual machine list and updates in it

## Format
| Property       | Value       |
| -------------- | ----------- |
| path           | `/vmlist`   |
| arguments      | None        |
| authentication | user, admin |

This methods puts initial JSON entries for every VM (initial format) and a JSON entry for every change (change format)

# Initial entry format
```json
{
  "uuid": "1547839e-3f52-48d0-ae71-a5110bbfd64a",
  "power_state": "Running",
  "type": "initial",
  "ref": "OpaqueRef:e2311915-7c8f-8bde-ea44-915933329768",
  "access": [
    {
      "userid": "users/3",
      "access": [
        "all"
      ]
    }
  ],
  "network": [
    "920b8d47-9945-63d8-4b04-ad06c65d950a"
  ],
  "name_label": "Create from Utility",
  "disks": [
    "fb9c2649-5110-47e0-9d90-e77ada2d99ad"
  ]
}
```
## Initial fields description
`type` is either `initial` or `add`
### uuid : string
**UNIQUE** virtual machine ID. Does not change from session to session
### ref : string
**UNIQUE** virtual machine ID. Contrary to `uuid`, it _may_ change from session to session. Currently not used by API methods

## name_label : string
Human-readable virtual machine name

## network : array of strings
Array of **Network** *uuids*, connected to this
machine

## disks : array of strings
Array of **VDI** *uuids* connected to this machine

## access : array of AccessObjects
Array of objects with the following fields:

### AccessObject

| Field  | Type   | Description                                                                 |
| ------ | ------ | --------------------------------------------------------------------------- |
| userid | string | **unique** user id. Begins with `user` or `group` depending on account type |
| access | array  | Array of *[access rights](AccessRights)*                                    |

# Change entry format
This example represents a moment after the maachine is halted
```json
{
  "old_val": {
    "uuid": "1547839e-3f52-48d0-ae71-a5110bbfd64a",
    "power_state": "Running",
    "ref": "OpaqueRef:e2311915-7c8f-8bde-ea44-915933329768",
    "access": [
      {
        "userid": "users/3",
        "access": [
          "all"
        ]
      }
    ],
    "network": [
      "920b8d47-9945-63d8-4b04-ad06c65d950a"
    ],
    "disks": [
      "fb9c2649-5110-47e0-9d90-e77ada2d99ad"
    ],
    "name_label": "Create from Utility"
  },
  "new_val": {
    "uuid": "1547839e-3f52-48d0-ae71-a5110bbfd64a",
    "power_state": "Halted",
    "ref": "OpaqueRef:e2311915-7c8f-8bde-ea44-915933329768",
    "access": [
      {
        "userid": "users/3",
        "access": [
          "all"
        ]
      }
    ],
    "network": [
      "920b8d47-9945-63d8-4b04-ad06c65d950a"
    ],
    "disks": [
      "fb9c2649-5110-47e0-9d90-e77ada2d99ad"
    ],
    "name_label": "Create from Utility"
  },
  "type": "change"
}
```

## Change fields description
`type` is either `change` or `remove`

| Field     | Type                 | Description |
| --------- | -------------------- | ----------- |
| `old_val` | _initial_-like entry | Old value   |
| `new_val` | _initial_-like entry | New value. Not present if `type` is `remove`  |

## Type field
Type field is present in every entry and named `type`.
Values:
- `change` - this entry has _change_ format and the object has been changed
- `remove` - this entry has _change_ format and the object has been removed. Only `old_val` is present
- `initial` - this entry has _initial_ format and the object has been there before the socket opened
- `add` - this entry has _initial_ format and the object has just been added
