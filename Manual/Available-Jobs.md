Jobs are script files that can be executed from the CLI on the host on one or
more machines. For a list of available jobs, run

`$ minicoin run --help`

Jobs are defined in the `jobs` folder, and each subfolder represents a job that
can be executed on machines. Jobs can receive command line arguments, access the
host file system via folder sharing, and use the software installed through
provisioning steps.

See [Defining Jobs](../customizing/Defining-Jobs) for documentation on how to implement jobs.
