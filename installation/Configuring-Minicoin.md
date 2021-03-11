Minicoin is configured through `minicoin.yml` files. The default, global configuration lives in
the minicoin directory, and includes default setting for folder sharing, and setting that apply to
all machines.

User and project specific `minicoin.yml` files can extend and override those settings. User
settings need to live in `~/minicoin/minicoin.yml`, project specific settings need to live in a
`.minicoin/minicoin.yml` file within or above the directory from which minicoin will be run. The
load order is global - user - project, allowing user settings to extend and override global
settings, and project settings to extend and override user settings.

The following example adds the `mutagen` role to all machine for file system syncing, and the
`ccache` role to Ubuntu hosts:

```
--
settings:
  defaults:
    roles:
      - role: upload
        files:
          $HOME/.gitconfig: ~/.gitconfig
      - role: mutagen
        paths:
          - ~/qt/dev
  /ubuntu.*/:
    roles:
      - role: ccache
        cache_dir: $GUEST_HOMES/$USER/.ccache
        max_size: 20.0G
```

For a complete list of setting that can be configured for machines, see the
[Machines](../customizing/Machines) documentation.

# Default provisioning and file sharing

Default rules are defined in the `settings` section of the `minicoin.yml` files.

Unless folder-sharing is disabled, the minicoin directory with the Vagrantfile
will be shared with the guest as a folder `/minicoin`; the home directory of
the current user (or whatever the `home_share` attribute specifies) will be shared
with the guest as a home-folder in the respective home directory, ie (`/home/$USER`
on Linux, `C:\Users\$USER` on Windows, `/Users/$USER` on Mac guests, with `$USER`
being the user name on the host system).

Folder sharing can be disabled for each box by setting the `shared_folders`
attribute to `disabled`; the global `home_share` setting can be set to something
else than `$HOME`, or to `disabled` to only share the minicoin folder.

On cloud-hosted VMs, folder-sharing should be disabled. Use the file syncing
technologies, for instance `mutagen` through the available role, instead. When
doing so, the location of the files on the guest MUST be in the same relative
location to the `vagrant` user's home as it is on the host machine to the user's
home.

