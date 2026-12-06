# pve-lxc-scripts

Some useful scripts for Proxmox VE (PVE) LXC containers

## lxc-exec

Execute a command inside a running container.

**Example**

```bash
lxc-exec 1337 apt-get update
lxc-exec 1337 apt-get install vim -y
```

## lxc-exec-all

Execute a command inside all running containers using ```lxc-exec```.

```
lxc-exec-all [-x|--exclude <id|name>[,...]]... [--] <command> [args...]
```

Options are only parsed before the command. Parsing stops at ```--``` or the
first non-option argument; everything after that is passed to the command as-is.

**Options**

* ```-x <id|name>```, ```--exclude <id|name>```, ```--exclude=<id|name>```: skip a container by VMID or name. Can be repeated and accepts comma-separated lists.
* ```-h```, ```--help```: show usage

**Example**

```bash
lxc-exec-all apt-get update
lxc-exec-all apt-get install vim -y
# skip container 101 and the container named "web"
lxc-exec-all -x 101,web apt-get -y install vim
lxc-exec-all -x 101 --exclude=web -x 105 -- uptime
```

## lxc-update-all

Update software on all running containers using ```lxc-exec```.

```
lxc-update-all [-x|--exclude <id|name>[,...]]...
```

**Options**

* ```-x <id|name>```, ```--exclude <id|name>```, ```--exclude=<id|name>```: skip a container by VMID or name. Can be repeated and accepts comma-separated lists.
* ```-h```, ```--help```: show usage

**Example**

```bash
lxc-update-all
lxc-update-all -x 101,web -x 105
```

### Supported systems

* apt-get
* yum
* apk
