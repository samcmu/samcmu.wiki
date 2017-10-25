# The samcmu operating system.
Samcmu is a hobby OS, with the aim of experimenting with ideas to differentiate it from existing operating systems, i.e. it is meant to be useful --- either as an OS or as testbed for ideas that challenge the mainstream OS concepts.

The overarching guidelines for its design is to...

* **Give the user complete control and overview** of all parts of the system, both in the kernel and userspace applications, without assuming power user ability. To this end, new ideas for how to do GUI has to be looked at, as the current wisdom has been to "dump down" the GUI, and let more advanced controls be hidden away or only available in the CLI. Samcmu will have _no CLI_!

* **Provide a managed experience**, that is, reduce the number of ways to do a specific thing; preferably to only one way. Inspired by apps on smartphones, this will likely mean a service style framework is provided/enforced by Samcmu, which generalizes a lot of tasks from configuration, permissions, updating, installation, etc. These can then be handled in a consistent way for all applications, while new services in the framework can also be provided by non-os applications.

* **Specialize where the requirements are different**, e.g. why should everything be organized into "files" and "folders"? The "file"-system could be tailored to the specific kind of data stored, i.e. images in albums, and Documents in folders or 'cases'. Cases and albums probably don't have the same metadata needs, neither do images and Documents. Further, the way they are stored on disc can be optimized to that specific type of data. Concepts like runable applications, should not be presented as files, but managed through a common interface for starting, configuring, stopping, deleting, updating, extending, etc. Here, we might want the storage system to provide more sandbox-like storage.


