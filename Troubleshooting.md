* [Why is there no sound in ALSA applications?](#why-is-there-no-sound-in-alsa-applications)

### Why is there no sound in ALSA applications?

Many profiles now have `nogroups` option which drops supplementary groups.
On systems that play audio through ALSA, one of supplementary groups is audio group which is necessary for ALSA applications.
Thus, you should insert

```
ignore nogroups
```

in `~/.config/firejail/globals.local`