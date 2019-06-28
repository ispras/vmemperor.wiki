# Quota Setup

There's no quota restrictions for users by default but you can set it. To do that, press **Quotas** on the header pane:

![image.5CLB4Z](./assets/image.5CLB4Z.png)

Start typing the username in the combobox in the form opened:
![image.OYL13Z](./assets/image.OYL13Z.png)

If you choose **any**, you'd be editing a public quota - a quota on resources visible for everyone as **any** is a special group that everyone is a member of.

![image.ZPO63Z](/assets/image.ZPO63Z.png)

You can set restrictions on VM count,  total VDI size, total RAM size and VCPU count (the latter two quotas are counted off the running and paused VMs only).

### NB: If a user can't perform an action, be sure that it is granted to them. Check [Access Rights](./AccessRights) to see action list.

# VMs



When an administrator logs into a VMEmperor instance with their password they have access to every resource available on the server (thus on the first login they'll see the existing VMs, if created; though no info on who created them is saved)
![image.327F4Z](./assets/image.327F4Z.png)

Buttons on the top left are corresponding to the "Start", "Stop", "Pause", "Suspend" and "Change access rights" actions respectively.
The table consists of four self-descriptive columns. IPs will be shown if the VM has Xen Guest Additions installed.

# View properties of the VM
## Overview tab
![image.WOX33Z](./assets/image.WOX33Z.png)

You can open VM properties screen by double-clicking on a table row. Here you can do all sorts of actions with the VM. To rename or edit description double-click on the corresponding label.


### Running Playbooks


Here, you can run **playbooks** but you need to have an IP detected to do it (will be shown on the right pane).

Moreover, you'll need a *VMEmperor public key[<sup>1</sup>](#1) authorized on the virtual machine. If you used VMEmperor auto installation feature, that'd be added for you, but otherwise add it to your VM manually (or ask your administrator to do it).

## Resources tab

![image.FL363Z](./assets/image.FL363Z.png)

Here, a [**main owner**](./AccessRights#Types_of_Users_on_Possessing_Resources) is a user against whom the quota is calculated. Mind you, the quota on disk usage is calculated against VDI objects so you need to go to Storage tab to change disk owners. Only administrator and owners can change main owner.

Here you can change Xen domain type, # of VCPUs at startup, Maximum number of VCPUs (this number is relevant for [Quota](#Quota_Setup)) and RAM settings. Here, static maximum is relevant for RAM [Quota](#Quota_Setup).

Cores per socket setting allows to make multicore multiprocessor configurations. If you have 4 VCPUs and 2 cores per socket, it means that the configuration is 2 dual-core processors.

## VNC tab
![image.L5NE4Z](./assets/image.L5NE4Z.png)

You can connect to remote desktop using VNC tab.

## Snapshots tab

![image.M3A93Z](./assets/image.M3A93Z.png)

Here you can create a snapshot, revert it (press Revert button in a relevant row) and delete them (select snapshots) and then press the red button on the right.

## Storage tab

![image.UAB53Z](./assets/image.UAB53Z.png)

Here you can connect / disconnect a disk to a VM. To navigate to the disk properties screen, double-click on it in the table. To detach, select the relevant disks and press Detach - it'll be active once something is selected.

## Networks tab

![image.54SC4Z](./assets/image.54SC4Z.png)

You can manage networks from there. As well as with the Storage tab, double-click on the network to navigate to its properties.

## Access tab

This tab allows to look who can do what with the object.

The tab has the same interface for all types of infrastructure objects:
![image.9O813Z](./assets/image.9O813Z.png)

On the left pane you'll see the list of actions granted for the user selected on the right pane. The special tab named **You** combines all actions delegated to you and all your groups. If **you** are the owner, you can make the other user an owner (**Make Owner**) as well as grant a limited number of **actions** to other *users* or *groups*.

Tabs other than **you** contain a list of actions available to that user. Once you grant actions to a new user, a new tab on the right pane immideately.


# Templates

___
#### 1
see  [`/configs/config.ini` `ansible_pubkey` setting](./Home#Configuration)
