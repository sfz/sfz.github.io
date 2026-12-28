---
title: "Pitch LFO Examples"
---
The examples below can be played directly in your browser. Press Start or use your computer keyboard to play notes, and move the mod wheel (CC1) slider to hear the pitch modulation.

```sfz-play
// **********************************************************************
// SFZ1 Pitch LFO Example
//
//
// **********************************************************************
<global>

 pitchlfo_freq=4
 pitchlfo_depth=0 //default setting
 pitchlfo_depth_oncc1=200  //pitch variation in cents using the mod wheel

<region> sample=*sine
```

```sfz-play
// **********************************************************************
// SFZ2 Pitch LFO Example
//
//
// **********************************************************************
<global>

 lfo06_freq=4
 lfo06_pitch=0 //default setting
 lfo06_pitch_oncc1=200  //pitch variation in cents using the mod wheel

<region> sample=*sine
```

[tools page]: ../software/tools.md
