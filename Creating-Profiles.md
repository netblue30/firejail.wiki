# Profile Description

Profiles are configurations defined as how Firejail will treat the application being run under it.  This defines options such as what directories it has access to, what base system functionality it has access to, and so on.

# Profile Locations/Types
Your install path of firejail may change from `/usr/local` to `/` depending on your package or install configuration.  
Firejail first looks in `~/.config/firejail/` for a profile and if it doesn't find one then it looks in `/etc/firejail`.  
The execution order can be seen for the thunderbird profile as `include thunderbird.local` and then `include globals.local`.

There are four types of profiles:
 1. full profiles (`PROGRAM_NAME.profile`)  
    contain a whole profile on a   
    like `firejail/etc/thunderbird.profile`
 2. Alias profiles (`PROGRAM_NAME.profile`)  
    refer to another profile  
    ie for `thunderbird-beta.profile` using `include thunderbird.profile`
 3. program specific adding profiles (`PROGRAM_NAME.local`)  
    adding commands to an existing full profile like for allowing local features  
    ie in thunderbird.local `ignore nodbus`
 4. globally adding profiles (`globals.local`)  
    adding commands to all existing full profile  
    by creating such profile.

The easiest way to add one or more commands to a profile, is to create a `.local` file in `~/.config/firejail/` and write the new commands to it.  
TODO: short explanation of overwrite handling  
Additionally one can use shell commands like `firejail --whitelist=~/Downloads/thunderbird thunderbird` for more flexibility.

# System Profile Definition

To aid in readability, the system-wide profiles are organized in a consistent manner.  This applies to all pull requests made to the repository.  A good base starting off point is in [`/usr/share/doc/firejail/profile.template`](https://github.com/netblue30/firejail/blob/master/etc/templates/profile.template) or `firejail/etc/templates/profile.template` for the git repo.

# Contribution steps for defining your own profile

The process is fairly straightforward, given the template above:

1.  Create a fork of the project to your own instance
2.  Check out that fork you created.
3.  Create a branch, ideally with a descriptive name
4.  Copy `etc/templates/profile.template` into `etc/PROGRAM.template`

At this point, you can either create a symlink from your `/etc/firejail/PROGRAM.template` to your copy in the repository, or you can copy your template after edits.

5.  Create a symlink from `/usr/local/bin/<PROGRAM>` to `/usr/bin/firejail`

At this point, the profile is in the most restrictive mode possible, and running the program may not launch or give errors.  You can comment out lines with a `#` symbol, rerun, and rinse and repeat til you get a working solution.

Alternatively, if your program acts like a similar program (e.g. an electron app is similar to Discord and teams-for-linux), you can look at their profiles to get started on your own.
