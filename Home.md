# The samcmu operating system.
Samcmu is a hobby OS, with the aim of experimenting with ideas to differentiate it from existing operating systems, i.e. it is meant to be useful --- either as an OS or as testbed for ideas that challenge the mainstream OS concepts.

The overarching guidelines for its design is to...

* **Give the user complete control and overview** of all parts of the system, both in the kernel and userspace applications, without assuming power user ability. To this end, new ideas for how to do GUI has to be looked at, as the current wisdom has been to "dump down" the GUI, and let more advanced controls be hidden away or only available in the CLI. Samcmu will have _no CLI_!

* **Provide a managed experience**, that is, reduce the number of ways to do a specific thing; preferably to only one way. Inspired by apps on smartphones, this will likely mean a service style framework is provided/enforced by Samcmu, which generalizes a lot of tasks from configuration, permissions, updating, installation, etc. These can then be handled in a consistent way for all applications, while new services in the framework can also be provided by non-os applications.


