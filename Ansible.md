<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
# Table of Contents

- [Ansible playbooks](#ansible-playbooks)
  - [Prerequisites](#prerequisites)
  - [Preparing playbooks](#preparing-playbooks)
  - [Ansible user](#ansible-user)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Ansible playbooks

## Prerequisites
In order to use an Ansible playbook, you must

1. (Optional) mount a folder with Ansible playboks to a container's `./ansible` directory. Default: `./ansible` directory in project root. This directory contains example playbooks
2. Mount a folder/volume to store logs to a container according to a `config.ini` file.
Default: `./logs/ansible` directory in project root.
3. Generate a SSH key for Ansible and make sure it exists for a container according to a `config.ini` file. If you use VMEmperor auto-installation, this key will be authorized in a VM
0. (if you don't use docker-compose) Set `ansible_playbook` parameter to the path to `ansible-playbook` binary if you use custom Ansible distribution

## Preparing playbooks
Supply a `vmemperor.conf` file with each playbook as described [here](./AnsiblePlaybookConfigFormat).

## Ansible user

If you use VMEmperor to install a VM with unattended installation, it'll authorize VMEmperor 
