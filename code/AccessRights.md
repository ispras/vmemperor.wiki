<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
# Table of Contents

- [Access rights (capabilities) overview](#access-rights-capabilities-overview)
  - [Types of Users on Possessing Resources](#types-of-users-on-possessing-resources)
  - [See also](#see-also)
- [Actions on all objects](#actions-on-all-objects)
- [Actions on VMs and Templates](#actions-on-vms-and-templates)
  - [Actions on both](#actions-on-both)
  - [Actions on VM](#actions-on-vm)
  - [Actions on Template](#actions-on-template)
- [Actions on VDI](#actions-on-vdi)
- [Actions on Networks](#actions-on-networks)
- [Actions on SRs](#actions-on-srs)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Access rights (capabilities) overview
Each XenServer infrastructure object is associated with a set of "access rights" that determine if an user of a system can perform a certain mutation with it.
They are located in the `other_config field` under `vmemperor` key. The structure is as follows:

```json
{"access":
  {"AUTHENTICATOR_NAME":
     {"USER_ID1": ["action1", "action2", "action3"],
      "USER_ID2": ["ALL"],
      ...
     }
  }
}    
```

Here, `AUTHENTICATOR_NAME` is taken from current authenticator's class name,
`USER_ID1` and `USER_ID2` are user identifiers.

A user identifier starts with `users/` if it's an user, and with `groups/` if it's a group. (This is done for compatibility with authentication systems where a collision between user name and group name is possible). After that, an ID retrieved from an external authentication system is located.

`action1`, `action2`, `action3`, are actions that describe mutations possible for user to execute on this object.
`ALL` is a special action that allows a user to execute every mutation on an object.
## Types of Users on Possessing Resources

| Type             | Description                                                                |
|:---------------- |:-------------------------------------------------------------------------- |
| **regular user** | Has been granted a limited number of actions ("USER_ID1" in example above) |
| **owner**        | Can perform any action, set **main owner**, can't *reset* **main_owner**   |
| **main owner**   | One of owners against whom the quota is calculated                         |
| **administrator**                 |                  Owner of everything, can reset **main owner** (i.e. strip the resource of any quotes by setting it to **None**)                                                          |

## See also
`ACLXenObject.check_access` (Python code) on access checking

# Actions on all objects

| Name    | Description                             |
|:------- |:--------------------------------------- |
| destroy | Delete an object                        |
| rename  | change name or description of an object |

# Actions on VMs and Templates
## Actions on both

| Name                   | Description                                                                   |
|:---------------------- |:----------------------------------------------------------------------------- |
| changing_memory_limits | Change RAM settings                                                           |
| change_VCPUs           | Change VCPU settings                                                          |
| change_domain_type     | Change Xen domain type (dubbed as **VM virtualization mode** in the frontend) |

## Actions on VM
| Name            | Variations                    | Description                                                                                                                                       |
|:--------------- |:----------------------------- | ------------------------------------------------ |
| shutdown        | hard_shutdown, clean_shutdown | VM shutdown (hard, clean). [Overview](./Quickstart#Overview-tab) screen performs `hard_shutdown`; [VM List](./Quickstart#VMs) performs `shutdown` |
| suspend         |                               | VM suspend                                                                                                                                        |
| resume          |                               | Resume after a `suspend`                                                                                                                          |
| reboot          | hard_reboot, clean_reboot     | VM reboot (hard, clean). [Overview](./Quickstart#Overview-tab) screen performs `hard_reboot`; [VM List](./Quickstart#VMs) performs `reboot`       |
| pause           |                               | Pause a VM                                                                                                                                        |
| unpause         |                               | Unpause a VM                                                                                                                                      |
| start           |                               | Start a VM                                                                                                                                        |
| snapshot        |                               | Make a snapshot                                                                                                                                   |
| revert          |                               | Revert a snapshot                                                                                                                                 |
| launch_playbook |                               | Launch a playbook on this VM                                                                                                                      |
| VNC             |                               | View VNC (Remote desktop)                                                                                                                         |
| attach_network  |                               | Attach a network                                                                                                                                  |
| attach_vdi      |                               | Attach a disk                                                                                                                                                  |

## Actions on Template
| Name                      | Description                                                   |
|:------------------------- |:------------------------------------------------------------- |
| change_install_os_options | Change automatic install options (Distribution, version, etc) |
| **create_vm**             | Create a VM with this template                                |
| clone                     | Clone this template                                           |

# Actions on VDI
| Name | Description                                                    |
|:---- |:-------------------------------------------------------------- |
| **plug** | Connect a VDI onto any VM user has an **attach_vdi** action granted on|

# Actions on Networks
| Name      | Description                                                                    |
|:--------- |:------------------------------------------------------------------------------ |
| **attaching** | Connect a network onto any VM user has an **attach_network** action granted on |

# Actions on SRs
| Name       | Description                     |
| ---------- | ------------------------------- |
| **vdi_create** | User can create VDIs on this SR |
