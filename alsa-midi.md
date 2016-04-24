# ALSA MIDI

In this setup I route all my `Tidal streams` through "MIDI Through", which then will be connected to the correct device/client. To ease this task, I've written this simple tool called [`midithru-connect`](https://github.com/lvm/tida1vm/blob/midi-only/helpers/midithru-connect); another option is to use `qjackctl` and plug them by hand.  Something like this:  

![](https://raw.githubusercontent.com/lvm/tida1vm/midi-only/docs/qjackctl-alsa.png)

