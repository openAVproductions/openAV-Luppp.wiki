This is a list with stuff which needs to be tested for the next release. Try to test as intensive as possible, every Bug can be reported on the usual channels.

- Clear clip with midi (does midi learn work?)
- special clip (with blue border) can be triggered by space key
  - tested by sub26nico
- right click on Tap allows to change BPM (broken numbers, chars; try to crash it ;)
  - tested by sub26nico
- changing NTRACKS and NSCENES in config.hxx on build time should compile and work (still looks wrong, but its working)
- all outputs have the right/expected signal
  - tested by sub26nico (Send and Key to be done)
- input volume slider (top right corner) controls volume of recorded clip
  - tested by sub26nico
  - tested by coderkun
- changing BPM after recording something shouldn't drive clips of out sync (pitch shifts while changing speed!)
  - tested by sub26nico
- fader/knob movements shouldnt result in any noise (even fast changes)
  - tested by sub26nico