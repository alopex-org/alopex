# LoRa mesh radio

**Status: research.**
A LoRa radio is a core part of the device, decided on 2026-11-21 and kept for the cyber-deck.
Some of this research was done for a phone, and applies to the cyber-deck where the two are alike.
It lets people send short messages with no mobile network or Wi-Fi: each device passes messages on to the next, forming a mesh network such as Meshtastic or MeshCore.
This page covers the mesh networks, how a LoRa radio could be built into the device, and what it adds to certification.
Which network to use is roadmap decision [D4](ROADMAP.md#d4-lora-mesh-network), and the radio is a requirement in task [T1](ROADMAP.md#t1-hardware-requirements).
Technical words are explained in the [glossary](GLOSSARY.md).

**How to read it:**

- Sources were checked on 2026-11-21, and those for [boards that run either network](#boards-that-run-either-network) and the [band rules](#certification-and-band-rules) on 2026-12-23.
- Each section ends with the sources behind it, and the [Sources](#sources) section lists them all.
- ⚠ marks a claim that isn't confirmed, or that sources disagree on; check it before relying on it.
- "(unsourced)" marks a statement from general knowledge that wasn't checked against a source.

## Summary

- **LoRa is a long-range, low-power radio in bands that need no licence,** 868 MHz in Europe and 915 MHz in North America.
  It carries short messages over kilometres, slowly: a few hundred bits to a few kilobits per second (unsourced).
- **Three mesh networks run on the same LoRa chips:** Meshtastic, MeshCore and Reticulum.
  They can't talk to each other, so the device either picks one or lets the user switch.
- **No phone was found with a LoRa radio built into its own circuit board.**
  The phones and handhelds sold with LoRa so far attach a separate radio that talks to the phone over Bluetooth.
  A device with the radio built in would be new, and a reason to choose it.
- **The proposed design is a small separate processor (a microcontroller) with its own LoRa chip,** connected to the device's main processor by UART or USB.
  It runs the mesh network's software itself, keeps the mesh working while the main processor sleeps, and can run Meshtastic's or MeshCore's software ([Integrating the radio](#integrating-the-radio)).
- **The LoRa radio needs its own certification for short-range devices:** ETSI EN 300 220 under the Radio Equipment Directive in Europe, and FCC Part 15 in the United States.
  In Europe it may also transmit only for a limited share of the time, the duty cycle ([Certification](#certification-and-band-rules)).
- **It costs little on its own,** and doesn't depend on decision D2 (mobile phone or Wi-Fi only): a Wi-Fi-only device with LoRa can still send messages without a network.

## Terms

The technical terms used here (LoRa, LoRaWAN, mesh network, companion device, SX1262, duty cycle, SRD and more) are explained in the [glossary](GLOSSARY.md).

## The mesh networks

How the three networks compare.
"Routing" is how a message finds its way; a "hop" is one step from one device to the next.

| | Meshtastic | MeshCore | Reticulum |
|---|---|---|---|
| Routing | Managed flooding; route-aware direct messages being added | Source routing through repeaters | Its own transport-agnostic routing (unsourced) |
| Hop limit | 3 by default, at most 7 | ⚠ up to 64 | — |
| Firmware licence | GPL-3.0 | MIT, with ⚠ closed binaries for paid features | Custom "Reticulum License", ⚠ not open source by the OSI definition |
| Android app | Open source; version 2.8.0 (July 2026) removed the AIDL service that let other apps connect to it | Companion apps (⚠ check their licences, C11) | Sideband and others (unsourced) |
| Runs on a Linux host | Yes: `meshtasticd` drives a radio over SPI or a USB adapter | ⚠ not found | Yes, it is a Python program (unsourced) |

- **Meshtastic** is the largest and best known.
  Each message is passed to every neighbour ("flooding"), which needs no planning and suits groups that form on the spot.
  But flooding uses more airtime as the network grows, which matters under Europe's limits on how long a device may transmit.
- **MeshCore** sends messages along routes through fixed repeaters.
  That works better in a city with repeaters set up in advance, but needs those repeaters to be there.
- **Reticulum** is the most general, carrying any kind of traffic over any kind of link.
  But according to a FOSDEM 2026 talk, its change of licence keeps it out of Debian and F-Droid, and it would need a legal check before the device could include it.

Sources: [Seeed Studio][seeed-compare], [Xebia][xebia-mc], [simeononsecurity][sos-compare], [CNX Software on MeshCore][cnx-meshcore], [MeshCore site][meshcore-site], [Meshtastic firmware][mt-firmware], [Meshtastic Android: AIDL removed][mt-android-api], [Meshtastic Linux hardware][mt-linux], [FOSDEM 2026 Reticulum talk][fosdem-rns], [Reticulum licence][rns-license].

### Boards that run either network

One LoRa design can run Meshtastic or MeshCore, whichever its user installs, but one at a time (check C10).

- **The same boards are in both projects.**
  Both build their firmware for boards with an SX1262 LoRa chip on an ESP32-S3, such as the Heltec V3, and on an nRF52840, such as the RAK4631 and the LilyGO T-Echo.
- **One radio runs one network at a time.**
  Each network is a separate firmware, and they use different radio settings, so changing network means installing the other firmware; running both at once would take two radios (unsourced).
- **Meshtastic keeps to Europe's transmitting limit by itself.**
  Its EU868 setting, the one it lists for Greece, uses 869.4–869.65 MHz with a 10% limit.
- **MeshCore has to be set up for it.**
  Its default frequency, 869.618 MHz, is in the same band, but its limit starts at 50%, so a device for Europe has to come with it set to 10%.
- **MeshCore is used in Greece, thinly.**
  On 2026-12-23 its public map showed about 57 devices there, about 39 of them repeaters, mostly around Thessaloniki and in Attica; 7 had been heard in the 30 days before.
  People add devices to that map themselves, so it may miss some.

Sources: [MeshCore boards][mc-boards], [Meshtastic boards][mt-boards], [Meshtastic region settings][mt-regions], [Meshtastic regions by country][mt-countries], [MeshCore default radio settings][mc-defaults], [MeshCore duty-cycle setting][mc-duty], [MeshCore map][mc-map].

## Devices that already combine a phone and LoRa

What already exists, and why a built-in radio would still be new.

- **SpecFive Spectre Pro** (late 2025): an Android 12 phone with a LoRa mesh node attached to its back, talking to the phone over Bluetooth, for about $200–$270.
- **Magtastic** and similar projects: a Meshtastic node clipped to a phone's back.
- **Standalone handhelds,** such as a MeshCore device on a LILYGO board and the Tanmatsu's LoRa add-on, are separate devices, not phones.
- **Fairphone** users have asked for LoRa in the Fairphone forum; ⚠ no plan was found.

None has the radio on the phone's own board, sharing its battery, antenna design and operating system.

Sources: [Hackster on the Spectre Pro][hackster-spectre], [CNX Software on the Spectre Pro][cnx-spectre], [Hackster on Magtastic][hackster-magtastic], [Hackster on a MeshCore handheld][hackster-mc-phone], [Fairphone forum][fp-forum].

## Integrating the radio

How the LoRa radio could be connected inside the device.
Two designs were considered.

### A microcontroller with its own LoRa chip (proposed)

A small, low-power processor (a microcontroller such as an nRF52840 or ESP32-S3) with an SX1262 LoRa chip, on the device's board and connected to the main processor by UART or USB (unsourced).

- **The mesh keeps working while the main processor sleeps.**
  The small processor passes messages on and receives them using a few milliamps, and wakes the main processor only for messages meant for its user (unsourced).
- **It runs the networks' own software unchanged.**
  Both Meshtastic and MeshCore support nRF52840 and ESP32 boards with an SX1262, so the device could come with one and let users install the other ([Boards that run either network](#boards-that-run-either-network)).
- **On Android, it shows up as a companion device** on a serial port, which the existing Meshtastic and MeshCore apps already talk to over a USB cable ⚠ (check C11).
- **It keeps the radio's software apart** from the main processor: a fault in the mesh software can't reach the main operating system, and the small processor can be updated on its own.
- **Cost:** a second processor and its software, which the project would also have to keep updated.

### The LoRa chip on the main processor's SPI bus

The SX1262 connects straight to the main processor, and a background program such as `meshtasticd` runs it.

- Simpler hardware, with one processor fewer.
- The mesh stops whenever the operating system puts the main processor to sleep, unless it is kept awake, which costs battery (unsourced).
- `meshtasticd` is made for Linux, so it suits a Linux main board; on Android it would need adapting, and nothing similar was found for MeshCore.

### What both need

- Its own antenna for the LoRa band, separate from the mobile-network antennas, tuned for each band the device is used in: 868 MHz and 915 MHz need different tuning (unsourced).
- A hardware switch or a software setting that turns the LoRa transmitter off, like the privacy switches in task T1.
- Software and permissions for the radio on the main operating system; for FoxieOS this would fall under its decision D9.

Sources: [Meshtastic Linux hardware][mt-linux], [lupyuen's Linux SX1262 driver][lupyuen-sx1262].

## Certification and band rules

The rules a LoRa radio has to follow before a device with it can be sold, and while it is in use.

- **Europe:** LoRa at 868 MHz falls under the rules for short-range devices (SRD): ETSI EN 300 220, a standard under the Radio Equipment Directive.
  Each slice of the band (sub-band) limits the power and the share of time a device may transmit, its duty cycle.
  The newest version of the standard, EN 300 220-2 V3.3.1 of March 2025, gives:

  | Sub-band | Highest power (e.r.p.) | Duty cycle |
  |---|---|---|
  | 863–865 MHz | 25 mW | 0.1% |
  | 865–868 MHz | 25 mW | 1% |
  | 868.0–868.6 MHz | 25 mW | 1% |
  | 868.7–869.2 MHz | 25 mW | 0.1% |
  | 869.4–869.65 MHz | 500 mW | 10% |
  | 869.7–870.0 MHz | 5 mW, or 25 mW | No limit at 5 mW, 1% at 25 mW |

  "E.r.p." (effective radiated power) counts the antenna as well as the radio.
  Instead of a duty cycle, a device may listen before it sends and move to a free channel ("polite spectrum access"), where the table gives a limit.
  ⚠ Until when the EU still accepts the standard's earlier version wasn't confirmed; check it before any certification.
- **United States:** 902–928 MHz under FCC Part 15, section 15.247, which allows two ways of sending:
  - **digital modulation:** a signal at least 500 kHz wide, up to 1 W, and at most 8 dBm in any 3 kHz;
  - **frequency hopping:** at least 50 channels for up to 1 W, or 25 to 49 channels, each 250 kHz or wider, for up to 0.25 W, staying at most 0.4 seconds on a channel in every 20 seconds (10 seconds for the wider channels).

  Both assume an antenna gain of up to 6 dBi.
  ⚠ The mesh networks' usual signals are narrower than 500 kHz (unsourced); how they meet this rule wasn't checked, and matters before a device is sold there.
- **A certified LoRa module** can reduce the testing, as for cellular modules ([FEASIBILITY.md](FEASIBILITY.md#radio-and-network-certification)), but the finished device is still tested with all its radios together (unsourced).
- **Certified modules with an SX1262,** as their makers describe them; ⚠ the certificates themselves weren't read:

  | Module | Contains | Connects by | Size (mm) | Certified, says its maker |
  |---|---|---|---|---|
  | RAK4630 | nRF52840 and SX1262 | USB or UART | 15 × 23 × 3 | CE, FCC, ISED |
  | RAK3112 | ESP32-S3 and SX1262 | USB, UART or SPI | Not stated | CE, FCC, ISED |
  | Seeed Wio-SX1262 | SX1262 only | SPI | 11.6 × 11 × 2.95 | CE, FCC |
  | Ebyte E22-900M22S | SX1262 only | Not stated | 14 × 20 | CE, FCC |

  The first two suit the proposed design, a separate small processor; the last two suit a LoRa chip on the main processor.
  Which one fits depends on the main board (decision D1).
- **Time limits and the mesh:** passing on other people's messages uses the device's own transmitting time, so the software must stay within the limits for the region the user picks.
  Whoever uses the transmitter answers for this, so the prototype's software must enforce the region's limits (unsourced).

Sources: [ETSI EN 300 220-2 V3.3.1][etsi-300220], [FCC section 15.247][fcc-15247], [CEPT ERC/REC 70-03 annex 1][cept-srd], [TTN duty cycle][ttn-duty], [RAK4630][rak4630], [RAK3112][rak3112], [Seeed Wio-SX1262][wio-sx1262], [Ebyte E22-900M22S][e22-m22s].

## Open questions

- Which network to ship by default, or whether to ship both (decision D4).
- Whether the companion apps work over a cable as well as Bluetooth (check C11).
- Which of the certified LoRa modules fits the device, once its main board is chosen (decision D1).
- How the mesh networks' signals meet the United States' rules ([Certification and band rules](#certification-and-band-rules)).

## Sources

Checked on 2026-11-21, except where a line gives a later date.

### Mesh networks

- [Seeed Studio, March 2026][seeed-compare]: routing of Meshtastic and MeshCore.
- [Xebia][xebia-mc]: hop limits, from a team that switched in January 2026.
- [simeononsecurity][sos-compare]: comparison of the three networks.
- [CNX Software on MeshCore][cnx-meshcore]: MeshCore's design, and ⚠ a reader's claim of closed parts.
- [MeshCore site][meshcore-site]: MIT licence.
- [Meshtastic firmware][mt-firmware]: GPL-3.0 licence.
- [Meshtastic Android: AIDL removed][mt-android-api]: the change that took out the app's service for other apps; the source of versions 2.7.14 and 2.8.0 confirms it (checked on 2026-12-23).
- [Meshtastic Linux hardware][mt-linux]: `meshtasticd`, SPI and USB radios.
- [FOSDEM 2026 Reticulum talk][fosdem-rns] and [Reticulum licence][rns-license]: the licence change (links updated on 2026-12-23).

- [MeshCore boards][mc-boards] and [Meshtastic boards][mt-boards], [MeshCore default radio settings][mc-defaults] and [duty-cycle setting][mc-duty], [Meshtastic region settings][mt-regions] and [regions by country][mt-countries] (2026-12-23): MeshCore 1.19.0 and Meshtastic 2.8.3.
- [MeshCore map][mc-map] (2026-12-23): devices placed in Greece, counted from the map's own data.

### Devices

- [Hackster on the Spectre Pro][hackster-spectre] and [CNX Software on the Spectre Pro][cnx-spectre]: design and price.
- [Hackster on Magtastic][hackster-magtastic], [Hackster on a MeshCore handheld][hackster-mc-phone], [Fairphone forum][fp-forum].
- [lupyuen's Linux SX1262 driver][lupyuen-sx1262]: an SX1262 driven from Linux, and its limits.

### Band rules

- [TTN EU868 parameters][ttn-eu868] and [TTN duty cycle][ttn-duty]: EU sub-bands and limits.
- [CEPT ERC/REC 70-03 annex 1][cept-srd]: the SRD band table.
- [ETSI EN 300 220-2 V3.3.1][etsi-300220] (2026-12-23): Table 4 and Annex B, the newest version on ETSI's site.
- [FCC section 15.247][fcc-15247] (2026-12-23): the text in force on 2026-12-18.

### Modules

- [RAK4630][rak4630], [RAK3112][rak3112], [Seeed Wio-SX1262][wio-sx1262] and [Ebyte E22-900M22S][e22-m22s] (2026-12-23): contents, connection, size and the certifications their makers name.

[seeed-compare]: https://www.seeedstudio.com/blog/2026/03/23/meshcore-vs-meshtastic/
[xebia-mc]: https://xebia.com/blog/meshtastic-to-meshcore/
[sos-compare]: https://simeononsecurity.com/articles/meshtastic-vs-meshcore-vs-reticulum-comparison-guide/
[cnx-meshcore]: https://www.cnx-software.com/2025/07/19/meshcore-lightweight-alternative-to-meshtastic-for-lora-based-off-grid-messaging/
[meshcore-site]: https://meshcore.io
[mt-firmware]: https://github.com/meshtastic/firmware
[mt-android-api]: https://github.com/meshtastic/Meshtastic-Android/pull/5586
[mt-linux]: https://meshtastic.org/docs/software/linux/hardware/
[mt-boards]: https://github.com/meshtastic/firmware/tree/v2.8.3.65961e2/variants
[mt-regions]: https://github.com/meshtastic/firmware/blob/v2.8.3.65961e2/src/mesh/RadioInterface.cpp
[mt-countries]: https://meshtastic.org/docs/configuration/region-by-country/
[mc-boards]: https://github.com/meshcore-dev/MeshCore/tree/companion-v1.19.0/variants
[mc-defaults]: https://github.com/meshcore-dev/MeshCore/blob/companion-v1.19.0/platformio.ini
[mc-duty]: https://github.com/meshcore-dev/MeshCore/blob/companion-v1.19.0/docs/cli_commands.md
[mc-map]: https://map.meshcore.io/
[etsi-300220]: https://www.etsi.org/deliver/etsi_en/300200_300299/30022002/03.03.01_60/en_30022002v030301p.pdf
[fcc-15247]: https://www.ecfr.gov/current/title-47/section-15.247
[rak4630]: https://docs.rakwireless.com/product-categories/wisduo/rak4630-module/datasheet/
[rak3112]: https://docs.rakwireless.com/product-categories/wisduo/rak3112-module/datasheet/
[wio-sx1262]: https://www.seeedstudio.com/Wio-SX1262-Wireless-Module-p-5981.html
[e22-m22s]: https://www.cdebyte.com/products/E22-900M22S
[fosdem-rns]: https://archive.fosdem.org/2026/events/attachments/9NCWUR-reticulum_community_meetup_implementations_migration_and_future/slides/267005/reticulum_dimz1j8.pdf
[rns-license]: https://github.com/markqvist/Reticulum/blob/master/LICENSE
[hackster-spectre]: https://www.hackster.io/news/spec5-s-spectre-pro-is-an-android-smartphone-with-off-grid-lora-mesh-connectivity-baf7d9a3bb23
[cnx-spectre]: https://www.cnx-software.com/2025/11/04/200-specfive-spectre-pro-android-12-smartphone-integrates-lora-mesh-connectivity/
[hackster-magtastic]: https://www.hackster.io/news/joseph-digiovanni-s-magtastic-literally-sticks-a-meshtastic-node-on-the-back-of-your-phone-c8a2e6b34ead
[hackster-mc-phone]: https://www.hackster.io/news/you-can-now-buy-a-meshcore-smartphone-d50105def46b
[fp-forum]: https://forum.fairphone.com/t/lora-and-meshtastic/132463
[lupyuen-sx1262]: https://www.github.com/lupyuen/lora-sx1262
[ttn-eu868]: https://thethingsnetwork.org/docs/lorawan/regional-parameters/eu868
[ttn-duty]: https://www.thethingsnetwork.org/docs/lorawan/duty-cycle/index.html
[cept-srd]: https://efis.cept.org/adhoc_grabber.jsp?annex=10
