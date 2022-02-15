## General troubleshooting steps

_To be written._

## Common problems

* [Device access on non-systemd systems](#why-do-alsa-applications-play-no-sound)

### Device access on non-systemd systems

**Note**: This should be fixed as of firejail 0.9.68 (see [RELNOTES][RELNOTES-groups], [#4725][4725] and [#4732][4732]).

In order to access devices in `/dev` on non-systemd systems your user account must be in a supplementary group
like `audio` for example. By default firejail removes all supplementary groups for the most programs. This breaks
functions that need devices access like webcams or raw ALSA on such systems.

Add

```
ignore nogroups
ignore noroot
```

to your `globals.local`. If you only need the `tty` and `games` group, you can omit `ignore noroot`.

[RELNOTES-groups]: https://github.com/netblue30/firejail/blob/0.9.68/RELNOTES#L24-L27
[4725]: https://github.com/netblue30/firejail/pull/4725
[4732]: https://github.com/netblue30/firejail/pull/4732
