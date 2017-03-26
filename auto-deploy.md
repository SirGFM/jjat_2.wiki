# Automatic Deployment

"JJAT 2" is integrated with [butler](https://itch.io/docs/butler/),
[itch.io](https://itch.io)'s tool for easy deployment. This integration is quite
messy and targeted at my own system/environment. Even so, this page should
explain how everything was set up.


## Build environments

Instead of using a proper solution (e.g., [Docker](https://www.docker.com/)), I
manually configured one chroot for each different build target. They are
accessed through a `run` script (called from `rush`), which receives the
chroot's name and the command to be executed (as well as its list of arguments).
This script cleans the environmental variables and set a few common ones:
`HOME`, `TERM` and `PATH`. It may also run the command through `setarch i686`,
if the build environment is 32 bits.

All commands are executed by calling `bash -l -c` with the command and its
arguments. This ensure that `~/.bash_login` is read and any configuration
specific to an environment (e.g., setting CC to i686-w64-mingw32.shared-gcc when
cross compiling for Windows 32 bits) is done within the environment itself.

Essentially, within any given environment, compiling games is (read: must be) as
simple as calling `make` from the project's directory.

I've yet to think up a solution to easily build libraries when necessary.
Currently, I have to access every environment, re-download the latest version of
whatever lib was updated and re-install it.

As a side note, all my chroot were named after robot masters from the Mega Man
series.


## Deployment

A script called `rush` (again, named after Mega Man's dog) set up a ramdisk with
the latest commited version of the project. It then proceeds to building the
project on the requested environment and copy the generated binary to a deploy
directory. The directory is then updated with any new asset, and may then be
uploaded to itch.io through `butler`.

Everything is set up within a `deploy` directory, with one sub-directory per
target platform (e.g., win-32 and linux-64).

## Automating it

With the environments ready and a script to update the local content to be
deployed, all left to do was add a `deploy` rule to the Makefile that calls
`butler` for each of those "to-be-deployed directories".

To ensure that the same content is deployed for every platform, first the rule
build and prepare every deploy directory and then it uploads it for each one.

