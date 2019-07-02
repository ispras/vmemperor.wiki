<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
# Table of Contents

- [VMEmperor Ansible Playbook Configuration](#vmemperor-ansible-playbook-configuration)
  - [`vmemperor.conf` parameters](#vmemperorconf-parameters)
    - [name (string)](#name-string)
    - [description (string)](#description-string)
    - [playbook (string)](#playbook-string)
    - [inventory (string; optional)](#inventory-string-optional)
    - [requires (dictionary, optional)](#requires-dictionary-optional)
    - [variables (dictionary, optional)](#variables-dictionary-optional)
      - [Keys](#keys)
      - [Value structure](#value-structure)
      - [Variable types](#variable-types)
      - [type `option`](#type-option)
      - [`options` keys' values](#options-keys-values)
  - [`vmemperor.conf` Example](#vmemperorconf-example)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# VMEmperor Ansible Playbook Configuration


Put your Ansible playbooks in your Ansible playbook location (default: `./ansible`), one playbook per one subdirectory.

In each of Ansible playbook subdirectories you should create a file in YAML format named `vmemperor.conf`. An example is provided in VMEmperor distribution in  `ansible/wordpress-nginx`

## `vmemperor.conf` parameters

***All parameters are not optional unless explicitly specified***

### name (string)
Human-readable playbook name
### description (string)
Humnan-readable playbook description

### playbook (string)
Path to playbook file (to run with `ansible-playbook`) relatively to current directory

### inventory (string; optional)
Path to inventory file. **If this option is specified, the playbook is only seen to administrators and operates on hosts specified in this inventory file. If not specified, the playbook is available for everyone and operates on hosts selected by user in user interface (i.e. hosts file is generated automatically)**

### requires (dictionary, optional)
Not stable - not defined yet

### variables (dictionary, optional)
Specification of variables that are supposed to be overrided by user

#### Keys
***Variable names taken from `host_vars/all` and `group_vars/all`***

#### Value structure
Each value is a dictionary with the following keys:
* **description** - human-readable variable description
* **type** - variable type (see below)

#### Variable types

* **`str`** - string
* **`int`** - number
* **`bool`** - check box
* **`option`** - list of choices

#### type `option`

For type `option` there is one more dictionary key expected: `options`. Its value is a dictionary with all possible options as keys and dictionaries as values

#### `options` keys' values

Each value in `options` dictionary is a dictionary with a key named `description` and value providing human readable description for its option


## `vmemperor.conf` Example

```yaml
---
name: WordPress
description: WordPress CentOS Setup
playbook: site.yml
inventory: hosts
requires:
  os_version:
    - distro: centos
      major: 6
    - distro: redhat
variables:
  wp_version:
      description: WordPress version
      type: str
  wp_sha256sum:
      description: WordPress release SHA256
      type: str
  mysql_port:
      description: MySQL port
      type: int
  server_hostname:
      description: WordPress server hostname
      type: str
  auto_up_disable:
      description: Disable automatic updates
      type: bool
  core_update_level:
      description: Core Update Level
      type: option
      options:
        true:
                description: Development, minor, and major updates are all enabled
        false:
                description: Development, minor, and major updates are all disabled
        minor:
                description: Minor updates are enabled, development, and major updates are disabled

```
