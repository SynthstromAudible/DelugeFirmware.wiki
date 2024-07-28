# MPE Overview

MPE is essentially a hack on top of normal midi channels to allow per note pitch bend, aftertouch, and timbre control (cc74). It works by dividing the 16 midi channels into two zones - upper and lower - which can each have 0 to 15 channels in them. This allows a single zone with 15 member channels, two zones with 7 member channels each, or any combination in between. If not all the channels are in use for MPE zones then the remaining channels will function as normal midi channels. This allows configurations like using channel 10 for drums while all other channels are in the upper or lower mpe zone.

An example config might look like this - Lower zone of 7 and an upper zone of 6, leaving channel 9 as a normal midi channel
```
16. Upper Zone Master   
15. Upper Zone Member   |
14. Upper Zone Member   | 
13. Upper Zone Member   |
12. Upper Zone Member   | 6 member channels
11. Upper Zone Member   |
10. Upper Zone Member   | (last upper zone member)
9.  Midi Channel 9
8.  Lower Zone Member   | (last lower zone member)
7.  Lower Zone Member   |
6.  Lower Zone Member   |
5.  Lower Zone Member   | 7 member channels
4.  Lower Zone Member   |
3.  Lower Zone Member   |
2.  Lower Zone Member   |
1.  Lower Zone Master 
```


In the deluge MPE is configured in the midi menu, at `settings->midi->devices->device name->mpe`. The lower option configures the number of channels in the lower zone, and the upper option configures the number of channels in the upper zone. 

# Troubleshooting

## Some notes are being missed

The most likely cause is mismatched mpe settings. If the device is sending on more channels than deluge thinks are in the MPE zone then the notes won't sound

## Timbre control isn't recognized by my external synth

Some synths need to receive CC1 instead of CC74. In the midi clip setting you can enable `Send Y as CC1` (7seg: `y->m`)

## Aftertouch/timbre sometimes applies to all notes

This indicates that the deluge is receiving some notes on its mpe master channel. Make sure your device and deluge agree on what the master channel is

