## General troubleshooting steps

_To be written._

## Common problems

* [Device access on non-systemd systems](#why-do-alsa-applications-play-no-sound)

### Device access on non-systemd systems

In order to access devices in `/dev` on non-systemd systems your user account must be in a supplementary group
like `audio` for example. By default firejail removes all supplementary groups for the most programs. This breaks
functions that need devices access like webcams or raw ALSA on such systems.

**FIX**

Add

```
ignore nogroups
ignore noroot
```

to your `globals.local`. If you only need `tty`, `audio` and `video` group, you can omit the `ignore noroot`.