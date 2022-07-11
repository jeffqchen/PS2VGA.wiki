## Video Signals

### RGB
This dongle outputs the RGB color signals as-is from the console. It is also possible to transmit YPbPr through this dongle.

It is possible to support both PS1 and PS2/3 with this dongle, if you populate the 220uF capacitors as well as the 4PST switch. Otherwise, you can choose to not support either the PS1 or the PS2/3 and save cost on parts.

<img src="../raw/main/Pics/pcb.jpg" width=800>

### Sync

At the maximum configuration, this dongle supports both SD and HD video modes of the PlayStation consoles by using two separate sync separator chips. It will automatically switch when the output resolution changes.

In lesser configurations, you can choose to only have SD side of the sync separator, or even use composite video or Luma as sync, without populating the sync separator circuits.

### Composite Video Out
The composite video output on the dongle is mainly for the ease of connecting a light gun. Although you can also use it as a normal composite video out, in combination with the 3.5mm audio output, to easily hook up your system to any TV.

-----------

## Audio Signals

Stereo audio is output from the 3.5mm headphone jack on the dongle, as well as from pin 12 (left) and 15 (right). VGA audio lines are properly DC-decoupled to prevent potential damage if the target device is incompatible with it. When a 3.5mm plug is inserted into the headphone jack, no audio signal will go through the VGA port, minimizing potential audio/video interference.