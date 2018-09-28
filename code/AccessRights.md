# Access rights (capabilities)
##enum of strings

### launch
#### available methods
- start/stop VM
- get VM info
- see install status
- get VNC console

### attach
#### available methods
- attach/detach iso


### destroy
#### available actions
- destroy vm

### all
user can do everything with a VM

## Access entry example
```json
   "access": [
      {
        "access": [
          "all"
        ],
        "userid": "users/570e9a59-e3bd-42c5-87ee-d46b312dbfcb"
      }
    ]
```

`access` entry is a list of dicts, each of those has two keys:

`access`: list of granted rights (capabilities)
`userid`: User or group ID. User ID starts with `users/<USER ID>`, group ID starts with `groups/<GROUP ID>`

## See also
`ACLXenObject.check_access` on access checking
`VMAbstractHandler` on VM methods handling


## Todo
Make quotas akin to access rights
