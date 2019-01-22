# Quick start
## Ubuntu
Newer releases of Ubuntu are installed using HVM mode. You can't use HVM mode with autoinstallation since it does not allow passing arguments to Linux kernel. You should copy a template named `Ubuntu Precise Pangolin 12.04 (64-bit)` to a new template and adjust settings as written [here](./XenServerTemplates). Then you can proceed to automated installation

# API
View information about [GraphQL API](./GraphQLAPI)

# Before merging into master, backport the following

### [Don't mount Xen Tools ISO when another ISO is mounted, hence manual install](https://github.com/pashazz/vmemperor/commit/9fe4ecb44e1a4318923e9962bc144986a11c3786)