# VMEmperor Template Configuration for auto installation features

## Supported platforms

- Ubuntu (up to Bionic)
- CentOS 6
- Debian (up to Wheezy)

## Prerequisites

In order to benefit from auto-installation features, you must either:

- have a template with `reference-label` set (this requirement is satisfied in all XenServer installations)
- or set `os_kind` manually to either `ubuntu`, `debian` or `centos`


## Setting os_kind

### debian-based systems

1. Copy your existing PV installation template (e.g. Ubuntu Precise) and add `os_kind` field to `other-config`. Set it to `ubuntu` or `debian` depending on your distro:
```bash
xe template-param-set uuid=your_uuid other-config:os_kind=ubuntu
```
2. Set `debian-release` to appropriate Debian/Ubuntu release:
```bash
xe template-param-set uuid=your_uuid other-config:debian-release=bionic
```
3. Proceed to [Common Steps](#Common-Steps)


### CentOS
1. Copy your existing PV installation template (e.g. `CentOS 6 (64-bit)`) and add `os_kind` field to `other-config`. For CentOS 7:

```
xe template-param-set other-config:os_kind='centos 7' uuid=your_uuid
```

2. Proceed to [Common Steps](#Common-Steps)

### Common Steps
1. Set `platform:viridian=false`:
```bash
xe template-param-set uuid=your_uuid platform:viridian=false
```
Otherwise (oddly enough) XenCenter thinks that your template's  OS is Windows


## Enabling templates
In order to make template seen by VMEmperor users (not **root**), you must set `vmemperor` tag. You can do it in XenCenter:

Right-click on a template -> Properties -> General -> Tags -> Edit tags... -> input "vmemperor" -> Create -> Check the checkbox.
