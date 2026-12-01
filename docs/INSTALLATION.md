# MFSW Controller: Installation & Assembly Manual

The MFSW Controller lets you fit a different multi-function steering wheel to your car. It sits in the steering wheel's LIN line, reads every button press (and the paddles), translates each one into what your car or radio already understands, and sends it on: as a LIN frame to the car, a CAN frame, a resistance for a resistor-ladder radio, or a switched 12 V output. It also drives the wheel's backlight from the car's dimming. Everything is set up from a phone over WiFi. This manual covers the plug and its pins, making up the loom, wiring it into the car, and setting it up, including the guided **Fit a new wheel** procedure.

It covers the MFSW Controller with firmware **1.12**, on the DevKit (V1 / V2) and S3 boards: both use the same 12-way plug with the same pinout. The one difference is pin 12, a second ground on the S3 board.

<!-- github-only -->
> [!TIP]
> A print-ready copy of this manual is in this folder: **[MFSW-Controller-Installation-Manual.pdf](MFSW-Controller-Installation-Manual.pdf)**. The full product README, with every setting and the LIN protocol details, is [here](../README.md).
<!-- /github-only -->

## Contents

<!-- toc -->
- [Before You Start](#before-you-start)
  - [What It Does](#what-it-does)
  - [Tools You'll Need](#tools-youll-need)
  - [The Order of Work](#the-order-of-work)
- [Plugs & Pins](#plugs--pins)
  - [Main Plug (12-way MX23A)](#main-plug-12-way-mx23a)
  - [Jumpers](#jumpers)
- [Making Up the Plug](#making-up-the-plug)
- [Wiring It In](#wiring-it-in)
  - [Good Practice](#good-practice)
  - [The Steering Wheel's LIN Wire](#the-steering-wheels-lin-wire)
  - [Power and Ground](#power-and-ground)
  - [Optional Outputs and Inputs](#optional-outputs-and-inputs)
- [First Power-Up & Setup](#first-power-up--setup)
  - [Connect to the Controller](#connect-to-the-controller)
  - [Wheel & Car](#wheel--car)
  - [Learn the Buttons: Fit a New Wheel](#learn-the-buttons-fit-a-new-wheel)
  - [Outputs per Button](#outputs-per-button)
  - [Backlight](#backlight)
- [Final Checks](#final-checks)
- [Firmware Updates](#firmware-updates)
- [Troubleshooting](#troubleshooting)
- [Specifications](#specifications)
- [Support](#support)
- [Disclaimer](#disclaimer)
<!-- /toc -->

## Before You Start

### What It Does

<p align="center"><img src="../Images/PCBOverview.png" width="380" alt="MFSW Controller board: the 12-way MX23A header on the left, ESP32 on the right"></p>

The controller is a man in the middle on the steering wheel's LIN bus:

- **LIN 1 (wheel side):** the controller is the LIN master. It polls the steering wheel for button presses and sends it the backlight level.
- **LIN 2 (car side):** it reads the car's dimming frame and passes each button on to the car (gateway / BCM) as the code the car expects.
- **CAN, resistive and high-side outputs:** the same button can also set a bit in a CAN frame, present a resistance to an aftermarket radio's steering-wheel input, or switch a 12 V output (up to 5 A) for a relay or light. A button can also change the mode of an **OpenHaldex** controller on the same CAN bus.

The wheel and the car are each set independently (PQ, MQB, MEB on the car side, plus several other wheel profiles), so any combination can be bridged.

### Tools You'll Need

- The JAE CT170-14B-MX23 crimper and thin-wall automotive wire, if you're making up your own loom ([Making Up the Plug](#making-up-the-plug))
- Wire strippers, solder or good crimp splices, heat-shrink, cable ties
- A multimeter
- A wiring diagram for your car, to find the steering wheel's LIN wire and an ignition feed
- Whatever your car needs to get at the steering column wiring
- A phone or laptop with WiFi, for setup

> [!WARNING]
> The steering wheel carries the **driver's airbag**. Disconnect the battery and follow the car maker's procedure before you unplug the wheel or work near the airbag or the clock spring.

### The Order of Work

1. Make up the loom and set the jumpers on the board.
2. Wire it in: power, ground, and the steering wheel's LIN wire (plus any outputs you want).
3. Power up, join the WiFi, and set the **Wheel Protocol** and **Chassis Protocol**.
4. Learn the buttons: **Buttons → Fit a new wheel**.
5. Test every button, then export a backup.

## Plugs & Pins

The board has one connection to the car: a 12-way **JAE MX23A** header (MX23A12NF1).

### Main Plug (12-way MX23A)

![Main plug, 12-way JAE MX23A: 1 +12 V, 2 ground, 3 LIN 1 wheel, 4 LIN 2 car, 5 / 6 CAN, 7 aux light, 8 radio, 9 5 V, 10 high-side, 12 ground (S3 board)](../Images/manual/plug-main.svg)

| Pin | Signal | Connect to |
|---|---|---|
| 1 | `PWR_IN` +12 V | **Ignition-switched** 12 V, fused |
| 2 | `GND` | Good ground |
| 3 | `LIN1` | The steering wheel's LIN wire (wheel side) |
| 4 | `LIN2` | The car's LIN wire that used to go to the wheel (gateway / BCM side) |
| 5 | `CHASSIS_CANH` | CAN High (radio, OpenHaldex or other CAN device) |
| 6 | `CHASSIS_CANL` | CAN Low |
| 7 | `ANALOG_LIGHT_IN` | Optional. 12 V PWM dash-light dimming signal (e.g. MK4 Golf), for the wheel backlight |
| 8 | `RA` | Optional. Resistive output to a radio's steering-wheel remote input (up to 10 kΩ) |
| 9 | `5V` | Optional. 5 V reference for radios: typically not needed |
| 10 | `OUTPUT1` | Optional. High-side 12 V output, up to 5 A, for a relay or light |
| 11 | Not used | |
| 12 | `GND` (S3 board) | S3 board: a second ground (optional). DevKit board: not connected |

<p align="center"><img src="../Images/PCBPinout.png" width="440" alt="The board's MX23A header, looking into it: top row pin 1 (right) to 6 (left), bottom row 7 (right) to 12 (left)"></p>

Every pin number in this manual is the board header's. Looking into the **header on the board** (above), the top row runs pin 1 (right) to pin 6 (left), and the bottom row pin 7 (right) to pin 12 (left). When you make up or check a loom, match each wire to the header pin it lands on.

### Jumpers

<p align="center"><img src="../Images/PCBJumpers.png" width="300" alt="Board jumpers: LIN1_MASTER, LIN2_MASTER and R_TERM1 next to the MX23A header"></p>

| Jumper | What it does | Setting |
|---|---|---|
| **LIN1_MASTER** | Master pull-up on LIN 1 (pin 3, the wheel side) | **Fitted.** The wheel needs a master, and on its side that's the controller |
| **LIN2_MASTER** | Master pull-up on LIN 2 (pin 4, the car side) | In a car the BCM / gateway is the LIN master on the car side and already provides the pull-up, so this one can typically be **removed**. Fit it only if nothing on the car side is a master (on the bench, for example) |
| **R_TERM1** (R_TERM on the S3 board) | CAN termination resistor | **Fitted** if the controller is the only device on its CAN network. **Remove** it if other devices already terminate the bus (e.g. you've joined the car's CAN bus) |

## Making Up the Plug

Here's the plug in loom terms: what goes in each cavity, a suggested wire size, and where it goes in the car. Leave out anything you're not using.

| Cavity | Signal | Suggested wire | Goes to in the car |
|---|---|---|---|
| 1 | +12 V ignition | 1.25 mm² | Ignition-switched 12 V, through an inline 3 A fuse |
| 2 | Ground | 1.25 mm² | Chassis ground near the steering column |
| 3 | LIN 1 | 0.5 mm² | The steering wheel's LIN wire, on the wheel side of the cut |
| 4 | LIN 2 | 0.5 mm² | The same LIN wire, on the car side of the cut (to the gateway / BCM) |
| 5 | CAN High | 0.5 mm², twisted with 6 | CAN High of the radio / OpenHaldex / CAN device |
| 6 | CAN Low | 0.5 mm², twisted with 5 | CAN Low of the same device |
| 7 | Aux light in | 0.5 mm² | Dash-light PWM dimming wire (cars without a LIN light frame, e.g. MK4 Golf) |
| 8 | Radio resistive out | 0.5 mm² | The radio's steering-wheel remote input |
| 9 | 5 V out | 0.5 mm² | The radio's remote reference, only if its instructions ask for one |
| 10 | High-side out | 1.25 mm² | Relay coil or light; the load's other side to ground |
| 11 | Not used | | Leave empty |
| 12 | Ground (S3 board) | 1.25 mm² | Optional second chassis ground. Leave empty on the DevKit board |

A plain wheel swap on a car that already has a LIN wheel needs cavities **1 to 4** only. The cavity numbers are the board header's.

<!-- shared:mx23a-plugs -->
The MFSW Controller plugs into the car through a **JAE MX23A** sealed automotive connector (12 ways): the plug on your loom latches onto the header on the board. If your module came with a harness, this plug is already made up. If you're building your own loom (or extending one), this is how it's made.

#### What You Need

| Item | Part | Notes |
|---|---|---|
| Plug housing | JAE MX23A12 receptacle (cable side) | Comes with its orange **front cap** (the retainer that locks the contacts in) |
| Contacts | JAE **M23S05K351** female crimp contact, tin plated | One per wire. Takes 0.5 to 1.25 mm² (20 to 16 AWG) wire |
| Crimp tool | JAE **CT170-14B-MX23** hand crimper ("the MX crimper") | Ratcheting, two crimp sizes on one reversible crimper |
| Wire | Thin-wall automotive wire (AVSS / FLRY-B), 0.5 to 1.25 mm² | 0.5 mm² for signals and CAN, 0.85 to 1.25 mm² for the main power and ground |
| Wire strippers, small flat screwdriver or pick, multimeter | | The screwdriver is only for undoing a mistake |

#### Wire Sizes and the Crimper

The crimper has two crimp sizes, one on each end of the crimper block. The wire size is printed on the front of the block: the end marked **0.5 / 0.85** does 0.5 and 0.85 mm² wire, the end marked **1.25** does 1.25 mm². To change over, pull out the yellow retaining pin, turn the block over so the size you want faces down, line up the marks on the two halves, and push the pin back in.

| Wire | Insulation OD | Strip length | Crimper end | Crimp height (JAE spec) |
|---|---|---|---|---|
| 0.5 mm² (20 AWG) | about 1.6 mm | 3.7 to 4.3 mm | 0.5 / 0.85 | 1.075 to 1.175 mm |
| 0.85 mm² (18 AWG) | about 1.8 mm | 3.7 to 4.3 mm | 0.5 / 0.85 | 1.125 to 1.225 mm |
| 1.25 mm² (16 AWG) | about 2.1 mm | 3.7 to 4.3 mm | 1.25 | 1.225 to 1.325 mm |

> [!NOTE]
> The tool needs a firm squeeze (about 300 N) and only releases once the crimp is complete. Don't force the handles open half way: squeeze until the ratchet lets go.

#### Step 1: Strip the Wire

![A good crimp: strip length, wire barrel, insulation barrel and bell-mouth](../Images/manual/mx23a-crimp-anatomy.svg)

1. Strip **4 mm** of insulation (3.7 to 4.3 mm). Use a proper stripper so no strands are nicked or cut.
2. Keep the strands straight and together: give them a light twist if they've splayed. Throw away any end with cut or damaged strands and strip it again.

![Wire preparation: splayed, cut or nicked strands are rejects](../Images/manual/mx23a-wire-prep.svg)

#### Step 2: Crimp the Contact

1. Open the handles fully (if they won't open, squeeze until the ratchet releases).
2. Push the contact in from the front of the tool along the terminal guide, open barrels facing up into the crimper, until its tip stops.
3. Lay the stripped wire into the contact so that **the end of the insulation sits in the gap between the two barrels**: bare strands in the front (wire) barrel, insulation in the rear (insulation) barrel. The tool has no wire stop, so line it up by eye.
4. Hold the wire and contact still and squeeze the handles steadily until the ratchet releases. The crimp is done.
5. Open the handles and slide the crimped contact out.

#### Step 3: Check Every Crimp

A good crimp has all of these:

- the strand tips just poke out of the front of the wire barrel
- no insulation inside the wire barrel, and no loose strands between the two barrels
- the insulation barrel is wrapped round the insulation
- a small flare (bell-mouth) at the back edge of the wire barrel
- it passes a firm tug: the wire must not move in the contact

If one isn't right, cut it off and start again with a new contact. Contacts are single use.

#### Step 4: Fit the Contacts into the Plug

![MX23A plug: strip, crimp, insert until it clicks and tug, then push the front cap home](../Images/manual/mx23a-assembly.svg)

1. Work from the pinout table in this manual, which is numbered from the board's header. The cavity numbers are moulded on the plug housing: match them to the header, not by counting.
2. Keep the orange front cap **off** the housing for now. Push each contact in **from the wire side**, the same way up as the others, until it clicks into place.
3. Give each wire a gentle tug. A contact that pulls back out wasn't fully home: push it in again.
4. When every wire is in, fit the front cap last and push it fully home: it locks every contact in place. It only goes all the way when every contact is fully seated, so if it won't go, one of them isn't.
5. Check each pin end to end with a multimeter (continuity from the plug cavity to the far end of its wire) before plugging into the module.

> [!TIP]
> Wrong cavity? Take the front cap off, then lift the contact's locking latch through the front of the cavity with a fine pick and draw the wire out from the back. Use a new contact if the old one has been bent.

#### Step 5: Plug In

Push the plug straight onto the header on the board until the latch clicks over. To unplug, press the latch and pull the **plug**, never the wires.
<!-- /shared:mx23a-plugs -->

## Wiring It In

### Good Practice

<!-- shared:wiring-practice -->
- **Disconnect the battery** before you cut into or splice any wiring, and reconnect it last.
- **Fuse the feed.** Take power through a fuse (a 3 A fuse is plenty) as close as possible to where you tap into the supply.
- **Use the right supply.** The MFSW Controller wants **ignition-switched 12 V** (live only with the ignition on). If you use the high-side output, its load is fed through the controller too: size the fuse for it.
- **Good grounds.** Use a clean, bare-metal chassis point or the car's own ground at the cluster / ECU. A poor ground is the most common cause of odd readings.
- **Splice properly.** Solder and heat-shrink, or use good-quality crimp splices. Avoid scotch-locks / T-taps: they work loose.
- **Route it safely.** Keep the loom away from ignition HT leads, coils, hot or moving parts, and tie it to existing looms. Use grommets wherever it passes through metal.
- **CAN wires.** Where there are CAN High / CAN Low wires, keep them twisted together as a pair all the way.
<!-- /shared:wiring-practice -->

### The Steering Wheel's LIN Wire

The controller goes **in series** with the wheel's single LIN wire:

1. Find the steering wheel's LIN wire on your car's wiring diagram (it runs from the wheel through the clock spring to the gateway / BCM).
2. **Cut it** somewhere you can reach and work on comfortably.
3. Wheel side to **pin 3** (LIN 1). Car side to **pin 4** (LIN 2).
4. Don't join the two ends back together anywhere else: the controller now sits between them.

The wheel keeps its own power, ground, horn and airbag wiring from the car: only its LIN wire is cut.

**Car without a LIN wheel.** The wheel still talks to the controller over LIN, so:

1. Give the wheel its own fused **12 V** and **ground**.
2. Run the wheel's LIN wire to **pin 3** (`LIN1`, wheel side): it's still needed.
3. Leave **pin 4** (`LIN2`, car side) empty: there's no car-side LIN. The buttons reach the radio or car over CAN (pins 5 / 6), the resistive output (pin 8) or the high-side output (pin 10) instead.

### Power and Ground

1. **Ground** (pin 2) to a good chassis ground. On the S3 board, pin 12 can carry a second ground.
2. **+12 V** (pin 1) to an ignition-switched, fused feed. The controller is designed to run with the ignition: its WiFi turns itself off when not in use, and an ignition cycle brings it back.

### Optional Outputs and Inputs

- **CAN** (pins 5 and 6): to the CAN High / Low of the device you want to talk to. **Broadcast over CAN is off by default:** turn it on in **Setup → Advanced**, which also sets the ID and bus speed. It sends an 8-byte button frame, on ID `0x1E0` at 500 kbit/s unless you change them. Set the **R_TERM1** jumper to suit (see [Jumpers](#jumpers)).
- **OpenHaldex:** wire pins 5 / 6 to the same CAN bus as the OpenHaldex, and turn on **Broadcast over CAN** on the OpenHaldex: it's needed both to accept the mode change and to confirm it.
- **Resistive radio** (pin 8): to the radio's steering-wheel remote input. Each button's resistance is set in the button table; use **Diagnostics → Test Resistance** or your radio's documentation to find the values. Pin 9 (5 V) is only for radios that want a reference.
- **High-side output** (pin 10): switches 12 V, up to 5 A, while a button is held (or latched on and off). For a bigger load, drive a relay with it.
- **Aux backlight** (pin 7): the car's 12 V PWM dimming signal, on cars without a LIN light frame. Calibrate it in **Setup → Aux Backlight Calibration**.

## First Power-Up & Setup

### Connect to the Controller

1. Turn the ignition on.
2. On your phone, join the WiFi network **MFSWController** (open, no password) within 5 minutes of switching on.
3. Open **192.168.1.1** (or **mfsw.local**) in the browser.

The page has six tabs: **Dashboard**, **Setup**, **Buttons**, **Diagnostics**, **CAN Logger** and **OTA**. Settings save as you change them (the button table has its own **Save Setup**). One minute after the last phone disconnects, the WiFi turns off to save power: turn the ignition off and on to get it back.

<p align="center"><img src="../Images/ui-setup.png" width="250" alt="Setup: Wheel and car card with Wheel Protocol, Chassis Protocol and the activation preset"> <img src="../Images/ui-dashboard.png" width="250" alt="Dashboard: active button and the CAN output frame"></p>

### Wheel & Car

**Setup → Wheel & car** says what's fitted and what the car expects:

| Setting | What to pick |
|---|---|
| **Wheel Protocol** | The wheel that's fitted: PQ (older VAG), MQB (2016+ / Evo), VAG LIN 1.3 (Audi A4 / A8, early Golf 5 / Leon / Octavia 2), VW Up! / Citigo / Mii, Volvo P1, Volvo P3, BMW E-series / Mini (listen only), or Custom |
| **Activation preset** | MQB wheels only: **Older MQB (FF 00 00)** or **MQB Evo (81 64 40)**. Without the right one an MQB wheel won't report its buttons |
| **Chassis Protocol** | The car: **MQB**, **PQ** or **MEB** (ID.x, pre-2024) |

When you change either protocol the page offers to update the buttons it knows a code for, and leaves rows you've learned alone.

A banner at the top of the Dashboard appears if the wheel doesn't answer as the chosen Wheel Protocol (with a one-click **Switch**), if it finds an unknown wheel, or if nothing answers on LIN 1.

> [!NOTE]
> The VW Up!, Volvo, BMW and Custom wheel profiles are new in 1.12 and haven't been tested on a real wheel yet.

### Learn the Buttons: Fit a New Wheel

The controller translates each press: the code a button sends on the wheel bus (**From wheel**) is passed on as the code the car already understands (**To car**). **Buttons → Fit a new wheel → Start** walks you through it. Start with the car's **own** wheel (or one the car already understands) fitted and working. If the To car codes are already set, **The car's codes are already set** skips step 1.

[![Fitting a new steering wheel, step by step (90 s video)](../Images/manual/mfsw-initial-setup.png)](video/mfsw-fit-new-wheel.mp4)

1. **Current wheel.** The page asks for each button in turn ("Press *Volume +* on your current wheel") and moves on when it hears it. Scroll rows ask for one click up or down, long-press rows for a hold. **Skip** leaves a row as it is. At the end each code is saved into **To car**.

   <p align="center"><img src="../Images/manual/mfsw-step1.png" width="460" alt="Step 1: learn the original buttons"></p>

2. **Swap.** Turn the ignition off, fit the new wheel (LIN, power, ground, horn / paddles), and turn the ignition on. Rejoin the **MFSWController** WiFi if the phone dropped it, and pick the new wheel's **Wheel Protocol** (and activation preset for MQB). The page scans LIN 1 and says what it found. **Next** is enabled once the wheel answers. The page remembers where it was across the ignition cycle.

   <p align="center"><img src="../Images/manual/mfsw-step2.png" width="460" alt="Step 2: fit the new wheel"></p>

3. **New wheel.** "Press the button you want to do *Volume +*". The press goes into **From wheel** and the page moves on. **Not on this wheel** turns a row off; **+ Add extra button** adds one the old wheel didn't have. Turning a scroll wheel *down* hands over to the scroll wheel wizard.

   <p align="center"><img src="../Images/manual/mfsw-step3.png" width="460" alt="Step 3: map the new buttons"></p>

4. **Test & save.** The table is saved, and each press on the new wheel lights its row. Warnings list rows that now do nothing. **Export backup** downloads the configuration.

   <p align="center"><img src="../Images/manual/mfsw-step4.png" width="460" alt="Step 4: test and save"></p>

> [!TIP]
> No wheel to learn from? Type the car's codes into **To car** by hand (hex, e.g. `0E`). If a button isn't captured, watch **Diagnostics → LIN Monitor** while you press it to find the frame and byte that change.

### Outputs per Button

Each row of the button table (up to 24) sets what that button does besides the To car code: **CAN Byte / Bit**, **Resistive Output (Ohm)**, **MOSFET** (high-side output while pressed), **Latch** (press on, press off), and **OpenHaldex** with its **OH Mode** (a fixed mode or Push-to-Next). Press **Save Setup** when you're done.

### Backlight

The wheel's backlight comes from, in order: the **Aux** PWM input (pin 7), a **Forced** fixed brightness, or the car's own LIN dimming passed through. Set the source in **Setup → Advanced**. For the Aux input, calibrate with **Learn Dim** and **Learn Bright** under **Aux Backlight Calibration**, with the dash lights at each end of their range.

## Final Checks

- [ ] Plug fully home on the board (latch clicked), loom tied up clear of the steering column's moving parts
- [ ] +12 V on pin 1 only with the ignition on, and fused
- [ ] LIN wire: wheel side on pin 3, car side on pin 4, the cut ends not joined anywhere else
- [ ] Jumpers set: LIN1_MASTER fitted; LIN2_MASTER removed unless nothing on the car side is a LIN master; R_TERM1 set for your CAN network
- [ ] **Diagnostics → System Health:** LIN 1 (and LIN 2, CAN where used) healthy
- [ ] Every button tested on the Dashboard (Active Button) and in the car
- [ ] Wheel backlight follows the dash lights
- [ ] No new warning lights on the dash
- [ ] Configuration exported (**Buttons → Export**)

## Firmware Updates

Updates are done over WiFi from the **OTA** tab:

- **Update from GitHub:** join the controller to your home WiFi in the **Home WiFi (Bridge Mode)** card, put your phone on the same network, open the address the card shows, and press **Check for updates**.
- **Update from Files:** download `littlefs.bin` and `firmware.bin` from the newest `Releases/V…` folder on GitHub (`V…-S3` for the S3 board) and upload them, **Filesystem** first, then **Firmware**.

If the web interface is ever lost part-way through an update, the controller serves a recovery page at the same address with the same two uploads. USB is only needed for a first install, from the [Forbes Automotive Firmware Updater](https://forbes-automotive.com/pages/module-software-updater). Export your configuration before updating.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No **MFSWController** WiFi | WiFi off: more than 5 minutes after power-up, or 1 minute after the last phone left | Turn the ignition off and on, and join straight away |
| "Nothing answered on LIN1" banner | No power / ground at the wheel, LIN wire on the wrong pin, or an older board | Check the wheel's power and ground, and the LIN wire on pin 3; on early boards turn on **Setup → Advanced → Legacy PCB (swap LIN RX/TX)** and reboot |
| "Unknown wheel" banner | A wheel the firmware doesn't recognise | Export the **LIN Monitor** log and send it to Forbes Automotive |
| MQB wheel answers but no buttons | Wrong activation preset | Try the other preset (Older MQB / MQB Evo) |
| A button does nothing in the car | Its To car code isn't what the car expects | Re-learn it with the car's own wheel, or check the Chassis Protocol |
| Button not captured by Learn | It's on a byte or frame Learn isn't watching | Watch the LIN Monitor while pressing it, then type the value in |
| Wheel backlight stays off or doesn't dim | Wrong backlight source, or the aux input not calibrated | Check the source in Setup → Advanced; Learn Dim / Learn Bright |
| No CAN output | Broadcast over CAN still off (the default), wrong bus speed, or termination | Turn on **Broadcast over CAN** in Setup → Advanced and check the ID and speed; set R_TERM1 to suit |
| OpenHaldex doesn't change mode | OpenHaldex not broadcasting, or not on the same CAN bus | Turn on **Broadcast over CAN** on the OpenHaldex; check pins 5 / 6 |
| Radio ignores the resistive output | Resistances don't match the radio's ladder | Find the values with **Diagnostics → Test Resistance** |

## Specifications

| Item | Value |
|---|---|
| Supply | 12 V nominal, ignition switched |
| LIN | Two buses: LIN 1 (wheel, controller is master), LIN 2 (car); 19.2 kbit/s (9600 for the Volvo / BMW profiles) |
| CAN | 500 kbit/s default (250 / 125 / 100 selectable); button frame ID `0x1E0` default |
| Resistive output | X9C10X digital potentiometer, up to 10 kΩ, set per button |
| High-side output | Switched 12 V, up to 5 A |
| Aux light input | 12 V PWM dimming signal |
| Button map | Up to 24 rows, exported / imported as JSON |
| Controller | ESP32 DevKit V1 (V1 / V2 boards) or ESP32-S3-WROOM-1 (S3 board) |
| Connector | JAE MX23A 12-way header (MX23A12NF1), same pinout on both boards; pin 12 is a second ground on the S3 board |
| Setup | WiFi access point **MFSWController**, 192.168.1.1 / mfsw.local |
| Power saving | WiFi off 1 minute after the last phone disconnects (5 minutes after power-up if nobody joins) |

## Support

<!-- shared:support -->
- **Firmware updates:** over WiFi from the module's **OTA** tab, or by USB from the [Forbes Automotive Firmware Updater](https://forbes-automotive.com/pages/module-software-updater) (Chrome or Edge on a computer).
- **Source code, releases and issues:** [Forbes-Automotive/MQBSteeringWheelController on GitHub](https://github.com/Forbes-Automotive/MQBSteeringWheelController)
- **Shop and contact:** [forbes-automotive.com](https://forbes-automotive.com)

When asking for help, include the firmware version (shown in the web interface header), your car, and a photo of the wiring at the module.
<!-- /shared:support -->

## Disclaimer

<!-- shared:disclaimer -->
Forbes Automotive is not responsible for any damage or loss to your vehicle or its contents during or after fitting the MFSW Controller. By using the product you confirm that you have read and understood this disclaimer and release Forbes Automotive from liability for any such damage or loss.

**Vehicle-specific values.** Button codes, LIN frame IDs, resistances and calibration are car- and wheel-specific. Check every output against your own car and radio before relying on it. The steering wheel carries the driver's airbag: Forbes Automotive accepts no responsibility for any incident arising from work on or near it.

**Limitation of liability.** In no event shall Forbes Automotive be liable for any direct, indirect, incidental, consequential, special or punitive damages arising out of or in connection with the installation or use of the MFSW Controller, whether in contract, tort, strict liability or any other legal theory.

**Off-road use.** This product is intended for off-road and motorsport use only. It is your responsibility to check that your vehicle remains legal and roadworthy where you drive it.

**Warranty.** Forbes Automotive makes no warranties, express or implied, about the product, including any warranties of merchantability or fitness for a particular purpose. Your statutory rights are not affected.

**Open source.** The firmware and web interface are open source. If you change them, you take responsibility for what your changed version does.
<!-- /shared:disclaimer -->
