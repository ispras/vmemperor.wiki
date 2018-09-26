# VMEmperor API methods

All methods are HTTP REST API methods taking JSON payload with specified arguments as `application/json` `Content-Type`.

## Common Errors

#### Required argument not given
Return code `400`

#### Malformed JSON
Return code `500`

##### Wrong UUID
```json
{
  "status": "bad request",
  "message": "{\"message\": \"Failed to initialize object of type <TYPE> with UUID <UUID>\", \"details\": [\"UUID_INVALID\", \"<TYPE>\", \"<UUID>\"]}"
}
```
Return code `400`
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


### POST `/vminfo`
Single VM information

#### Normal response
```json
{
  "PV_drivers_up_to_date": true,
  "PV_drivers_version": {
    "build": "0",
    "major": "6",
    "micro": "80",
    "minor": "6"
  },
  "access": [
    {
      "access": [
        "all"
      ],
      "userid": "users/570e9a59-e3bd-42c5-87ee-d46b312dbfcb"
    }
  ],
  "disks": {
    "OpaqueRef:22908078-40ac-a8c2-3cb2-c5c69501a1b2": {
      "VDI": "f6a0f7fc-2ecb-4351-b668-c191e4316d16",
      "attached": true,
      "bootable": true,
      "device": "xvda",
      "mode": "RW",
      "type": "Disk"
    },
    "OpaqueRef:badd9f42-f46f-5564-24ce-ad5400a82d2e": {
      "VDI": "db199908-f133-4c7f-b06c-10ac2784ad5JSONd",
      "attached": true,
      "bootable": true,
      "device": "xvdb",
      "mode": "RO",
      "type": "CD"
    }
  },
  "domain_type": "hvm",
  "guest_metrics": "OpaqueRef:f8f19c2d-8e63-7c1a-9785-432ab81e42b2",
  "install_time": "2018-09-25T15:35:58+00:00",
  "memory_actual": "1073733632",
  "metrics": "OpaqueRef:f41de3c8-7f6e-8401-0e96-4db67cd0299a",
  "name_label": "Test VM2",
  "networks": {
    "0": {
      "MAC": "c2:ff:21:05:26:61",
      "VIF": "OpaqueRef:69daed43-3503-4592-96a2-51b0e929b161",
      "attached": true,
      "ip": "10.10.10.21",
      "ipv6": "fe80::c0ff:21ff:fe05:2661",
      "network": "920b8d47-9945-63d8-4b04-ad06c65d950a",
      "status": ""
    }
  },
  "os_version": {
    "distro": "ubuntu",
    "major": "18",
    "minor": "04",
    "name": "Ubuntu 18.04.1 LTS",
    "uname": "4.15.0-34-generic"
  },
  "power_state": "Running",
  "ref": "OpaqueRef:f297e37a-ccab-8f57-00d9-b65046fde5a3",
  "start_time": "2018-09-25T15:47:30+00:00",
  "uuid": "754ef052-1825-f54b-82db-d77ad71f7a7c"
}

```
The format is the same as a single initial record [VMList](./VMList)

#### Errors
##### Access denied
```json
{
   "status": "access denied", "message": "Unauthorized attempt (no info
  on access rights): needs privilege 'launch'"
}
```
(for now you need `launch` privilege to call `/vminfo`)




### POST `/startstopvm`
Start or stop a VM

#### Arguments

| Name     | Description                          | Required | See also            |
| -------- | ------------------------------------ | -------- | ------------------- |
| `uuid`   | Virtual machine UUID                 | Yes      | [VMList](./VMList)  |
| `enable` | `true` - start VM, `false` - stop VM | Yes      | (This is JSON bool) |
|          |                                      |          |                     |
#### Normal response
```JSON
{"status": "ok"}
```
code `200`

#### Notes

Any `enable` value besides `"False"` in any register and `false` resolves to `true`

### POST `/rebootvm`
Reboot a VM

#### Arguments

| Name     | Description                          | Required | See also            |
| -------- | ------------------------------------ | -------- | ------------------- |
| `uuid`   | Virtual machine UUID                 | Yes      | [VMList](./VMList)  |
#### Normal response
```JSON
{"status": "ok"}
```
code `200`

### GET `/tmpllist`
Get template list


#### Normal response
```json
[
  {
    "hvm": false,
    "name_label": "Ubuntu Lucid Lynx 10.04 (32-bit)",
    "os_kind": "ubuntu",
    "ref": "OpaqueRef:bc91c4f9-5f42-6f6a-5da2-1c5e413b633c",
    "uuid": "0e9d218d-03ef-49be-934a-dbc47c206957"
  },
  ...
]
```

##### Template record fields

| Name       | Type   | Description                                                                                                                                                                |     |
| ---------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| hvm        | bool   | `true` if the template has hardware-assisted virtualization enabled                                                                                                        |     |
| name_label | string | Human-readable template name                                                                                                                                               |     |
| os_kind    | string | If present, indicates that this template provides automatic installation of certain Linux distribution family. For now, only `ubuntu`, `debian` and `centos` are supported |     |
| ref        | string | Unique template ID for session (ignore it for now)                                                                                                                         |     |
| uuid           |  string      |  Unique template ID                                                                                                                                                                       |     |
