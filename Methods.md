# VMEmperor API methods

All methods are HTTP REST API methods taking JSON payload with specified arguments as `application/json` `Content-Type`.

## Common Errors

#### Required argument not given
Return code `400`

#### Malformed JSON
Return code `500`
## Login
These methods should be used for authentication. They set a cookie.

### POST `/login`

Performs authentication using external authentication source

#### Arguments
| Name       | Type   | Required |
| ---------- | ------ | -------- |
| `username` | string | Yes      |
| `password` | string | Yes      |

#### Normal response
```json
{"status": "success", "login": "provided username"}
```
 return code `200`

#### Errors

##### Wrong username/password
Return code `401`, response:
```json
{"status": "error", "message": "wrong credentials"}
```

#### POST `/adminauth`

Performs authentication using XenServer capabilities.

Arguments & response identical to `/login`


## After Login
These methods will only work with authentication cookie acquired with `/login` or `/adminauth`

### POST `/createvm`

Creates a new VM. If `os_kind` is set for a template, the automatic method of installation is chosen. `os_kind` is a hint for flavour of automatic installation that is either guessed from template's `reference-label` attribute or may be set manually in template's `other_config`. [Read more](https://github.com/pashazz/vmemperor/wiki/XenServerTemplates)

#### Arguments

| Name         | Description                                                 | Required                             | See also    |
| ------------ | ----------------------------------------------------------- | ------------------------------------ | ----------- |
| `template`   | UUID of a template to install VM from                       | Yes                                  | `/tmpllist` |
| `storage`    | UUID of a storage repository to create virtual hard disk on | Yes                                  | `/poollist` |
| `network`    | UUID of a network to attach to VM                           | Yes                                  | `/netlist`  |
| `vdi_size`   | Size of a virtual hard disk to create, in megabytes         | Yes                                  |             |
| `ram_size`   | Size of a virtual RAM allocation, in megabytes              | Yes                                  |             |
| `name_label` | Human-readable name of the virtual machine                  | Yes                                  |             |
| `hostname`   | Hostname to be set automatically                            | Automatic install                    |             |
| `mirror_url` | Installation repository URL                                 | Optional for automatic install       |             |
| `ip`         | Static IP address                                           | No for DHCP during automatic install |             |
| `gateway`    | Static IP gateway                                           | No for DHCP during automatic install |             |
| `netmask`    | Static IP netmask                                           | No for DHCP during automatic install |             |
| `dns0`       | Static IP DNS 1                                             | No for DHCP during automatic install |             |
| `dns1`       | Static IP DNS 2                                             | No for DHCP during automatic install |             |
| `username`   | Username to be set automatically                            | Automatic install                    |             |
| `password`   | Password to be set automatically                            | Automatic install                    |             |
| `fullname`   | User's full name to be set automatically                    | No                                   |             |
| `partition`  | Disk partition scheme (Documentation TODO)                  | Automatic install                                  |             |

#### Normal response
returns an async task id
```json
{
  "task": "task_uuid"
}
```
To check installation status, use `/taskstatus`


### POST `/taskstatus`

Check status of an async task

#### Argument
##### task : string
Unique task ID

#### Normal response
Task status response. For VM installation task, as folows:
```JSON
{
  "uuid": "VM UUID",
  "state": "some_vm_state",
  "message": "human readable messsage"
}
```

Here, `state` might be one of `cloned` (when a template is cloned into a VM), `installing` (OS is being installed), `installed` (OS has been installed), `failed` (Installation error),

For example, if VM network connection has been failed, it might return something like this:

```json
{
  "uuid": null,
  "state": "error",
  "message": "{\"message\": \"Failed to initialize object of type Network with UUID 920b8d47-9945-63d8-4b04-ad06c65d950: ['UUID_INVALID', 'network', '920b8d47-9945-63d8-4b04-ad06c65d950']\", \"details\": null}"
}
```

#### Errors
##### Invalid task id
Empty response, code `404`
