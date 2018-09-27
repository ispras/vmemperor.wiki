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
| uuid       | string | Unique template ID                                                                                                                                                         |     |

### GET `/poollist`
List of all pools, hosts and their capabilities

#### Example
```JSON
[
  {
    "networks": [
      {
        "uuid": "920b8d47-9945-63d8-4b04-ad06c65d950a",
        "name_label": "Pool-wide network associated with eth0"
      },
      {
        "uuid": "9d7f44b3-56c4-04ee-8088-e35f9ecedc19",
        "name_label": "second net"
      }
    ],
    "storage_resources": [
      {
        "uuid": "88458f94-2e69-6332-423a-00eba8f2008c",
        "name_label": "Local storage (Available 558 GB)"
      }
    ],
    "hdd_available": 558.404296875,
    "host_list": [
      {
        "name_label": "emperordev",
        "resident_VMs": [
          "OpaqueRef:534dc785-f818-cd62-0d94-2da05796db77"
        ],
        "software_version": {
          "product_version": "7.2.0",
          "product_version_text": "7.2",
          "product_version_text_short": "7.2",
          "platform_name": "XCP",
          "platform_version": "2.3.0",
          "product_brand": "XenServer",
          "build_number": "release/falcon/master/8",
          "hostname": "f7d02093adae",
          "date": "2017-05-11",
          "dbv": "2017.0517",
          "xapi": "1.9",
          "xen": "4.7.2-2.2",
          "linux": "4.4.0+10",
          "xencenter_min": "2.7",
          "xencenter_max": "2.7",
          "network_backend": "openvswitch",
          "db_schema": "5.120"
        },
        "cpu_info": {
          "cpu_count": "4",
          "socket_count": "1",
          "vendor": "GenuineIntel",
          "speed": "3093.038",
          "modelname": "Intel(R) Core(TM) i3-2100 CPU @ 3.10GHz",
          "family": "6",
          "model": "42",
          "stepping": "7",
          "flags": "fpu de tsc msr pae mce cx8 apic sep mca cmov pat clflush acpi mmx fxsr sse sse2 ht syscall nx lm constant_tsc arch_perfmon rep_good nopl nonstop_tsc eagerfpu pni pclmulqdq monitor est ssse3 cx16 sse4_1 sse4_2 popcnt xsave avx hypervisor lahf_lm arat epb pln pts dtherm xsaveopt",
          "features": "1d9ae3bf-bfebfbff-00000001-28100800",
          "features_pv": "17c9cbf5-94b82203-2191cbf5-00000003-00000001-00000000-00000000-00000000-00000000",
          "features_hvm": "17cbfbff-95ba2223-2993fbff-00000003-00000001-00000000-00000000-00000000-00000000"
        },
        "memory_total": 24493.37109375,
        "memory_free": 21992.6015625,
        "live": true,
        "memory_available": 21962.97265625
      }
    ],
    "url": "http://10.10.10.18:80/",
    "description": "testing",
    "uuid": "9e104b41-7211-2542-49ad-33b6c1958428",
    "templates_enabled": [
      {
        "hvm": false,
        "name_label": "Ubuntu Lucid Lynx 10.04 (32-bit)",
        "os_kind": "ubuntu",
        "ref": "OpaqueRef:bc91c4f9-5f42-6f6a-5da2-1c5e413b633c",
        "uuid": "0e9d218d-03ef-49be-934a-dbc47c206957"
      },
      ...
    ]
  }
]
```
#### Description
List of pools, and each of them have the following keys

##### `networks`
List of all available networks in the form of their `uuid` (unique id) and `name_label` (name)

##### `storage_resources`
List of all available storage resources to create new virtual block devices on in the for of their  `uuid` (unique id) and `name_label` (name). `name_label` also contains free space Available

##### `hdd_available`
Free storage space available on this pool (in GB, float)

##### `host_list`
List of all hosts in this pool. See "host_list description" below

##### `url`
XenAPI URL (doubt we really need to expose it)

##### `description`
Pool description (human-readable)

##### `uuid`
Pool unique ID

##### `templates_enabled`
List of all templates that are available for use in installation process. This list is identical to `/tmpllist`. Template is enabled, if it has `vmemperor` tag set.


#### `host_list` description
`host_list` is a list with a record for each host in a pool.

The record has the following fields:

| Name               | Description                                                                            |
| ------------------ | -------------------------------------------------------------------------------------- |
| `name_label`       | host name (human-readable)                                                             |
| `resident_VMs`     | list of all refs of VMS on current host. See `ref` field in [VMList](./VMList)         |
| `software_version` | XenServer product version (the keys are self-explanatory)                              |
| `cpu_info`         | host CPU information (count, vendor, model, flags,...)                                 |
| `memory_total`     | Total amount of RAM available on this host, in megabytes                               |
| `memory_free`      | Total amount of free RAM available on this host, in megabytes                          |
| `memory_available` | Total amount of free RAM available *for VM usage right now* on this host, in megabytes |
| `live`             | `true` if this host is up, `false` otherwise                                           | 
