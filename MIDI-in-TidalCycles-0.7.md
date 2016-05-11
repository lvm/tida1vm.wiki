The first thing to do is to upgrade `ghc` to 7.10. It's really important since with older versions this won't work.
The same steps apply for both [tidal-midi-fluidsynth](https://github.com/lvm/tidal-midi-fluidsynth) and [tidal-midi-volca](https://github.com/tidalcycles/tidal-midi-volca)

Let's say you cloned and ran `cabal {configure,build,install}` for any of them, the next steps are:  
In your `tidal.el` file, the `tidal-start-haskell` func should look something like this:

    ...
    (tidal-send-string "let bps x = cps (x/2)")

    ;; begin of tidal-midi
    (tidal-send-string "import Sound.Tidal.FluidSynth")
    (tidal-send-string "import Sound.Tidal.GMDrums")
    (tidal-send-string "devices <- midiDevices")
    (tidal-send-string "(gdr, gmd) <- midiSetters devices \"Midi Through Port-0\" 3 gmdrums getNow")
    ;; note: that `3` is the midi-channel i'm using, ymmv.
    ;; end of tidal-midi

    (tidal-send-string "let hush = mapM_ ($ silence) [gdr]")
    ;; note: you need to add all your streams here, otherwise `hush` won't `silence` them.
    ...

What about multiple MIDI devices? Simply add the import lines for those devices `(tidal-send-string "import Sound.Tidal.{something}")` and repeat the `midiSetters` line with the correct MIDI Port.
ie:
  
    ...
    (tidal-send-string "import Sound.Tidal.Volca")
    (tidal-send-string "import Sound.Tidal.VolcaKeys")
    (tidal-send-string "import Sound.Tidal.VolcaBass")
    (tidal-send-string "import Sound.Tidal.VolcaBeats")
    ...
    (tidal-send-string "(kys, kt) <- midiSetters devices \"Midi Through Port-0\" 16 keys getNow")
    (tidal-send-string "(bss, bst) <- midiSetters devices \"Midi Through Port-0\" 15 bass getNow")
    (tidal-send-string "(bts, btt) <- midiSetters devices \"Midi Through Port-0\" 14 beats getNow")
    ...
    (tidal-send-string "let hush = mapM_ ($ silence) [kys, bss, bts]")
    ...
  
restart `emacs` and start playing:

    cps 1
    gdr $ gdrum "[bd(2,2), sn(1,2,1)]"
    kys $ slow 4 $ note (tom "a3 e4")
    bss $ note (tom "e2") # ctfg "0.2"
    bts $ drum "bd" # lcp "0.3"


BTW, "Midi Through Port-0" is valid for GNU/Linux, on OS X i believe is "SimpleSynth virtual input". On Windows i have no idea, sorry.