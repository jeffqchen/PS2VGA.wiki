## How to choose the correct parts and configuration

You need all parts from the "Project-wide Common Parts" section.

Then, choose one option from the "Console" section.

Then, from the "Sync" section - if you choose CSync, you need the parts from the common parts section, plus one option from the resolution section. Otherwise, choose an option from the "Not CSync" section.

------

**Note: All SMD resistor/capacitors are in 0603 imperial size unless stated otherwise.**

------

## Project-wide Common Parts

- PS2VGA PCB
  - [Main PCB](https://oshpark.com/shared_projects/YFPxYd5C)
  - [Plug PCB](https://oshpark.com/shared_projects/PWN3pD6V)

On Main PCB:

- P2: VGA Port Slim, Female - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Connectors/HD15/Slim/Female%20PCB/info.md)

- P1: 2.54mm-Pitched Pin Header, Right Angle  - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Connectors/Pin%20Header/2.54mm%20Pitch/Male%20Right-Angle/info.md)

On Plug PCB:

- P1: PlayStation AV Multi Plug, Male - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Connectors/PlayStation%20AV%20Multi%20Plug/info.md)

- P2: RCA Jack, Female - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Connectors/RCA%20Jack/info.md)

- P3 is solder to P1 on the main PCB

- J1: 3.5mm Headphone Jack, Vertical - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Connectors/3.5mm%20Audio%20Jack/Vertical%205-Pin%20PCB/info.md)

- C14/C15: 10uF / 6.3V

Shell:

- 3D Printed shell "Shell 1"

- [2x]M2x20 screw and hex nut - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Parts/M2%20M3%20Hex%20Screw%20%26%20Nut/info.md)


------

## Console (Pick One)

### Universal with console switching
<details><summary> </summary>

Components: 

- SW1: 78H01T 4PST Switch - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Switches/78H01T%204PST%20Switch/info.md)
- C1/C2/C3: 220uF / 6.3V / **Imperial 1206 Size** - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Components/220uF%20SMD%20Cap/info.md)

Shell:

- 3D Printed shell "Shell 2"
</details>

### PS1 Only
<details><summary> </summary>

Components:

- SW1: N/A
- C1/C2/C3: 220uF / 6.3V / **Imperial 1206 Size** - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Components/220uF%20SMD%20Cap/info.md)

Shell:

- 3D Printed shell "Shell 2 PS1"
</details>

### PS2/3 Only
<details><summary> </summary>

Components:

- SW1: N/A
- C1/C2/C3: Short with solder or jumper wire

Shell:

- 3D Printed shell "Shell 2 PS2&3"
</details>

------

## Sync (CSync OR Non-CSync)

### CSync
<details><summary> </summary>

#### Common Parts (for supporting 240p/480i)

Components:

- U1: LM1881M Sync Separator / 8-SOIC - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Components/LM1881M%20Sync%20Separator/info.md)
- C9: 510pF / 6.3V
- C11 / C12 / C13: 0.1uF / 6.3V
- R4: 620 Ohm
- R5: 680K Ohm
- R6 (Attenuation Resistor)
  - 1K Ohm for 75 Ohm devices (Recommended)
  - 0 Ohm for TTL level devices

Then choose one from option a, b or c:

#### a) Up To 1080p (PS2/3 Only)
<details><summary> </summary>

Components:

- U2: ISL59885ISZ HD Sync Separator / 8-SOIC - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Components/ISL59885ISZ%20HD%20Sync%20Separator/info.md)
- U3: SN74LVC1G3157DBVR SPDT Switch / SOT-23-6 - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Components/SN74LVC1G3157DBVR%20SPDT%20Switch/info.md)
- C4 / C6 / C8 / C10: 0.1uF / 6.3V
- C5: 100pF / 6.3V
- C7: 56nF / 6.3V
- R1: 100 Ohm
- R2: 10K Ohm
- R3: N/A

Close Jumper:
- CSync
- Switched

</details>

#### b) Up To 480p (PS2/3 Only)
<details><summary> </summary>

Components:

- U2: LM1881M Sync Separator / 8-SOIC - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Components/LM1881M%20Sync%20Separator/info.md)
- U3: SN74LVC1G3157DBVR SPDT Switch / SOT-23-6 - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Components/SN74LVC1G3157DBVR%20SPDT%20Switch/info.md)
- C4 / C6 / C7 / C8 / C10: 0.1uF / 6.3V
- C5: 100pF / 6.3V
- R1: 100 Ohm
- R2: 10K Ohm
- R3: 680K Ohm

Close Jumper:
- CSync
- Switched

</details>

#### c) 240p/480i Only (PS2/3 Only)
<details><summary> </summary>

Close Jumper:
- CSync
- SD Only
</details>

</details>

------

### Non-CSync (240p/480i Only)

<details><summary> </summary>

No need to populate any extra SMD components.

#### Luma

<details><summary> </summary>

Close Jumper:
- Luma
</details>

#### CVBS (Component Video)

<details><summary> </summary>

Close Jumper:
- CVBS
</details>

</details>

------
