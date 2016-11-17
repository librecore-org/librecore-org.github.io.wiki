# Technical goals
(the actual code, makefiles, documentation, etc)
* coreboot inside buildroot with buildroots toolchain
* integrate payloads in buildroot: seabios (easy), petitboot (done), grub
* integrate other needed tools in buildroot?: flashrom, coreboot tools (cbfstool, nvramtool, ...), blobtool (igbe, ifd), buc.ts (flashing x60)
* other payloads like u-boot are in buildroot: investigate
* build system shall use GNU compatible configure and make interface where possible.
* documentation in markdown (or rst?) shall generate wiki and shall be part of source code repo such that
pushing to the docs folder shall update wiki (?)

# Institutional goals
(how to form a community and how should it be)
* Gather developers interested in making a code contribution and make it easy for them to submit patches.
* Have a review process for patches that is welcoming of change, not hampering of creativity, while still maintaining decent code quality.
* No excessive rules on commit log messages, just use something sane: "path/to/file/or/dir: Subject of change" ... 

# Infrastructure goals
(how to organise project infrastructure: website, git, distribution, mailing list, irc, ...)
* We shall have a central git repository for the source code with read/write access to a maintained list of users, and a separate repository for the website with similar access control.  Public access shall be read only.
* Email regarding the project should go to a mailing list which we can all subscribe to as well as users and we shall use #librecore on Freenode for real-time collaboration.
