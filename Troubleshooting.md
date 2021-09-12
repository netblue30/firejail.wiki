* [Why do ALSA applications play no sound?](#why-do-alsa-applications-play-no-sound)

### Why do ALSA applications play no sound?

Many profiles now have `nogroups` option which drops supplementary groups.
On systems that play audio through ALSA, one of supplementary groups is audio group which is necessary for ALSA applications.
Thus, you should insert

```
ignore nogroups
```

in `~/.config/firejail/globals.local`