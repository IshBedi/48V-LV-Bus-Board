# Combined 48 V LV + Bus PCB — McMaster ExoSkeleton

Altium Designer project for the combined low-voltage (LV) and bus board on the McMaster ExoSkeleton team. The board takes the 48 V pack input, distributes it to four fused motor channels, generates the 5 V and 3.3 V logic rails, and connects the board to the rest of the exoskeleton over CAN.

![Power layer plan](docs/layer-1.png)

## What the board does

- **48 V input and protection:** TVS diode at the input, bulk capacitance and a bleed resistor on the 48 V bus.
- **4 fused motor channels:** each motor rail has its own fuse.
- **Current and power monitoring:** shunt resistor + **INA228** current/power monitor on the rails, read by an **STM32** over **I2C**.
- **Logic power:** fused, protected **48 V → 5 V buck converter**, then **5 V → 3.3 V LDO** for the logic.
- **Communication:** **CAN** transceiver to the exoskeleton network.
- **Connectors:** E-stop, PI, RL, LL, CAN and debug.
- **Status:** rail indicator LEDs for 48 V, 5 V and 3.3 V.

## Stack-up (4 layers)

1. Power
2. 48 V return
3. GND
4. Signals

Layer-by-layer plans and design review notes are in [`docs/Layer_Review_Notes.pdf`](docs/Layer_Review_Notes.pdf).

## Design review changes

After design review the layout was revised to:
- add an INA228 on the 5 V system,
- add temperature monitoring (INA228 where it fits, otherwise a TMP-series sensor),
- shrink the E-stop connector,
- add a suitable 48 V indicator LED (or a series resistor sized for the existing LEDs).

## Repository layout

```
altium/
  EXO_LV_Bus_Board.PrjPcb                 Altium project
  BUS_PCB_V3.2.SchDoc                     Schematic
  EXO_BUSPCB_V1.PcbDoc.7z                 PCB layout (7-Zip archive)
  BUS_PCB_v3.SchLib                       Schematic symbols
  Exoskeleton_Fuse_Holder_3586TR.*        Fuse holder footprint + symbol
  BUS_PCB_v3.BomDoc                       Bill of materials
  CAMtastic*.Cam                          CAM / Gerber review files
docs/
  Layer_Review_Notes.pdf                  Layer plans and review notes
```

Extract `altium/EXO_BUSPCB_V1.PcbDoc.7z` into the same folder (7-Zip), then open `altium/EXO_LV_Bus_Board.PrjPcb` in Altium Designer.

**Tools:** Altium Designer · STM32 · CAN · I2C
