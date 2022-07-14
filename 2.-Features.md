## Video Signals

### RGB
This dongle outputs the RGB color signals as-is from the console.

It is possible to support both PS1 and PS2/3 with a single dongle, if both the 220uF capacitors and the 4PST switch are populated. Or, you can choose to not support either the PS1 or the PS2/3 and save cost on parts.

<img src="../raw/main/Pics/pcb.jpg" width=800>

### Sync (CSync/Luma/CVBS)

At the highest configuration, this dongle supports both SD and HD video modes of the PlayStation consoles by using two separate sync separator chips. The dongle will automatically switch the circuit used when the output resolution changes. The result CSync signal can be attenuated to serve 75 Ohm consumer device or kept original, depending on your choice.

Supported video format starts from 240p/480i and goes up to 1080p.

In lesser configurations, you can choose to only support up to 480p, or only populate SD (240p/480i) side of the sync separator, or even directly use composite video or Luma as sync, without populating the sync separator circuits at all.

### Composite Video Out
The composite video output on the dongle is mainly for the ease of connecting a light gun. Although you can also use it as a normal composite video out, in combination with the 3.5mm audio output, to easily hook up your system to any TV.

### YPbPr

It is also possible to transmit YPbPr through this dongle from your PS2/3. All you'd need on the other end is a VGA to BNC adapter and then BNC to RCA adapters to convert it.**

-----------

## Audio Signals

Stereo audio is output from the 3.5mm headphone jack on the dongle, as well as from pin 12 (left) and 15 (right) on the VGA port.

VGA audio lines are properly DC-decoupled to prevent potential damage if the target device is incompatible with it.

When a 3.5mm plug is inserted into the headphone jack, no audio signal will go through the VGA port, minimizing potential audio/video interference.

-----------

## Light Gun Support

As mentioned above, you can easily hook up the composite video plug from the PS2 GunCon to this dongle without the need for another adapter.

<img src="../raw/main/Pics/lightgun.jpg" width=800>