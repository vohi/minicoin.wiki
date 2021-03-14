To sign into a machine using ssh, use

`$ minicoin ssh ubuntu2004`

To use the machine interactively, use your provider's UI to attach a GUI, or
use remote desktop protocol integration e.g.

`$ minicoin rdb windows10`

Run shell commands on the machine with:

`$ minicoin cmd [machine] -- command` (minicoin extension)

and get the local file listing with

`$ minicoin ls [machine]` (minicoin extension)

Other practical commands to access the machine are `upload`, `download`,
and `install`.

To manage file system syncing with mutagen, see the `minicoin mutagen`
command extension.
