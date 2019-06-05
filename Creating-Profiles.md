# Profile Description

Profiles are configurations defined as how FireJail will treat the application being run under it.  This defines options such as what directories it has access to, what base system functionality it has access to, and so on.

# Profile Locations

The system-wide configuration is located in:

`/etc/firejail/`

With the following definition:

`PROGRAM_NAME.profile`

Users can provide their own extensions on the base functionality by defining a file in their `{HOME}/.config/firejail` directory, with the definition of `PROGRAM_NAME.local`

# System Profile Definition

To aid in readability, the system-wide profiles are organized in a consistent manner.  This applies to all pull requests made to the repository.  A good base starting off point is in `/etc/templates/profile.template` [https://github.com/netblue30/firejail/blob/master/etc/templates/profile.template](https://github.com/netblue30/firejail/blob/master/etc/templates/profile.template)

# Process/Steps for defining your own template (Contribution)

The process is fairly straightforward, given the template above:

1.  Create a fork of the project to your own instance
2.  Check out that fork you created.
3.  Create a branch, ideally with a descriptive name
4.  Copy `etc/templates/profile.template` into `etc/PROGRAM.template`

At this point, you can either create a symlink from your `/etc/firejail/PROGRAM.template` to your copy in the repository, or you can copy your template after edits.

5.  Create a symlink from `/usr/local/bin/<PROGRAM>` to `/usr/bin/firejail`

At this point, the profile is in the most restrictive mode possible, and running the program may not launch or give errors.  You can comment out lines with a `#` symbol, rerun, and rinse and repeat til you get a working solution.

Alternatively, if your program acts like a similar program (e.g. an electron app is similar to Discord and teams-for-linux), you can look at their profiles to get started on your own.