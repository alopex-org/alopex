# Alopex roadmap

This page lists what is decided, what is still open, and the work in the order it should happen.
Background: [FEASIBILITY.md](FEASIBILITY.md) for the research, [DESIGN.md](DESIGN.md) for how the project is set up.
Technical words are explained in the [glossary](GLOSSARY.md).

## Where things stand

- **Done:** task T0, the research and this repository, on 2026-11-20.
- **Decided, and confirmed at the founding meeting on 2026-11-24:** the project is separate from FoxieOS, and lives in the `alopex-org` GitHub organization ([DESIGN.md](DESIGN.md#key-decisions)).
  The device has a built-in LoRa mesh radio ([LORA.md](LORA.md)).
- **Decided at the founding meeting, 2026-11-24:** the device is a cyber-deck whose primary purpose is to be user-serviceable and portable, with LoRa, Wi-Fi and hardware kill switches, pocket-sized if possible, and running a Linux distribution for now ([CYBERDECK.md](CYBERDECK.md#what-is-decided)).
  Its main board, screen and controls, power, case and other radios are open.
- **Founding meeting, 2026-11-24:** the members chose the maintainer and confirmed the project's foundations ([governance](https://github.com/alopex-org/.github/blob/main/GOVERNANCE.md#the-founding-meeting)).
  The meeting also took decision D5: a prototype first, then a product.
- **Maintainers, 2026-11-26:** the maintainer chosen at the meeting appointed two more, @evansyrsiris and @Leandros64, as the meeting foresaw ([governance](https://github.com/alopex-org/.github/blob/main/GOVERNANCE.md#maintainers)).
- **Decided 2026-12-23:** the cyber-deck doesn't connect to mobile networks (decision D2), its prototypes stay with the maintainers (decision D3), and it comes with Meshtastic, with MeshCore for users who install it (decision D4).
- **Shortlist, 2026-11-24:** the boards most in view for the main board, for now: the Raspberry Pi 5, the Orange Pi 5 and 6, the Raspberry Pi Zero 2 W, and LattePanda's x86 boards ([SHORTLIST.md](SHORTLIST.md)).
  None is chosen; the main board is decision D1.
- **Earlier proposal:** a Raspberry Pi handheld as the first prototype ([HANDHELD.md](HANDHELD.md)); it is now one option for the cyber-deck, not a plan.
- **Next:** task T1, the cyber-deck's requirements.
  It needs no decision and no money.

## How to read this page

- **Decisions (D1–D6)** are questions the maintainers answer.
  Each one lists the options and a recommendation.
- **Tasks (T0–T7)** are the pieces of work, in order.
  Each one says what it needs first, what to do, when it is finished, and what to share afterwards.
- **Checks (C1–C17)** are facts to confirm before the task that relies on them.
  A ⚠ in the other docs usually points to one of them.
- **On GitHub,** each decision, task and check also has an issue, and each phase below is a [milestone](https://github.com/alopex-org/alopex/milestones).
  This page is the plan; the issues track progress and discussion ([CONTRIBUTING.md](../CONTRIBUTING.md#issues-and-labels)).
- **Who does each task:**
  - **Code:** a change to files, made in a pull request.
    Anyone can do it.
  - **Hands-on:** work on a board, a module or a device.
    A maintainer does it, or approves each step.
  - **Maintainer only:** contacting companies, agreements, purchases, money and keys.
    Others may draft the documents for these steps, but only a maintainer sends or signs them.

## Phases

1. **Requirements:** what the cyber-deck is for and what it must have (T1).
2. **Bench work:** trying candidate hardware on development boards (T2), and the LoRa radio (T6).
3. **A prototype:** decision D1, taken on what the first two phases show, then a prototype built in small numbers.
   A product follows once the prototype proves the design (decision D5).

## Decisions

| ID | Question | Status | Needed by |
|---|---|---|---|
| [D1](#d1-route-to-a-prototype) | How is the cyber-deck built, and around what main board? | Open | A prototype |
| [D2](#d2-cellular-or-wi-fi-only) | Does the cyber-deck connect to mobile networks, or not? | Decided 2026-12-23: no, Wi-Fi only | D1 |
| [D3](#d3-sharing-prototypes) | Do prototypes stay with the maintainers, or reach other enthusiasts, and how? | Decided 2026-12-23: they stay with the maintainers | D1 |
| [D4](#d4-lora-mesh-network) | Which LoRa mesh network does the device come with: Meshtastic, MeshCore or both? | Decided 2026-12-23: Meshtastic, and MeshCore if the user installs it | T6 |
| [D5](#d5-prototype-or-product) | Does the project stop at a prototype, or aim at a product it sells? | Decided 2026-11-24: a prototype first, then a product | D1, D3, T4, T5 |
| [D6](#d6-operating-system-of-the-first-prototype) | What operating system does the cyber-deck run? | Decided 2026-11-24: a Linux distribution, for now | D1 |

### D1: route to a prototype

How the cyber-deck is built, and around what main board.
Open; needed before a prototype is built.

- **Options,** none of them preferred yet:
  - a ready-made board, such as a single-board computer, in a case of the project's own;
  - a computer module on a board of the project's own (a carrier board).

  A main board around a cellular module was a third option, until decision D2 chose no mobile networks.

  Whatever is chosen has to run a Linux distribution, fit a pocket-sized device if possible, and let the owner service it.
  [SHORTLIST.md](SHORTLIST.md) compares the boards most in view on 2026-11-24: the Raspberry Pi 5 and Zero 2 W, the Orange Pi 5 and 6, and LattePanda's x86 boards.
  [CARRIERS.md](CARRIERS.md) and [MU-CARRIERS.md](MU-CARRIERS.md) look at carrier boards for Raspberry Pi's Compute Module 5 and for the LattePanda Mu, and at what a carrier of the project's own would take.
  [BOARDS.md](BOARDS.md) compares boards researched for the earlier phone plan, and [HANDHELD.md](HANDHELD.md) works out one option, a Raspberry Pi handheld, larger than pocket-sized; task T1's requirements may point to others.
- Working with a phone maker, and having an ODM build a phone, are routes to a product, which decision D5 puts after the prototype ([DESIGN.md](DESIGN.md#prototype-or-product)).
- **Recommendation:** decide after task T1 and the bench work in task T2.
  Never a device designed directly with a chip maker.

### D2: cellular or Wi-Fi only

Whether the cyber-deck also connects to mobile networks.
**Decided 2026-12-23: no. It has Wi-Fi and LoRa, and doesn't connect to mobile networks.**

This keeps the cellular module, the mobile networks' approval and their patent licences out of the project.

**Options weighed:**

- A **Wi-Fi-only device**, such as a tablet, needs no cellular module, no approval from mobile networks and no mobile-network patent licences.
- A **cellular device,** like a mobile phone, works wherever there is a mobile network, and costs more at every step.

### D3: sharing prototypes

Who gets the prototypes, and how.
**Decided 2026-12-23: prototypes stay with the maintainers, who build and keep them.**

Until the project moves from the prototype to a product (decision D5), it sells nothing.
But whoever puts a device on the market carries the certification, patent and EU duties ([FEASIBILITY.md](FEASIBILITY.md#certification-patents-and-eu-rules)).
⚠ Whether handing a prototype to someone counts as putting it on the market is not confirmed; check C12 comes before anyone changes this decision.
Whether the design files are published wasn't part of the decision.

- **Options weighed:**
  - prototypes stay with the maintainers, who build and keep them;
  - the design files are published, and other enthusiasts build their own;
  - the project builds a few extra devices and hands them to other enthusiasts.

### D4: LoRa mesh network

Which mesh network the LoRa radio runs.
**Decided 2026-12-23: both. The device comes with Meshtastic, and its user can install MeshCore instead.**

The radio runs one network at a time, so the prototype has only Meshtastic to set up, and needs a LoRa board that both projects support ([LORA.md](LORA.md#boards-that-run-either-network)).

- **Options weighed** ([LORA.md](LORA.md#the-mesh-networks)):
  - **Meshtastic:** the largest network, under the GPL-3.0 licence; messages spread to every neighbour, which needs no planning but uses more airtime.
  - **MeshCore:** under the MIT licence; messages travel through fixed repeaters, which works better at scale where repeaters exist.
  - **Both:** hardware that runs either network's software, with one as the default and the other installable by the user.
  - **Reticulum:** the most general, but its licence keeps it out of Debian and F-Droid.
- **Why:** more people use Meshtastic, and check C10 confirmed that one LoRa design runs either.

### D5: prototype or product

Whether the project stops at a prototype or aims at a product it sells.
**Decided at the founding meeting, 2026-11-24: a prototype first, then a product, once the prototype proves the design.**

An earlier version of this roadmap recorded "a prototype, not a product" as decided on 2026-11-21, before the team had agreed on it ([DESIGN.md](DESIGN.md#prototype-or-product)).
How and when the product follows, and with whom, are open.

- **Options the meeting weighed:**
  - a prototype only, for the maintainers and other enthusiasts, with nothing sold;
  - a prototype first, then a product, once the prototype proves the design;
  - a product from the start, through a partner that already makes devices or an ODM (tasks T4 and T5, researched for a phone).
- A product means a company of the project's own or a partner, funding, certification, patent licences and the EU's update and spare-part duties ([FEASIBILITY.md](FEASIBILITY.md#certification-patents-and-eu-rules)).
- Tasks T1–T3 lead to the prototype; tasks T4 and T5 belong to the product that follows it.

### D6: operating system of the first prototype

What operating system the cyber-deck runs.
**Decided at the founding meeting, 2026-11-24: a Linux distribution, for now.**

The project was set up to build hardware for an operating system based on Android.
[FoxieOS](https://github.com/alopex-org/foxieos), the organization's operating-system project, is made for the cyber-deck, on a Linux distribution; which distribution is FoxieOS's own decision.
"For now" leaves room to revisit this later.

- **What it means for the hardware:** every part the cyber-deck has needs a Linux driver, and the main board needs good Linux support (decision D1).
- The bench work in tasks T2 and T7 can use any Linux distribution that runs, since it tests the hardware.

## Tasks

Work in this order, unless a task's needs allow another.

### T0: research and repository

Done 2026-11-20: this repository, with the research in [FEASIBILITY.md](FEASIBILITY.md).

### T1: hardware requirements

The list of what the cyber-deck must offer.
**Code.** Can start now.

- Write `docs/REQUIREMENTS.md` as a draft for the maintainers: what the cyber-deck must have, each requirement with its reason and source.
  Start from what is decided ([CYBERDECK.md](CYBERDECK.md#what-is-decided)): user-serviceable as the primary purpose, LoRa, Wi-Fi and hardware kill switches, pocket-sized if possible, a Linux distribution for now.
  Where the members disagree, list the options instead of choosing one.
- Cover at least the questions in [CYBERDECK.md](CYBERDECK.md#what-is-undecided):
  - what user-serviceable means in practice: which parts the owner can open up and replace (battery, screen, keyboard, radios, storage), with which tools, and whether spare parts and repair guides are published;
  - a size target for "pocket-sized", and what gives way if everything doesn't fit;
  - its screen, and how it is typed on and controlled;
  - its main board, its Linux support, and how long its software gets fixes;
  - how the LoRa radio and Wi-Fi are built in, and for which bands ([LORA.md](LORA.md));
  - its other radios: Bluetooth, satellite positioning;
  - its power: battery, charging and battery life;
  - which parts the hardware kill switches turn off;
  - other privacy and security questions, such as secure boot; if it has secure boot, who holds the key ([DESIGN.md](DESIGN.md#each-party-keeps-its-own-keys));
  - how the case is made.
- The earlier research can help: GrapheneOS's published device requirements (check C1), and the parts worked out in [HANDHELD.md](HANDHELD.md) and [LORA.md](LORA.md).
- Note which of the conditions in FoxieOS's decision D9 each requirement meets.

**Finished when** the list exists, every requirement gives its reason and source, and the maintainers have reviewed it.
**Share** the open questions the list raises.

### T2: development board bring-up

Trying candidate boards for the cyber-deck on the bench.
**Hands-on.** Needs task T1 and checks C9 and C15, and the maintainers to buy the boards.

- Pick two or three boards that task T1's requirements point to.
  [SHORTLIST.md](SHORTLIST.md) compares the boards most in view for the cyber-deck; [BOARDS.md](BOARDS.md) compares the boards researched for the earlier phone plan, mainly RISC-V boards.
- Start a Linux distribution on each (decision D6); for the bench, any distribution that runs on the board is enough to test it.
  Note how well the board's parts work with Linux, and how easy the board is to service.
  A build can take hours, so keep the build log.
- If the board has secure boot, try it with a dev key, never a key that will sign anything published, and practise fusing only on a board bought for that purpose, with a maintainer's go-ahead for each step.
- Record the work in `docs/bench/<board>.md`: how long it took, the kernel version and software the board's maker provides, and what got in the way.

**Finished when** each board starts a system and its record is committed.
**Share** a summary of the build logs, the start-up results and the records.

### T3: cellular module evaluation kit

Trying a cellular module on its evaluation kit.
Not needed: decision D2 chose no mobile networks.
The steps below, and checks C4 and C5, were written for the earlier phone plan, around an Android BSP, and are kept only in case D2 is revisited.
**Hands-on.** Needs task T2 and checks C4 and C5, and the maintainers to buy the kit and sign up for any supplier website.

- Try one cellular module that comes with an Android BSP, on its evaluation kit.
- Record in `docs/bench/<module>.md`:
  - the Android version and kernel it comes with, and how far behind the current release they are;
  - what setting up secure boot involves;
  - which of the module's certifications would carry over to a finished device.

**Finished when** a written assessment says whether a design around a module can work technically.
**Share** the assessment.

### T4: partner survey

On hold until after the prototype: working with a phone maker is a route to a product, which decision D5 puts after the prototype ([DESIGN.md](DESIGN.md#prototype-or-product)).

### T5: ODM quotes

On hold until after the prototype: having an ODM build a phone is a route to a product, which decision D5 puts after the prototype ([DESIGN.md](DESIGN.md#prototype-or-product)).

### T6: LoRa bench work

Trying the LoRa radio design on the bench.
**Hands-on.** Needs task T1 and check C11, and the maintainers to buy a LoRa development board.
Can run alongside task T2.

- Connect a small board with an SX1262 LoRa chip, such as an nRF52840 or ESP32-S3 board that Meshtastic and MeshCore support, to the task T2 board by UART or USB.
- Set MeshCore's duty-cycle limit to 10% before sending in Europe; it starts at 50% ([LORA.md](LORA.md#boards-that-run-either-network)).
- Install Meshtastic and MeshCore on it in turn, and send messages to another device from the task T2 board, through each network's app, over the cable.
- Measure how much current the LoRa board draws while passing on messages with the main board asleep.
- Record the work in `docs/bench/lora.md`.

**Finished when** messages pass over the cable with both networks' software, or the record says why not.
**Share** the results, the current measured, and anything the apps couldn't do over a cable.

### T7: handheld test build

Building the earlier [handheld](HANDHELD.md) proposal on the bench, to see whether its parts work together before decision D1.
Optional: only if the maintainers want to try that option.
**Hands-on.** Needs task T1 and checks C13 and C14, and the maintainers to buy the parts.
Can run alongside task T2; Linux is enough to test the hardware, whatever decision D6 chooses.

- Connect an SX1262 LoRa board to a Raspberry Pi 5 over SPI, run `meshtasticd`, and send messages to another Meshtastic device on 868 MHz, with the antenna always connected.
- Add a USB Wi-Fi adapter and a GNSS receiver, and share the device's position over the mesh.
- Wire one hardware switch for each part, and check with a meter that a switched-off part draws no current, including through its data lines.
- Run the Pi from an 18650 cell through a converter and an ideal-diode power path with a backup cell, swap the cell while it runs, and measure the current drawn when idle, when sending over LoRa and when using Wi-Fi.
- Record the work in `docs/bench/handheld.md`, with the parts used, a wiring diagram and the measurements.

**Finished when** messages and positions pass over LoRa, every switch cuts its part fully, and a battery swap doesn't restart the device, or the record says why not.
**Share** the measurements, the battery life they imply, and what would change for a case of the project's own.

## Order of the critical work

The longest chains of work, where each step waits for the one before:

- T1 → C9 and C15 → T2;
- at the same time, T1 and C11 → T6;
- if the maintainers want it, T1 → C13 and C14 → T7.

They come together in D1.
Check C12 comes before any prototype leaves the maintainers' hands.
Decisions D2 to D6, which D1 also needed, are taken.

## Not planned

- **A device designed directly with a chip maker** ([FEASIBILITY.md](FEASIBILITY.md#chip-vendor-design)).
- **Work on a particular operating system.**
  Supporting a device is each operating-system project's own work; for FoxieOS, it is decided in its decision D9.
  Decision D6 decides what the cyber-deck runs.

## Checks

Each check is a short task to confirm a fact.
Do it before the task that relies on it (shown by →), then update the docs that carry the ⚠.

1. **C1, GrapheneOS and Motorola** (→ T1).
   Read GrapheneOS's published hardware requirements on grapheneos.org, and confirm there whether the Motorola Signature 27 is supported.
2. **C2, EU ecodesign details** (→ C12).
   Read Regulation (EU) 2023/1670 and its 2025/2006 amendment for the exact duties on updates, spare parts and battery durability.
3. **C3, replaceable batteries** (→ C12).
   Whether smartphones fall under Delegated Regulation (EU) 2026/1770, or under the durability exemption in Article 11 of the Batteries Regulation.
4. **C4, module software** (→ T3).
   The current Android version of the Quectel SG560D and similar modules, and the terms for getting their BSP.
5. **C5, Qualcomm's signing tools and software** (→ T3).
   What a licence for Qualcomm's signing tools (SecTools) involves, and whether a small buyer can get one.
   How Qualcomm and the board makers hand out the Android BSP for QCS6490 boards, and on what terms.
   Whether Thundercomm publishes an Android image for the RUBIK Pi 3, and the board's price.
6. **C6, costs** (→ D1, D2).
   Current prices of the modules, boards and memory a prototype needs.
7. **C7, EU cybersecurity dates** (→ C12).
   Whether the repeal of the radio-equipment cybersecurity rule (RED delegated act 2022/30) was adopted, and whether the Cyber Resilience Act's dates changed.
8. **C8, small makers** (background).
   Whether the Liberux NEXX shipped, and whether Pine64 restarted production.
9. **C9, board details** (→ T2).
   Before buying a board, confirm for the boards proposed in [BOARDS.md](BOARDS.md):
   - their current prices and availability, and whether anyone can buy the Alibaba A210 EVB;
   - whether SpacemiT and Alibaba document secure boot for the K3 and the A210, and whether that documentation is public;
   - what works in RISE's Android 17 release beyond what it states: audio, video, the camera, Android's security rules (SELinux) switched on, and a secure area (TEE);
   - whether Google has a RISC-V GKI version or a newer statement than its 2025 status, and where the SpacemiT K1's Android 16 BSP comes from;
   - whether downloading NXP's code-signing tool (CST) needs an account, and whether the licence of NXP's closed source package lets the project publish what it builds;
   - whether BeaglePlay's AM625 chip is a GP or an HS-FS version, and how TI provides its key-writing tool;
   - which Android version BayLibre's AOSP kit for the MediaTek Genio boards is on.
10. **C10, LoRa hardware and band rules** (→ D4, T6).
    **Done 2026-12-23:** the same boards run either network, one at a time; the band limits and the certified modules are in [LORA.md](LORA.md#boards-that-run-either-network).
    The check was: confirm that Meshtastic and MeshCore both support the same nRF52840 or ESP32-S3 boards with an SX1262, and which certified LoRa modules would fit the device's main board.
    And read the current ETSI EN 300 220 for the 868 MHz sub-band edges, power and duty-cycle limits, and FCC Part 15 for 915 MHz.
11. **C11, mesh apps and licences** (→ T6).
    Whether the Meshtastic and MeshCore Android apps connect over a USB cable as well as Bluetooth, the licences of the MeshCore apps, whether MeshCore has closed parts, and the exact terms of the Reticulum licence.
12. **C12, prototypes and the market rules** (→ any change to D3).
    Whether building prototypes for the maintainers' own use, publishing the design files, or handing devices to other enthusiasts for free or at cost counts as putting them on the EU market under the Radio Equipment Directive, the ecodesign and battery rules and the Cyber Resilience Act.
    Start from the European Commission's Blue Guide on EU product rules, and confirm the result with a lawyer before any device leaves the maintainers' hands.
13. **C13, handheld power** (→ T7).
    Read the power-supply section of Raspberry Pi's hardware documentation for the Pi 5's exact supply needs and USB current limits, and whether it can sleep.
    Then pick a converter from an 18650 cell to 5 V that meets them, and an ideal-diode power-path controller for the backup cell.
14. **C14, handheld switches and position** (→ T7).
    How to cut a part fully, including its data lines, so it isn't powered through them, for the SPI LoRa radio, a USB adapter, a GNSS receiver and a microphone.
    Whether `meshtasticd` on Linux can read a GNSS receiver and share its position.
15. **C15, shortlisted boards** (→ T2).
    Before buying a board, confirm for the boards in [SHORTLIST.md](SHORTLIST.md):
    - their current prices and availability, since memory prices rose sharply in 2026, and the Raspberry Pi Zero 2 W's current price;
    - the Raspberry Pi Zero 2 W's supply needs, and the Orange Pi 5's power input;
    - the sizes of the Orange Pi 5B, 5 Plus, 5 Max and 5 Ultra;
    - the Orange Pi 6 boards' power use from a second source, the details of the 6 Plus's battery connector, and whether their GPU works with an open driver;
    - the LattePanda boards' prices, how their secure boot is set up, and how long they stay on sale.
16. **C16, Compute Module 5 carriers** (→ D1).
    Before relying on [CARRIERS.md](CARRIERS.md), confirm:
    - whether holding the CM5's `WL_nDisable` and `BT_nDisable` pins low is enough for a hardware kill switch, or whether the radio's power has to be cut as well;
    - whether Raspberry Pi's licensing terms cover the CM5 IO board's KiCad files;
    - the Argo's size, price and campaign, and the CM5 MINIMA's size;
    - the piBrick Pocket-CM5's figures and repository, from a second source;
    - the Waveshare CM5 to Pi 5 Adapter's HDMI ports;
    - how the uConsole AIO V2's SX1262 is set up for `meshtasticd` on a CM5;
    - whether the CM5 MINIMA REV1's RAK3172 module can run a mesh network such as Meshtastic or MeshCore.
17. **C17, LattePanda Mu carriers** (→ D1).
    Before relying on [MU-CARRIERS.md](MU-CARRIERS.md), confirm:
    - how a LoRa radio such as an SX1262 would connect to the Mu, which lists no SPI;
    - whether LattePanda's UPS board works with the Mu on the Lite and Mini carriers, and whether Linux can read its battery level by any means;
    - the Lite Carrier's DC input range and the Mini Carrier's HDMI version;
    - the MOKA's size;
    - SmasherGS's licence, files and LoRaWAN radio, and the hackbook motherboard's licence and test results.
