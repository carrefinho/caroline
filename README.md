![Caroline keyboard](docs/images/caroline-hero.jpg)

# Caroline

Caroline is a 36-key unibody split electrostatic capacitive (EC) keyboard featuring Direct EC for matrix sensing.

> Her name is Caroline. Remember that!

> [!WARNING]
> This is a work in progress.

## Design

- Minimal BOM EC sensing: no mux, op-amp, integrator cap, no nothing
- 36-key Treadstone staggered layout with QAZlice characteristics
- Seeed Studio XIAO **Plus** controller on ZMK firmware
    - nRF52840 Plus for wireless, SAMD21 Plus or RP2040 Plus for wired
- Low-power wireless with nRF52840
    - Over a month of battery life on 100 mAh, a fraction of the power draw of other wireless EC keyboards
    - Idle scan draws under 30µA, always ready to type with no wake-up delay
- Plate options for Topre-compatible aftermarket housings or self-contained Naevies EC switches

## Direct EC

![Caroline PCB: sense and strobe traces run straight from the EC pads to the XIAO](docs/images/caroline-direct-ec.png)

Conventional EC keyboards use an analog mux, op-amp, and integrating capacitor to scan the EC matrix. Direct EC omits all of those and instead does all the sensing inside the MCU, requiring zero external components, even fewer than that of a standard mechanical keyboard (no diodes or sockets). This makes the PCB significantly easier and cheaper to build, while also enabling very low power wireless operation. 

Caroline was built as a demonstrator for [zmk-direct-ec](https://github.com/carrefinho/zmk-direct-ec). For how Direct EC works in general, or to design your own Direct EC board, see the [Architecture Guide](https://github.com/carrefinho/zmk-direct-ec/blob/main/docs/architecture.md) and [PCB Design Guide](https://github.com/carrefinho/zmk-direct-ec/blob/main/docs/design-guide.md).

## Files

- [`caroline-pcb/`](caroline-pcb/): KiCad project
    - [View the PCB on KiCanvas](https://kicanvas.org/?github=https%3A%2F%2Fgithub.com%2Fcarrefinho%2Fcaroline%2Ftree%2Fmain%2Fcaroline-pcb)
- [`case/`](case/): STEP files for 3D printing
- [`ergogen/`](ergogen/): Ergogen config that generates key positions and reference outlines
- [`tools/`](tools/): helper scripts
    - [`pick_screws.py`](tools/pick_screws.py): picks optimal screw pattern for an even clamp (see [`caroline-pcb/`](caroline-pcb/README.md#screw-holes))

## Parts & Build Guide

[Find the Assembly Manual here.](https://carrefinho.pages.dev/caroline-manual/)

## Firmware

## Credits

- [dohn-joh/heatwave](https://github.com/dohn-joh/heatwave): layout, aesthetics, ergogen reference
- [apfel/daertwing](https://git.clacktal.es/apfel/daertwing/): layout reference
- [Madeline](https://40s.wiki/boards/madeline): aesthetics
- [Marbelymarble/Adalyn](https://github.com/Marbelymarble/Adalyn): layout reference for early experiments

## License

[CERN-OHL-P v2](LICENSE)
