<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
# Table of Contents

- [Quota Setup](#quota-setup)
    - [NB: If a user can't perform an action, be sure that it is granted to them. Check Access Rights to see action list.](#nb-if-a-user-cant-perform-an-action-be-sure-that-it-is-granted-to-them-check-access-rights-to-see-action-list)
- [VMs](#vms)
- [View properties of a VM](#view-properties-of-a-vm)
  - [Overview tab](#overview-tab)
    - [Running Playbooks](#running-playbooks)
  - [Resources tab](#resources-tab)
  - [VNC tab](#vnc-tab)
  - [Snapshots tab](#snapshots-tab)
  - [Storage tab](#storage-tab)
  - [Networks tab](#networks-tab)
  - [Access tab](#access-tab)
- [Templates](#templates)
- [View properties of a Template](#view-properties-of-a-template)
  - [Overview tab](#overview-tab-1)
  - [Access tab](#access-tab-1)
- [Create VM](#create-vm)
      - [1](#1)
- [View History of Events](#view-history-of-events)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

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

# View properties of a VM
## Overview tab
![image.WOX33Z](./assets/image.WOX33Z.png)

You can open VM properties screen by double-clicking on a table row. Here you can do all sorts of actions with the VM. To rename or edit description double-click on the corresponding label.


### Running Playbooks


Here, you can run **playbooks** but you need to have an IP detected to do it (will be shown on the right pane).

Moreover, you'll need a *VMEmperor public key[<sup>1</sup>](#1) authorized on the virtual machine. If you used VMEmperor auto installation feature, that'd be added for you, but otherwise add it to your VM manually (or ask your administrator to do it).

## Resources tab

![image.FL363Z](./assets/image.FL363Z.png)

Here, a [**main owner**](./AccessRights#Types_of_Users_on_Possessing_Resources) is a user against whom the quota is calculated. Mind you, the quota on disk usage is calculated against VDI objects so you need to go to Storage tab to change disk owners. Only administrator and owners can change main owner.

Here you can change Xen domain type, # of VCPUs at startup, Maximum number of VCPUs (this number is relevant for [Quota](#Quota-Setup)) and RAM settings. Here, static maximum is relevant for RAM [Quota](#Quota-Setup).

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

**[Look for access rights description here](./AccessRights#Actions_on_all_objects)**

# Templates

To view Templates list, click on "Templates" in the header pane:
![image.KIFH4Z](./assets/image.KIFH4Z.png)

Template list looks similar to the [VM list](#VMs)

![image.50R63Z](./assets/image.50R63Z.png)

Here, the templates not set up for unattended installation are listed in **red**. The templates set up for unattended installation but without repository URL and/or architecture provided are listed in **yellow**. Lastly, ready-to use templates colored **green**.
**NB: All templates could be used with manual installation (using ISO images)**

# View properties of a Template


## Overview tab
![image.NHFZ3Z](/assets/image.NHFZ3Z.png)

Here you can clone a template and set up auto installation parameters.

**Do not use HTTPS mirrors, prefer HTTP instead.**

If you are setting up a Debian/Ubuntu auto-installation, input a **release codename** (e.g. *wheezy*, *bionic*) into "Release" field.

The repository URL should have a form of:

`http://mirror.yandex.ru/ubuntu/` (ensure there are `dists` and `pool` in specified URL)


If you are setting up a CentOS/RedHat auto-installation, input an **OS Version** into "Release" field.

The repository URL should have a form of:

`http://mirror.yandex.ru/centos/` (ensure there is a directory with a name of your **OS Version** in specified URL: e.g. `http://mirror.yandex.ru/centos/5` exists for this case).

Once you specify **architecture** and **Release** your repository URL is adjusted accordingly.

**It is recommended to use PV template clones for setting up unattended installations**.

## Access tab
As in VM.

# Create VM
Press **Create VM** on the header pane. The following screen will be opened:

![image.JWK93Z](./assets/image.JWK93Z.png)

Here you can see Xen software version info and some stats, updated in realtime. Press **Create VM** to open the following screen:
![image.B5F03Z](./assets/image.B5F03Z.png)

Here you'll be prompted to choose a [**main owner**](./AccessRights#types-of-users-on-Possessing-Resources) of both the new VM and VDI. Once you choose a pool, the form will extend and you'll be prompted to set **Template**, **Storage repository**, **Network**, and **VM name and description**:
![image.FAU83Z](./assets/image.FAU83Z.png)

You have two options on installation method: **manual** (default) and **unattended**. If the template you've chosen supports **auto-installations** (i.e. unattended, coloured *green* in [Templates List](#Templates), then the "Unattended installation" checkbox becomes active:

![image.QV573Z](./assets/image.QV573Z.png)

**NB: Templates with *create_vm* action granted are listed here exclusively**
**NB: Storage repositories with *create_vdi* action granted are listed here exclusively**
**NB: ISO images with *plug* action granted and their respective storage repository currently attached are listed here exclusively**
**NB: Networks with *attaching* action granted are listed here exclusively**

Once you check "Unattended installation" checkbox, you'll be prompted to input user credentials and network settings:

![image.3Q963Z](./assets/image.3Q963Z.png)

VMEmperor will use the user you created here to access your VM if you'd ever use [Ansible playbooks](./Ansible). This user will have a no-password `sudo` access.

**Once you've filled all required fields, you can create a VM as "Create" button becomes active**:

![Install](./assets/install.png)

Click **Create** to begin installation process. The create button will be substituted with two buttons:

![Go back](./assets/goback.png)
Here you can click **Go back & create another VM** and create another VM (in fact, bring the **Create** button back) or click **View installation progress** to view if there are any errors with your VM installation. If you've exceeded the quota, it'd be reflected there.

If there is no errors, you can go to  [VM settings](./#View-properties-of-a-VM) as well as template settings   from there (click on **VM** or a VM name underneath):
![Install progress](./assets/installprogress.png)


#### 1
see  [`/configs/config.ini` `ansible_pubkey` setting](./Home#Configuration)


# View History of Events
To view history of events, click on "History" on the header pane:
![image.G7MG4Z](/assets/image.G7MG4Z.png)

Here you can choose a date range of events you'd wish to look into - press the right gray button:
![image.W3KA4Z](/assets/image.W3KA4Z.png)

A calendar will be opened:

![image.SMZV3Z](/assets/image.SMZV3Z.png)

Also you can press **Show live events** to stay tuned on the events currently occurring on a server.

**NB: A user may view the events of type that was previously granted to them**.
