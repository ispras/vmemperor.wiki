# Deployment
## Prerequisites

VMEmperor is supposed to be installed as a group of microservices using Docker Compose. Install Docker Compose prior to deployment process.

## Configuration

The main configuration file is located in `configs/config.ini`. These are the important fields that are required to be changed:

| Name               | Description                                                                                                                                                                                                                             |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `debug`            | `False` in production environments                                                                                                                                                                                                      |
| `username`         | Your XenServer username (usually `root`). Administrator account is required                                                                                                                                                             |
| `password`         | XenServer password                                                                                                                                                                                                                      |
| `vmemperor_host`   | Hostname of the host used by VMEmperor or **an IP that is accessible from the VMs** (for auto installation scenarios)                                                                                                                   |
| `authenticator`    | One of the [authenticator](./AuthenticatorDevelopment) classes. This setting represent a file name in `backend/auth` directory                                                                                                                                        |
| `ansible_pubkey`   | Container path to a pubkey used for executing [Ansible](/Ansible)                                                                                                                                                                                 |
| `ansible_networks` | A list of UUIDs of networks that represent physical networks accessed by your VMEmperor installation. This is used for determining an IP of a VM when `ansible-playbook` (always installed alongside VMEmperor) is executing a playbook |
| `logging`          | Python loglevel for logger|                                                                                           
## Deployment

On a target machine, install Docker Compose and run from a project directory:
`docker-compose up -d`

This command sets up the infrastructure, binds port 80 to a web interface and port `vmemperor_port` to a VMEmperor backend.

### Updates

After updating the git repository, run `docker-compose build` to rebuild the services and `docker-compose restart` to restart.

Consult Docker Compose documentation for details.


## Usage
See [Quick Start](./Quickstart)
