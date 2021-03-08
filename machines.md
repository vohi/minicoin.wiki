# Machines

minicoin is based on [Vagrant](https://vagrantup.com), but tries to provide a
clearer separation of the data defining machines, and the code implementing
the logic.

Machines are defined in the `machines` section of the `minicoin.yml` file. The
default `minicoin.yml` file is loaded first. A user-specific `minicoin.yml` file
in `~/minicoin` will be loaded if present, and a project specific file in
`$PWD/.minicoin/minicoin.yml` will be loaded last. Those user- and project-
specific files and can add additional boxes, and extend or override settings from boxes
in the default file.

## Machine definition

A machine needs to have a unique name, and a box that `vagrant` can launch a
VM from. All other settings are optional.

The following parameters are available:

```
# Mandatory settings

  - name: mandatory # The name of the machine; will also be set as the hostname
    box: mandatory # The vagrant box for the machine, usually as org/boxfile

# Provisioning

    roles: # Optional, as per the definitions in the roles subdirectory
      - role1
      - role2
      - role: role3
        key1: value1
        key2: value2

# Implicit job parameters

    jobs:
      - job: job-name
        key: value # will be passed to the job as "--key value"

# Optional virtual machine configurations

    private_net: optional # IP address, or "disabled"; use dhcp otherwise
    ports: optional # a list of port mappings; see vagrant's attributes
    memory: optional # amount of MBs of RAM the machine should have
    cpus: optional # number of CPUs the machine should have
    gui: optional # "true" if the VirtualBox gui should be shown
    vram: optional # amount of MBs of video memory the machine should have
    resolution: optional # display resolution, e.g UXGA or WQXGA
    guiscale: optional # scale factor for the GUI
    screens: optional # number of screens

# Expert options for platform specific quirks

    communicator: optional # the communicator vagrant should use
    shared_folders: optional # set to "disabled" to turn folder sharing off
    os: optional # 'windows' or 'mac', overrides auto detection
    provider: optional # specify which provider should always be used to run this box
```

*Note:* There is only one `Vagrantfile` which contains the vagrant configuration
code, takes care of setting appropriate defaults, works around limitations,
and runs the provisioning steps from the machine's definition. You will
probably never have to change this file, unless you want to
[contribute](docs/contributing.md) to minicoin.

### Debugging machines

If something goes wrong, the following command can be useful:

`$ minicoin describe [machine]`

This prints the entire YAML for the machine, after merging global, user, and project
specific `minicoin.yml` files, and interpreting roles and jobs.

Standard [vagrant debugging techniques](https://www.vagrantup.com/docs/other/debugging)
apply, in particular passing `--debug` or setting the log-level via the `VAGRANT_LOG`
environment varialbe.

## Vagrant boxes

You can use any functional vagrant box with minicoin. For a list of freely
available boxes, see [vagrantcloud.com](https://vagrantcloud.com). These are
primarily different versions of various linux distributions, perhaps with
some software pre-installed to make them suitable for specific tasks. For
minicoin, the boxes from the "generic" and "bento" namespaces are good choices,
and available for a range of [providers](docs/provider-notes.md).

## Private boxes

Boxes might be located at a private location, in which case the
`box` value for the machine needs to be specified as `org/$minicoin_key/box`, and
the environment variable `$minicoin_key` needs to hold the key, e.g.

```
machines:
  - name: proprietary_os
    box: tqtc/$minicoin_key/proprietary
```

`$ minicoin_key=password123 vagrant up proprietary`

Base boxes (and disk images; see **Disk provisioning**) will be downloaded
from the URLs listed in the `urls` section of the `minicoin.yml` file. Servers
are attempted in sequence.

```
urls:
  <org>:
    - server1
    - server2
```

The servers listed for an `<org>` key will be used to download boxes for that
org, e.g a box `tqtc/windows10` will be downloaded from the servers set for
org `tqtc`.

  disks:
    - server1
    - server2

For disk images, the URLs under the `disks` key will be attempted.
