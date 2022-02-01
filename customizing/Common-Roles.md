These roles are used by machines that are defined in the default
[minicoin configuration](https://git.qt.io/vohilshe/minicoin/-/blob/master/minicoin/minicoin.yml).

## Platform Specific Roles

These roles are platform specific (it is usually obvious which platform
they are for), and perform a series of complex provisioning steps inside
the guest virtual machine to enable it to execute certain
[jobs](../manual/Running-Jobs). They can all be used without any parameters
to provision the default configuration, but many can be modified using 

### android-builder

Installs the Android SDK.

### android-emulator

Installs the Android Emulator. This requires a provider that supports
nested virtualization.

### linux-builder

Configures a linux machines to be able to build Qt and other C++
projects.

### linux-desktop

Installs a linux desktop environment on a linux machine. The desktop
environment can be configured using the `desktop` parameter, but not all
environments are supported for all linux distributions.

### windows-tools

Installs useful (and needed) tools, such as Perl, git, or cmake, on a Windows
guest.

### msvc2015, msvc2017, msvc2019

Installs the Visual C++ command line tools on a Windows machine.

### mingw

Installs mingw on a Windows machine.

## Generic Roles

Generic roles allow performing specific actions as part of machine provisioning,
and always need to be parameterized.

### install

Installs a package on the guest using the guest-specific package management
system.

```
roles:
  - role: install
    packages: [ cmake, ninja ]
```

### script

Runs the provided script on the guest.

```
roles:
  - role: script
    script: "sed -i 's/^SELINUX=.*/SELINUX=disabled/g' /etc/selinux/config"
```

### upload

Uploads a file or directory to the guest. The input is a dictionary of
`source`: `target` mappings.

```
roles:
    - role: upload
      files:
        $HOME/.gitconfig: ~/.gitconfig
```

### mutagen

Defines file system synching via mutagen. In contrast to regular shared
folders, `mutagen` based file system synching copies the contents from
the host path to the guest. This is the only way to make local sources
available on cloud VMs, and also for local VMs it results in significantly
faster build times than host file access via shared folders.

```
roles:
  - role: mutagen
    paths:
        - ~/qt/dev
        - ~/qt/5.15
```

## Provider roles

Provider roles allow for detail configuration of provider specific settings
of the guest.

See the [Provider Notes](../installation/Provider-Notes) for the documentation
of this role for each provider.
