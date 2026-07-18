## Note on this branch's purpose
This repository was originally created to provide testing software for avp64. However, this specific branch is dedicated to building a Linux kernel for a RISC-V target (specifically, the vcml-pydrofoil virtual platform).
Because of this transition, please note:
Any remaining references to "avp" are legacy artifacts.
The benchmark directory and the xen submodule are not currently up-to-date.
For detailed instructions on the RISC-V Linux build process, please refer to the README inside the linux subdirectory.

## Prerequisites
To build Linux for RISC-V, you will need to set up the following:
A container engine: You must have a working installation of either [Docker] or [Podman].
Repository submodules: Ensure all dependencies are properly initialized by running the following command from the root of the repository:
git submodule update --init --recursive

## License
This project is licensed under the Apache 2.0 License - see the LICENSE file for details.