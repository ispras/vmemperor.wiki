# Quota Setup

There's no quota restrictions for users by default but you can set it. To do that, press **Quotas** on the header pane:

![image.5CLB4Z](./assets/image.5CLB4Z.png)

Start typing the username in the combobox in the form opened:
![image.OYL13Z](./assets/image.OYL13Z.png)

If you choose **any**, you'd be editing a public quota - a quota on resources visible for everyone as **any** is a special group that everyone is a member of.

![image.ZPO63Z](/assets/image.ZPO63Z.png)

You can set restrictions on VM count,  total VDI size, total RAM size and VCPU count (the latter two quotas are counted off the running and paused VMs only).

# Selecting VMs for performing actions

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



___
#### 1
see  [`/configs/config.ini` `ansible_pubkey` setting](./Home#Configuration)
