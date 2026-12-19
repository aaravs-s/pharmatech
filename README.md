# PharmaTech Rx

An automated powder dispenser, it features 8 dispensing slots and a caracsual dispenser. It is a low cost pill compounder costing under ~$750, users can set custom recipes and the machine can dispense most different kinds of powders in rapid succession, never exceeding a 2% accuracy while being faster than manual compounding. It is relatively easy to assemble and is built with hobbyist electronics and hardware, any custom parts are either 3d printed or laser cut on wood.

## Why I made it

Compounding medication traditionally is a very involved and tedious process, you have to mantain incredibly high accuracy while being fast enough to compound several medications. Currently this is manually done at pharmacies however an automated machine could allow pharmacies to compound many more medications every day and be a lot more efficient. Having an automated approach also allows for better logging and allows pharmacies to pinpoint painpoints or track back when a specific medication was created.

## Pictures

The finished machine

![](docs/assets/photos/demo-machine-photo.png)

## Videos

Watch the machine working

- [Full machine dispensing 6 g granulated sugar](https://youtu.be/2B_qoMveCxg): The full 8-hopper machine dispensing fixed target

- [Single doser closed-loop test, 2 g target (1:13)](https://www.youtube.com/watch?v=9py9lcKt120): Early single-doser test: the touchscreen shows a 2.000 g target, dispensing in progress, and the balance lands at 1.999 g.

## Full 3D model

The September assembly in CAD with everything such as the carousel, funnels, lead screw, actuator, screen, and 3030 frame. This is the model that the image from the table is shown.

<img width="713" height="779" alt="image" src="https://github.com/user-attachments/assets/1e567da1-d159-4d4f-b541-9499c4295e6a" />


Onshape: https://cad.onshape.com/documents/e2fb2b451acf286ed66ba165/w/6cd2a3204126190097256c46/e/a24ad7b28850453fc00479b6?renderMode=0&uiState=6b073d85ecf010ccbc4620c0

<img width="748" height="840" alt="image" src="https://github.com/user-attachments/assets/494084c4-cf39-4161-8dbc-f7d7d911a8f5" />


## Schematic

There is no PCB in this machine but I made a a schematic. It covers the driver circuit, the Pi connections, and the enable routing. The pcb and schematic files are uploaded however they are scrapped versions of it, they were added incase anyone was wondering how they looked.

![PCB schematic: driver, Pi connections, enable routing, drawn properly instead of implied by jumper wire colors.](docs/assets/cad/pcb-schematic.png)

![The schematic on screen in the design tool.](docs/assets/photos/pcb-schematic-screen.jpg)

The board was never finalized, so it was scrapped. 

## Wiring

No PCB, so the wiring is on a half breadboard in a printed mount, with wires secured to one extrusion.

| Function | Arduino pins |
|---|---|
| Auger | STEP D9, DIR D8, ENABLE D10 — Timer1 hardware pulses |
| Disk | STEP D11, DIR D12, ENABLE D4 — Timer2; detent switch on D2 (INPUT_PULLUP, pressed on rim = LOW, released in detent = HIGH) |
| Linear actuator (TMC2209) | STEP D6, DIR D7 |
| Detent switch | COM → GND, NO → D2 |


## How to assemble

Assembly is relatevely simple compared to other machines, all parts can be custom made and the only mechanical part you need to buy is 3030 extrusion and T-Nuts which you can ethier handsaw or bansaw. For the most part the rest of the things you need to buy are ethier sensors, motors, etc. You will need to lasercut/3dp the rest of the mechanical parts. You can view the the onshape to see how to assemble the mechanism. 



## Operating it

I made a full 12-step procedure which is the project SOP (uploaded in repo as text file)



## BOM
This is the full buy list for the machine, it includes every part you would need to build the final machine directly and is seperated into different catagories so if you already had a similar part that could achieve that same functionality you could probably do some modifications and swap it in. In total this costed $852.72

### Motors & actuation — $241.92

| Item | Qty | Unit | Total | Notes |
|---|---:|---:|---:|---|
| [NEMA 17 stepper motor 59Ncm 2A (SunFounder, 48mm, 1m cable)](https://www.sunfounder.com/products/nema-17-stepper-motor-bipolar-2a-59ncm84oz-in-48mm-body-4-lead-w-1m-cable-and-connector-compatible-with-3d-printer-cnc?variant=43075870097643) | 1 | $17.99 | $17.99 |  |
| [NEMA 23 integrated closed-loop stepper (UIM5756PM, 1.26Nm)](https://a.co/d/08bgEv3a) | 2 | $80.99 | $161.98 | Auger + disk drives |
| [Mini linear rail actuator T6x1 + NEMA 11 (50mm travel)](https://a.co/d/0fofgCT4) | 1 | $49.96 | $49.96 | Clip-in motor lift / engage |
| [8x8mm aluminium plum shaft coupler (2-pack)](https://a.co/d/0g2YKYUk) | 1 | $11.99 | $11.99 | Auger shaft coupling |

### Electronics — $286.82

| Item | Qty | Unit | Total | Notes |
|---|---:|---:|---:|---|
| [Hosyond 7-inch IPS touchscreen 800x480 (DSI, Pi 4)](https://a.co/d/06i1ZUk2) | 1 | $38.99 | $38.99 | Pi kiosk display |
| [CableCreation USB-to-RS232 adapter (PL2303, DB9)](https://a.co/d/08KpdQpy) | 1 | $11.99 | $11.99 | Balance → Pi serial link |
| [Vilros Raspberry Pi 4 starter kit (4GB, case, 64GB card)](https://www.amazon.com/dp/B07XTRK8D4) | 1 | $134.99 | $134.99 | Runs the UI + scale controller |
| [Arduino Nano V3.0 ATmega328P (OSOYOO, CH340, USB-C, cable incl.)](https://osoyoo.store/products/osoyoo-nano-atmega328p-module-ch340-5v-16m-usb-c-micro-controller-board-for-arduino-nano-v3-0?variant=41096193081455) | 1 | $18.99 | $18.99 | Motion controller — added, was missing from Drive BOM |
| [BIGTREETECH TMC2209 stepper driver module](https://biqu.equipment/products/btt-tmc2209-stepper-driver?variant=20498074632290) | 1 | $7.89 | $7.89 | Actuator driver |
| [24V 15A switching power supply (360W)](https://a.co/d/06hBzdh4) | 1 | $33.99 | $33.99 | 24 V motor rail |
| [LM2596 buck converter modules (2-pack)](https://a.co/d/04SwvLTO) | 1 | $7.99 | $7.99 | Adjustable step-down rails |
| [UCTRONICS 5V 5A buck converter (2-pack)](https://a.co/d/03u8KRa7) | 1 | $14.99 | $14.99 | Pi 5 V rail |
| [24V-to-12V buck converter (Nicerity)](https://www.amazon.com/dp/B0F1MVR5BQ) | 1 | $7.00 | $7.00 | 12 V rail |
| [Half breadboard 400 tie-point + ZipWire kit (BUSBOARD BB400)](https://www.nassauelectrical.com/products/kit-bb400-zw-breadboard-400-with-zipwire?variant=41431664689215) | 1 | $10.00 | $10.00 | Electronics |

### Sensors — $126.99

| Item | Qty | Unit | Total | Notes |
|---|---:|---:|---:|---|
| [Bonvoisin Lab Analytical Balance 500g x 0.001g](https://a.co/d/0hR9bBPR) | 1 | $115.00 | $115.00 | Closed-loop weighing over RS232 |
| [KW11-3Z microswitches (10-pack, 5A 250V)](https://www.newegg.com/p/2TP-005G-00G84?item=9SIC5V5KVF2747) | 1 | $11.99 | $11.99 | Disk detent switch|


### Frame & hardware — $103.99

| Item | Qty | Unit | Total | Notes |
|---|---:|---:|---:|---|
| [3030 T-slot aluminium extrusion (silver)](https://www.amazon.com/dp/B0F5W96Y9V) | 1 | $54.99 | $54.99 | 3030 frame |
| [3030 corner connectors + T-screws (24-pack)](https://www.amazon.com/dp/B0BS6HPXKL) | 1 | $24.00 | $24.00 | Frame joints |
| [3030 T-nuts + hex socket screws](https://www.amazon.com/dp/B0F8Z85XWW) | 1 | $15.00 | $15.00 | Frame fastening |
| [M2.5 screw assortment (1400 pcs)](https://www.amazon.com/dp/B0G7H3S568) | 1 | $10.00 | $10.00 | Assembly screws |

### Filament & consumables — $93.00

| Item | Qty | Unit | Total | Notes |
|---|---:|---:|---:|---|
| [Food-safe PETG filament (transparent)](https://www.amazon.com/dp/B0FP34MJ94) | 2 | $22.00 | $44.00 | Powder-contact printed parts |
| [Overture PLA filament 1.75mm, 2kg spool (Black)](https://overture3d.com/products/overture-pla-3d-printing-filament-2kg) | 1 | $29.00 | $29.00 | Structural parts |
| [Acetone, 1 gallon (Klean-Strip)](https://www.homedepot.com/p/Klean-Strip-1-Gal-Acetone-Flammable-Paint-Solvent-GAC18/100141096) | 1 | $20.00 | $20.00 | Vapor smoothing (buy one gallon) |


**Total: $852.72**

## Known Issues

- **Small doses are not exact.** At 5 g target every powder lands within 0.3% error, but at a 0.055 g target, 5 of 8 powders miss the 3% target (flour 14.55%, powdered sugar 10.91%). 

- **No PCB.** 

- **No limit switches on the actuator.** The Actuator position is tracked in software. When you turn on machine you need to home actuator manually.
- **Disk is clockwise only, since detents only allow it to spin one direction.** 

Please let me know if you come across anything or have any questions!

