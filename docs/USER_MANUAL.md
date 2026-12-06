# OpenTYT user manual

How to use OpenTYT on a **TYT MD-UV390 Plus (10 W)**: what each screen shows, where each setting lives, and how to
load and use encryption keys on the radio itself.

> **Draft.** The screen pictures come from the repository's display emulator ([`MDUV380_firmware/tools/emu`](../MDUV380_firmware/tools/emu/README.md)),
> not from a radio, so they are exact for the layout and wording but show idle values (no signal, 8.0 V, 25 °C,
> 5 Dec 2026 12:00, a demo codeplug with the callsign N0CALL). Places where a photograph of the real radio or of the
> build environment belongs are marked **📷 Photo needed**; the full list is in [`photos/README.md`](photos/README.md).
> Everything here that was not seen in the emulator or read in the source is said to be so.

> **Legal.** Do not transmit encrypted or scrambled voice on amateur radio, FRS, GMRS, CB, MURS or any other
> service that does not authorize it. In the US that is prohibited, and other countries are typically stricter.
> Use encryption only where your licence and the service rules allow it. The author is not a lawyer and this is
> not legal advice: read [LEGAL.md](LEGAL.md). See [`license.txt`](../license.txt) for the non-commercial licence.

## Contents

1. [Which guide do I need?](#1-which-guide-do-i-need)
2. [The radio and its keys](#2-the-radio-and-its-keys)
3. [Installing OpenTYT](#3-installing-opentyt)
4. [First start](#4-first-start)
5. [The home screen](#5-the-home-screen)
6. [The main menu](#6-the-main-menu)
7. [Options](#7-options)
8. [Encryption keys on the radio](#8-encryption-keys-on-the-radio)
9. [Choosing a key for a channel](#9-choosing-a-key-for-a-channel)
10. [Messages](#10-messages)
11. [The OpenTYT CPS (desktop app)](#11-the-opentyt-cps-desktop-app)
12. [Quick reference](#12-quick-reference)
13. [Glossary](#13-glossary)
14. [Index of screenshots](#14-index-of-screenshots)
15. [Appendix: remaking the screenshots](#15-appendix-remaking-the-screenshots)

---

## 1. Which guide do I need?

| You want to | Go to |
| --- | --- |
| Put OpenTYT on a radio for the first time | [GETTING_STARTED.md](GETTING_STARTED.md) (summary in [section 3](#3-installing-opentyt)) |
| Find out what a menu or setting on the radio does | [Sections 5 to 7](#5-the-home-screen) of this manual |
| Load or change an encryption key **on the radio** | [Section 8](#8-encryption-keys-on-the-radio) |
| Load keys and edit the codeplug **from a computer** | [Section 11](#11-the-opentyt-cps-desktop-app) and [the app's README](../MDUV380_firmware/tools/gui/README.md) |
| Build with other options, run the tests, understand the internals | [BUILD.md](../BUILD.md) |
| Learn general OpenGD77 operation (DMR basics, hotspot, codeplug files) | The [OpenGD77 user guide](https://github.com/LibreDMR/OpenGD77_UserGuide) |

OpenTYT is OpenGD77 with encryption added, so most menus behave as in OpenGD77. This manual covers what the screens
look like in OpenTYT and everything that is new; for the upstream details of an individual OpenGD77 setting, use the
OpenGD77 guide.

## 2. The radio and its keys

> **📷 Photo needed: `photos/radio-front.jpg`.** The front of the MD-UV390 Plus with the keys labelled: keypad,
> Green and Red keys, the four-way arrow keys, the channel knob, and the screen. Also `photos/radio-side.jpg`: the
> side buttons (PTT, SK1, SK2), the orange top button, and the accessory jack for the programming cable.

The keys this manual uses, as the firmware calls them:

| Key | What it does |
| --- | --- |
| **Green** (the emulator calls it `MENU`) | On the home screen, opens the main menu. In menus, opens the highlighted item or **saves** (on the key screens, "GRN"). |
| **Red** (`BACK`) | Goes back one screen, or **cancels** (on the key screens, "RED"). On the home screen in channel mode it switches to VFO mode (seen in the emulator). |
| **Up / Down** | Move through a list. On entry screens they step a character through 0 to F. |
| **Left / Right** | Change the value of the highlighted setting. On entry screens they move the cursor. |
| **0 to 9** | Type digits on entry screens (key IDs, key bytes). |
| **Channel knob** | Next or previous channel in the current zone. |
| **SK2 + Green** | On the home screen in channel mode, opens **Channel details** for the current channel (seen in the emulator and in the source). |
| **PTT, SK1, orange top button, \*, #** | Used as in OpenGD77 (transmit, side-button functions, quick menus, and so on). Not covered by the emulator, so not pictured here: see the OpenGD77 guide. |

On the settings screens each row shows its value in orange and **Left/Right** changes the highlighted row's value. Lists wrap
around: pressing Up on the first item goes to the last.

## 3. Installing OpenTYT

The full procedure, with every command, is in [GETTING_STARTED.md](GETTING_STARTED.md). In outline:

| Step | What happens | Guide section |
| --- | --- | --- |
| 1. Check the radio | It must be a **10 W MD-UV390 Plus**. Check the model label for "10W"; the red "Plus" sticker can fall off. The firmware cannot detect the model. | [1](GETTING_STARTED.md#1-what-you-need) |
| 2. Install the tools | Arm toolchain 14.2.Rel1, Python packages, USB permissions (Linux) or WinUSB driver (Windows). | [2](GETTING_STARTED.md#2-install-the-software) |
| 3. Get the codec donor | TYT's MD-9600 V5 firmware file, which you must supply; it is checked by SHA-256. | [3](GETTING_STARTED.md#3-get-and-check-the-codec-donor) |
| 4. Build | `release`, `full` or a `dev-*` profile. This manual's screenshots are from `full`. | [4](GETTING_STARTED.md#4-build-the-firmware) |
| 5. DFU mode | Radio off; hold **PTT** and the **top side button** while switching it on. | [5](GETTING_STARTED.md#5-put-the-radio-in-dfu-mode) |
| 6. Flash | Success ends with `*** 100% complete` and `*** Finished`. `Flashing FM Only firmware` means the donor was rejected. | [6](GETTING_STARTED.md#6-flash) |

> **📷 Photos needed** for this part: `photos/cable-connected.jpg` (the programming cable in the accessory jack, USB
> end in the computer), `photos/dfu-mode.jpg` (the radio's screen in DFU mode, and the finger position for PTT and
> the top side button), `photos/plus-sticker.jpg` (the red "Plus" sticker), and screenshots of the build environment
> (`photos/build-terminal.png`, `photos/flash-success.png`). The app's flash screen is already pictured:
> [section 11](#11-the-opentyt-cps-desktop-app).

### Which profile are the screenshots from?

All screenshots here are from the **`full`** profile, which has every menu. The `release` profile has the same menus
except those that depend on the extras: **Messages** (encrypted SMS), **DW Options** (the dual screen) and the
TA2TWC screens. If a menu named in this manual is missing on your radio, check which profile you flashed. (This
follows from the profile table in GETTING_STARTED.md; the emulator was run with `full` only.)

## 4. First start

After a flash the radio restarts into OpenTYT. The screens below are what a radio with an **empty codeplug**
shows (the emulator's `--codeplug none` boot). A radio that already has a codeplug skips to the home screen.

<table>
<tr>
<td align="center"><img src="screens/01-splash.png" width="240" alt="Splash screen"><br>The splash screen, with the boot bar</td>
<td align="center"><img src="screens/02-settings-updated.png" width="240" alt="Settings Updated"><br><b>Settings Updated</b>: Green to continue</td>
</tr>
<tr>
<td align="center"><img src="screens/03-language-choice.png" width="240" alt="Language choice"><br>Language: Green keeps English</td>
<td align="center"><img src="screens/04-first-vfo.png" width="240" alt="VFO screen"><br>The VFO screen of a blank radio</td>
</tr>
</table>

"Settings Updated" appears when OpenTYT sets up its settings for the first time. The radio then asks for a language
(English is the only choice in this build) and ends on the VFO screen with no channels loaded. Load a codeplug from
the [OpenTYT CPS](#11-the-opentyt-cps-desktop-app) or the OpenGD77 CPS to get channels.

> **Back up first.** Before changing anything on a radio that already has a codeplug, open the CPS's **Codeplug** tab,
> press **Read from Radio** and **Save Backup** (GETTING_STARTED.md section 7).

## 5. The home screen

### Channel mode

The home screen shows the current channel. An **FM** channel and a **DMR** channel look different:

<table>
<tr>
<td align="center"><img src="screens/10-home-fm.png" width="320" alt="Analog FM channel"><br><b>FM channel</b>, "Simplex 446"</td>
<td align="center"><img src="screens/13-home-dmr.png" width="320" alt="DMR channel"><br><b>DMR channel</b>, "DMR Local"</td>
</tr>
</table>

- **Top row:** the mode (**FM** with its bandwidth, or **DMR** with the timeslot and colour code, such as TS2 CC1),
  the power (1 W here), and the battery.
- **Channel name** and **frequency** in large type. When the transmit frequency differs from the receive frequency
  (a repeater or a DMR channel with an offset), the **TX** frequency is shown on the right of the zone line.
- **Zone line:** the zone name and the position in it, for example `Analog 1/4` or `DMR 1/5`.
- **FM only:** the squelch setting (`SQL 45%`). **DMR only:** the talk group or contact (here `Local 9`).
- **Signal row:** the signal strength reading and the signal bar. In the emulator no signal is ever received, so this
  stays idle.
- **Bottom row:** battery voltage and temperature, shown in the emulator as 8.0 V and 25 °C.

**Changing channel.** Turn the channel knob: the next channel in the zone appears.

<table>
<tr>
<td align="center"><img src="screens/10-home-fm.png" width="240" alt="Channel 1"><br>Channel 1 of 4</td>
<td align="center"><img src="screens/11-home-fm-next.png" width="240" alt="Channel 2"><br>One click on the knob: channel 2 of 4, a repeater with an offset</td>
</tr>
</table>

**Changing zone.** Press **Green**, then **Green** again (the menu opens on **Zone**). Pick a zone with Up/Down and press
Green. **All Channels** is a built-in zone with every channel in the codeplug.

<table>
<tr>
<td align="center"><img src="screens/12-zone-list.png" width="240" alt="Zones list"><br>The zone list, with Analog highlighted</td>
<td align="center"><img src="screens/14-home-dmr-next.png" width="240" alt="Next DMR channel"><br>In the DMR zone, one click on the knob: channel 2 of 5</td>
</tr>
</table>

### VFO mode

Press **Red** on the home screen to switch to VFO mode: a free-tuned frequency that is not tied to a channel. VFO A and
its receive and transmit frequencies are shown. Press **Red** again to return to channel mode. (Shown in the emulator;
the VFO's own keys, such as frequency entry, scanning and the repeater shift, work as in OpenGD77.)

<p><img src="screens/15-vfo.png" width="320" alt="VFO screen"></p>

## 6. The main menu

From the home screen press **Green**. The list is circular and opens on **Zone**. The entries, in order:

| # | Entry | What it is |
| --- | --- | --- |
| 1 | **Zone** | Pick a zone ([section 5](#channel-mode)). |
| 2 | **Contacts** | DMR contacts, FM DTMF contacts, and new contacts. |
| 3 | **Channel details** | The settings of the current channel, including its encryption key ([section 9](#9-choosing-a-key-for-a-channel)). |
| 4 | **RSSI** | A signal meter. |
| 5 | **Firmware info** | Version, build time and CPU details. |
| 6 | **Options** | The settings menus ([section 7](#7-options)). |
| 7 | **Last heard** | Stations heard recently. |
| 8 | **Radio info** | Battery, time, date, location and temperature pages, a battery graph and a diagnostics page. |
| 9 | **Satellite** | Satellite pass predictions (needs a location and the date set). |
| 10 | **GPS** | GPS status. |

<p><img src="screens/20-main-menu.png" width="320" alt="Main menu"><br>The main menu on opening. The list wraps, so the end of the list shows above Zone.</p>

### Contacts

<table>
<tr>
<td align="center"><img src="screens/21-contacts-menu.png" width="240" alt="Contacts menu"><br>Contacts: New contact, DMR contacts, FM DTMF contacts</td>
<td align="center"><img src="screens/22-dmr-contacts.png" width="240" alt="DMR contacts"><br>DMR contacts (group calls in the demo codeplug)</td>
<td align="center"><img src="screens/23-contact-actions.png" width="240" alt="Contact actions"><br>Green on a contact: Delete Contact, Select TX, Edit Contact</td>
</tr>
</table>

**Select TX** chooses the contact as the transmit target, as in OpenGD77 (not exercised here). An empty DTMF list shows "List empty":

<p><img src="screens/24-dtmf-contacts.png" width="240" alt="DTMF contacts, empty"></p>

### RSSI and Firmware info

<table>
<tr>
<td align="center"><img src="screens/25-rssi.png" width="320" alt="RSSI meter"><br>RSSI: the S-meter and the level in dBm</td>
<td align="center"><img src="screens/26-firmware-info.png" width="320" alt="Firmware info"><br>Firmware info</td>
</tr>
</table>

The Firmware info screen says **OpenGD77**, a build time, the build, the radio variant (**Plus 10W**) and CPU details. The
variant is fixed when the firmware is built, not detected, so it says "Plus 10W" on any radio that has this firmware
(see GETTING_STARTED.md, section 1). **The build time and build name in this picture are placeholders:** the emulator
reads them from git, and the copy used for these screenshots had no git history. On a real radio, and when you remake
the picture from a checkout, they show the real values.

### Last heard and Radio info

<table>
<tr>
<td align="center"><img src="screens/27-last-heard.png" width="240" alt="Last heard, empty"><br>Last heard (empty: no calls received in the emulator)</td>
<td align="center"><img src="screens/28-radio-battery.png" width="240" alt="Battery page"><br>Radio info, page 1: Battery</td>
</tr>
</table>

**Radio info** is a set of pages. Press **Down** to move through them, in this order: **Battery**, **Time UTC**, **Date UTC**,
**Location**, **Temperature**, a **Battery** history graph, and **DCDM Diagnostics**.

<table>
<tr>
<td align="center"><img src="screens/29-radio-time.png" width="200" alt="Time"><br>Time UTC</td>
<td align="center"><img src="screens/30-radio-date.png" width="200" alt="Date"><br>Date UTC</td>
<td align="center"><img src="screens/31-radio-location.png" width="200" alt="Location"><br>Location</td>
<td align="center"><img src="screens/32-radio-temperature.png" width="200" alt="Temperature"><br>Temperature</td>
</tr>
<tr>
<td align="center"><img src="screens/33-radio-battery-graph.png" width="200" alt="Battery graph"><br>Battery history graph (empty at start)</td>
<td align="center"><img src="screens/34-radio-dcdm.png" width="200" alt="DCDM Diagnostics"><br>DCDM Diagnostics, page 1 of 2</td>
<td></td>
<td></td>
</tr>
</table>

**DCDM Diagnostics** is a developer page of this fork (it lists a role, CSBK counters and slot-interrupt counts). Ordinary use
does not need it, and this manual does not explain its counters. The degree sign in the temperature reading displays as a
different character on this page in the emulator; it is shown correctly on the home screen (`25°C`). Whether the real radio
does the same has not been checked.

### Satellite and GPS

**Satellite** needs a valid location and a date later than the firmware's build date. Without them it does not show a satellite
screen at all: it jumps to the Radio info **Location** page ("NOT SET", the same picture as above) or the **Date** page so you can fix
it first (read from the source, `menuSatelliteScreen.c`). Once both are set, Satellite shows pass predictions from the satellite
data loaded into the radio; that part was not captured, since the emulator has none.

<p><img src="screens/35-gps.png" width="240" alt="GPS screen"><br>GPS: "No GPS" when no GPS is detected. The 1/3 counts the GPS pages.</p>

## 7. Options

**Menu > Options** holds every setting menu. Items in the order the radio lists them (the list opens on General options):

| Entry | Contents |
| --- | --- |
| **General options** | Keypad timing and lock, hotspot, calibration offsets, power saving, auto power-off, satellite, GPS, locked channels |
| **Radio options** | Band limits, TX inhibit, scanning, squelch defaults, PTT latch, private calls, user power, DMR CRC |
| **Display options** | Text size, brightness, backlight, header items, time zone, contact display, main screen style |
| **Sound options** | Beeps, microphone gain, VOX, voice prompts, DMR receive AGC |
| **Language** | Language list (English only in this build) |
| **Calibration** | Radio calibration (not pictured: do not change calibration data without a reason) |
| **Theme** | Night theme or Day theme |
| **APRS options** | APRS beacon settings |
| **DW Options** | Dual screen and dual watch (profiles with the dual screen) |
| **Crypto** | **The encryption key store** ([section 8](#8-encryption-keys-on-the-radio)) |
| **Messages** | Encrypted SMS (profiles with encrypted SMS) |

(Calibration and the options list's own opening screen are not pictured; Calibration is left alone in the emulator on
purpose.)

Each settings menu is a list of `name:value` rows. Highlight a row with **Up/Down** and change its value with
**Left/Right**. The tables below list every row, top to bottom, with the value shown in the screenshots. Where a
setting is a standard OpenGD77 one, the explanation is brief; the OpenGD77 guide has the details. Items marked
"(source)" were read from the firmware source and not seen to change in the emulator.

### General options

<table>
<tr>
<td align="center"><img src="screens/40-general-1.png" width="320" alt="General options, first half"><br>General options, top of the list</td>
<td align="center"><img src="screens/40-general-2.png" width="320" alt="General options, second half"><br>Lower half (the list wraps to the top)</td>
</tr>
</table>

| Row | Shown | What it does |
| --- | --- | --- |
| **Key long** | 0.5 s | How long you hold a key for a long press. |
| **Key rpt** | 0.3 s | How fast a held key repeats. |
| **Auto lock** | Off | Locks the keypad after this time without a key press. |
| **Hotspot** | Off | The hotspot mode type (Off, or the hotspot software the radio will talk to). |
| **Temp Cal** | 0.0 | An offset added to the temperature reading. |
| **Batt. Cal** | 0.0 V | An offset added to the battery voltage reading. |
| **Eco Level** | 1 | The power-saving level. |
| **Safe Pwr-On** | Off | A power-on safety option (see the OpenGD77 guide). |
| **APO** | No | Auto power-off: **No**, or a time in hours (source). |
| **APO with RF** | N/A | Yes or No; **N/A** while APO is No (source). |
| **Sat** | Manual | Satellite mode: **Manual** or **Auto** (source). |
| **GPS** | None | **None** (no GPS detected), **Off**, **On**, **NMEA**, or **Log** (source). |
| **Locked** | Off | Makes the channels read-only from the radio's menus (source). |

### Radio options

<table>
<tr>
<td align="center"><img src="screens/41-radio-1.png" width="320" alt="Radio options, first half"><br>Radio options, top of the list</td>
<td align="center"><img src="screens/41-radio-2.png" width="320" alt="Radio options, second half"><br>Lower half</td>
</tr>
</table>

| Row | Shown | What it does |
| --- | --- | --- |
| **Band Limits** | On | Keeps transmit frequencies within the radio's bands. |
| **TX Inhibit** | Off | Blocks transmitting. |
| **Filter time** | 10 s | The DMR monitor capture timeout. |
| **Scan delay** | 5 s | How long a scan pauses after it stops on a signal. |
| **Scan dwell** | 30 ms | How long a scan listens on each channel. |
| **Scan mode** | Hold | What the scan does when it finds a signal (Hold is shown). |
| **Scan On Boot** | Off | Starts scanning at power-on. |
| **VHF Squelch**, **220 Squelch**, **UHF Squelch** | 45 % each | The default squelch for each band. |
| **PTT latch** | Off | Press PTT once to start transmitting and again to stop. |
| **Allow PC** | On | Allows private calls. |
| **User Power** | 4100 | The radio's user power setting (see the OpenGD77 guide for what the number means). |
| **DMR crc** | On | DMR CRC checking. |

The **220 Squelch** row is shown on this build even though the radio's bands are 127-178, 190-282 and 380-564 MHz:
190-282 MHz includes 220 MHz.

### Display options

<table>
<tr>
<td align="center"><img src="screens/42-display-1.png" width="240" alt="Display options 1"><br>Display options, part 1</td>
<td align="center"><img src="screens/42-display-2.png" width="240" alt="Display options 2"><br>Part 2</td>
<td align="center"><img src="screens/42-display-3.png" width="240" alt="Display options 3"><br>Part 3</td>
</tr>
</table>

| Row | Shown | What it does |
| --- | --- | --- |
| **Text size** | 1 | A text size or style setting (this is the first row of the list). |
| **Brightness** | 100 % | Screen brightness in the day. |
| **Nite bright** | 100 % | Brightness when night mode is on. |
| **Min bright** | 0 % | The lowest brightness (backlight off level). |
| **Mode** | Auto | The backlight mode. |
| **Timeout** | No | How long the backlight stays on. |
| **Screen** | Normal | Normal or inverted display. |
| **Auto night** | Off | Switches to the night settings automatically. |
| **Order** | Ct/DB/TA | The order in which a caller's name sources are tried (by the abbreviations: contact, database, talker alias). |
| **Contact** | 2 lines | How a long contact name is split over the screen. |
| **Time** | Off | Shows the time in the header. |
| **Battery** | % | Shows the battery as a percentage or in volts. |
| **Info** | Off | Extra information on the home screen. |
| **Volume** | On | A volume indicator on screen. |
| **LEDs** | On | The radio's LEDs. |
| **Timezone** | +0:00 | The time-zone offset from UTC. |
| **UTC** | Yes | Whether time is shown as UTC (Yes) or local time. |
| **Show dist** | Off | Shows the distance to a heard station. |
| **Last talker** | Off | Shows the last talker on the home screen. |
| **Main scr** | New | The home screen style (the screenshots in this manual use **New**). |

### Sound options

<table>
<tr>
<td align="center"><img src="screens/43-sound-1.png" width="320" alt="Sound options 1"><br>Sound options, top of the list</td>
<td align="center"><img src="screens/43-sound-2.png" width="320" alt="Sound options 2"><br>Lower half</td>
</tr>
</table>

| Row | Shown | What it does |
| --- | --- | --- |
| **Timeout beep** | 10 s | A warning beep before the transmit time-out. |
| **Beep vol** | -6 dB | The volume of the key and warning beeps. |
| **DMR beep** | Both | When to beep on DMR events. |
| **RX beep** | None | A beep when a call is received. |
| **Talker** | N/A | A beep when a new talker begins (not available here). |
| **DMR mic** | 0 dB | Microphone gain for DMR. |
| **FM mic** | 0 dB | Microphone gain for FM. |
| **VOX Thres.** | 20 | The VOX trigger threshold. |
| **VOX Tail** | 2.0 s | How long VOX keeps transmitting after the voice stops. |
| **Prompt** | Beep | Beep, or spoken voice prompts. |
| **DMR Rx AGC** | Off | Automatic gain control on DMR receive. |

### Language, Theme, APRS and DW Options

<table>
<tr>
<td align="center"><img src="screens/44-language.png" width="200" alt="Language"><br>Language</td>
<td align="center"><img src="screens/45-theme.png" width="200" alt="Theme chooser"><br>Theme chooser: Night or Day</td>
<td align="center"><img src="screens/46-aprs.png" width="200" alt="APRS options"><br>APRS options</td>
<td align="center"><img src="screens/47-dual-watch.png" width="200" alt="DW options"><br>DW Options</td>
</tr>
</table>

- **APRS options** rows, from the top: Hi Speed, T. Angle, T. Slope, T. Time, Mode, Ch Power, Location, Interval, Decay,
  Compress, Slow Rate, Fast Rate, Low Speed. These are OpenGD77's APRS beacon settings (see its guide).
- **DW Options** rows: Dual screen, Row watch, 2nd side, Home, Speed, On signal.

## 8. Encryption keys on the radio

The radio has **64 key records**. Each record holds one key of one kind, has a **key ID** that is sent on the air, and
(for AES and ARC4) the call tells the receiver which key to use by that ID. The concepts (kinds, key IDs, which "EP" is which,
and what is and is not secure) are explained in [GETTING_STARTED.md, section 8](GETTING_STARTED.md#8-load-keys).
This section shows the on-radio screens. Keys can also be loaded over USB with the [CPS app](#11-the-opentyt-cps-desktop-app)
or `aes_key_tool.py`, which is less error-prone for the long AES keys.

All key screens use the same keys: **Up/Down** step a character (0 to F), **Left/Right** move the cursor, **0 to 9**
type a digit, **Green** saves, **Red** cancels.

> **The keys in these screenshots are fakes** (`1234567890123456` repeated, and similar) made up for the pictures.
> Never use a pattern like that as a real key.

### Open the key list

**Menu > Options > Crypto.** The list shows **Key 1** to **Key 64**, then a **Global TX key** row (the last row; the list wraps
so it also appears above Key 1). A record shows `---` when empty, or its kind and key ID once it holds a key.

<table>
<tr>
<td align="center"><img src="screens/60-crypto-list-empty.png" width="320" alt="Crypto Keys, empty"><br>The key list on a radio with no keys</td>
</tr>
</table>

In the list: **AES** is AES-256, **ARC4** is Enhanced Privacy (RC4). The number is the
key ID the record sends.

### Enter a new key

1. Highlight an **empty** record and press **Green**. The radio asks you to **choose a kind**.
2. Pick the kind with **Up/Down** and press **Green** (**Red** goes back).
3. Type the key and press **Green** to save.

What each kind asks for:

| Kind | Key size | Entry screen | Key ID the record starts with |
| --- | --- | --- | --- |
| **AES-256** | 32 bytes: **64 hex characters**, shown as four rows of 16 ("as in TYT CPS") | [pictures below](#aes-256) | `0xF0` + the record number (record 1 sends 241, `0xF1`) |
| **ARC4** (Enhanced Privacy) | 40 bits: **10 hex characters** | [picture](#arc4) | the record number (record 2 sends 2) |

#### AES-256

<table>
<tr>
<td align="center"><img src="screens/62-aes-blank.png" width="240" alt="AES entry, blank"><br>A blank AES-256 entry: 64 zeros</td>
<td align="center"><img src="screens/63-aes-typing.png" width="240" alt="AES entry, typing"><br>Typing: the first row is filled</td>
<td align="center"><img src="screens/64-aes-complete.png" width="240" alt="AES entry complete"><br>All four rows typed. Green saves.</td>
</tr>
</table>

Typing 64 characters on the keypad is slow and easy to get wrong. For AES-256 it is usually better to load the key from the computer
and use the radio for checking and for key IDs.

After saving, the list shows `AES 241` for record 1:

<p><img src="screens/65-list-aes.png" width="320" alt="List with one AES key"></p>

#### ARC4

<table>
<tr>
<td align="center"><img src="screens/70-arc4-entry.png" width="200" alt="ARC4 entry"><br>ARC4: 10 hex</td>
<td align="center"><img src="screens/71-arc4-typed.png" width="200" alt="ARC4 typed"><br>ARC4 with a key typed</td>
</tr>
</table>

### Look at or change an existing record

Press **Green** on a record that holds a key. The screen says what it holds now (`now: AES-256, ID 241`) and offers:

- the **kinds**: choosing one and pressing **Green** replaces the key (you enter a new key);
- **Key ID**: change the ID the record sends;
- **View key**: show the key on the screen.

<table>
<tr>
<td align="center"><img src="screens/66-key-actions.png" width="240" alt="Key actions"><br>The record's menu: <code>now: AES-256, ID 241</code></td>
<td align="center"><img src="screens/67-key-actions-keyid.png" width="240" alt="Key ID row"><br>Down to <b>Key ID</b>: Green changes it</td>
<td align="center"><img src="screens/77-view-key-row.png" width="240" alt="View key row"><br>Down to <b>View key</b>: Green shows the key</td>
</tr>
</table>

#### Key ID

A call names its key by key ID, so **every radio that shares a key must use the same ID for it**, whatever record it sits in.
The screen shows the ID in decimal and hex. Type a number (0 to 255) with **0 to 9**, or use **Up/Down** (±1) and **Left/Right**
(±16), then **Green**.

<table>
<tr>
<td align="center"><img src="screens/68-key-id.png" width="240" alt="Key ID screen"><br>Record 1's ID: 241 = <code>0xF1</code></td>
<td align="center"><img src="screens/69-key-id-200.png" width="240" alt="Key ID 200"><br>After typing 200 (<code>0xC8</code>), Green saves</td>
</tr>
</table>

(In the emulator, typing `2 0 0` on this screen replaced 241 with 200.)

#### View key

<p><img src="screens/78-view-key.png" width="320" alt="View key screen"><br>View key: the key and its ID. <b>Red</b> goes back.</p>

**View key** shows the key on the screen for anyone holding the radio. If you do not want that, build with `DMR_KEY_VIEW=0`
(see BUILD.md, "Keys"); the entry then does not exist. See also GETTING_STARTED.md section 12 on key security.

### Delete a record

**SK2 + Green** on a record in the list empties it. The firmware's source calls this a deliberate combination, to guard against
wiping a key by accident. (Not exercised in the emulator.)

### The global TX key

The last row of the list, **Global TX key**, is the key used by every channel whose Key setting is **Inherit** ([section 9](#9-choosing-a-key-for-a-channel)).
Highlight it and press **Left/Right** to step through the records that hold a key, or **Off** for no default key.

<table>
<tr>
<td align="center"><img src="screens/75-global-tx-row.png" width="320" alt="Global TX key row, Off"><br>The row highlighted, set to <b>Off</b></td>
<td align="center"><img src="screens/76-global-tx-key1.png" width="320" alt="Global TX key row, Key 1"><br>After Right: <b>Key 1</b> is the global TX key</td>
</tr>
</table>

## 9. Choosing a key for a channel

Each **DMR** channel has a **Key** setting in **Channel details**. Open it with **SK2 + Green** on the home screen, or
**Menu > Channel details**. The list shows the current channel's settings; for a DMR channel the **Key** row is the last
one (and the list wraps, so it is also directly above the channel name).

<table>
<tr>
<td align="center"><img src="screens/80-channel-details-1.png" width="240" alt="Channel details 1"><br>Channel details, part 1</td>
<td align="center"><img src="screens/81-channel-details-2.png" width="240" alt="Channel details 2"><br>Part 2</td>
<td align="center"><img src="screens/82-channel-details-3.png" width="240" alt="Channel details 3"><br>Part 3</td>
</tr>
</table>

The rows for a DMR channel, top to bottom: **name**, Rx, Tx, Mode, Location, Lat, Lon, DMR ID, Color Code, Timeslot, TG Lst,
Contact, Rx CSS, Tx CSS, BW, Step, TOT, Rx Only, Zone Skip, All Skip, VOX, Ch Power, Squelch, Beep, Eco, TA Tx TS1, TA Tx TS2,
APRS, Force DMO, **Key**. (FM channels have the same list, with N/A where a row does not apply.)

Move to **Key** and press **Left/Right** to choose:

<table>
<tr>
<td align="center"><img src="screens/83-channel-details-4.png" width="240" alt="Key: Inherit"><br><b>Inherit</b>: use the global TX key</td>
<td align="center"><img src="screens/84-channel-key-1.png" width="240" alt="Key: 1"><br>One Right: <b>record 1</b></td>
<td align="center"><img src="screens/85-channel-key-2.png" width="240" alt="Key: 2"><br>Right again: record 2</td>
</tr>
</table>

| Key shows | The channel uses |
| --- | --- |
| **Inherit** | the **global TX key** |
| **1** to **64**, with the record's name (or its kind if it has no name) | that record |
| **Off** | nothing: always clear |
| **N/A** | (analog channels, the VFO, and channels with their own DMR ID: they cannot have a key setting) |

In the pictures the text after the record number is the record's name. (The emulator session gave the demo records the names
"1", "2", "3".) For how the setting interacts with receiving and encrypted SMS, see
[GETTING_STARTED.md, section 9](GETTING_STARTED.md#9-choose-which-key-each-channel-uses).

> The Key row is saved to the channel as soon as you change it (GETTING_STARTED.md, section 9). This was not exercised in the
> emulator, which does not keep a session between runs.

## 10. Messages

On builds with encrypted DMR SMS (`full`, `dev-prov`), **Menu > Options > Messages** opens the message screens.

<table>
<tr>
<td align="center"><img src="screens/49-messages.png" width="320" alt="Messages menu"><br>Messages: New Message, Inbox, Sent. The small numbers at the bottom are diagnostic counters.</td>
<td align="center"><img src="screens/50-messages-inbox.png" width="320" alt="Inbox, empty"><br>Inbox, empty. <b>Red</b> goes back.</td>
</tr>
</table>

Messages follow the same key rule as voice: they are encrypted with the channel's key. See GETTING_STARTED.md, section 8.

## 11. The OpenTYT CPS (desktop app)

The OpenTYT CPS is a Python app in `MDUV380_firmware/tools/gui` that reads and writes the radio over USB: **Codeplug**
(read, back up, edit channels, write, restore), **Keys** (load, verify, reveal, delete, global TX key) and **Firmware** (check
the donor, build, flash). Its pictures live in its own folder; they show the **simulated radio**. Full documentation:
[the app's README](../MDUV380_firmware/tools/gui/README.md).

<table>
<tr>
<td align="center"><img src="../MDUV380_firmware/tools/gui/docs/codeplug-tab.png" width="400" alt="Codeplug tab"><br>Codeplug tab</td>
<td align="center"><img src="../MDUV380_firmware/tools/gui/docs/keys-tab.png" width="400" alt="Keys tab"><br>Keys tab</td>
</tr>
<tr>
<td align="center"><img src="../MDUV380_firmware/tools/gui/docs/flash-in-progress.png" width="400" alt="Flashing"><br>Firmware tab, flashing</td>
<td></td>
</tr>
</table>

> **📷 Photo needed: `photos/cps-real-radio.png`.** The same tabs connected to a real radio, once the app has been run against one
> (these pictures are of the simulated radio).

## 12. Quick reference

### Where is it?

| I want to | Go to |
| --- | --- |
| Change channel | Turn the channel knob |
| Change zone | Green, Green, pick a zone, Green |
| Switch between channel and VFO | Red on the home screen |
| See a channel's settings | SK2 + Green on the home screen, or Menu > Channel details |
| Choose a channel's encryption key | Channel details, last row (**Key**) |
| Load an encryption key | Menu > Options > Crypto, Green on a record |
| Change a key's on-air ID | Crypto, Green on the record, **Key ID** |
| Set the default key | Crypto, last row (**Global TX key**), Left/Right |
| See battery, time, temperature | Menu > Radio info, Down for the next page |
| See the firmware build | Menu > Firmware info |
| Switch theme | Menu > Options > Theme |
| Send an encrypted SMS | Menu > Options > Messages (`full` builds) |

### Key screens at a glance

| Screen | Up/Down | Left/Right | 0-9 | Green | Red |
| --- | --- | --- | --- | --- | --- |
| Key list | move | (global TX row: change) | | open record | back |
| Choose a kind | choose | | | enter new key | back |
| Key entry | character 0 to F | move cursor | type | save | cancel |
| Key ID | ±1 | ±16 | type the number | save | cancel |
| Record menu | choose | | | do it (new key, Key ID, View key) | back |
| View key | | | | | back |

### Troubleshooting on the radio

| Problem | What to check |
| --- | --- |
| The radio hears noise or nothing on an encrypted call | Both radios hold the key with the **same key ID**; the sender's channel Key is not Off. The CPS's **Read Keys** shows a check value that must match on both radios. See GETTING_STARTED.md, sections 10 and 13. |
| A menu in this manual is missing | Check the build profile ([section 3](#which-profile-are-the-screenshots-from)). |
| The Key row says N/A | The channel is analog, or you are in VFO mode, or the channel uses its own DMR ID. |

## 13. Glossary

| Term | Meaning |
| --- | --- |
| **Codeplug** | The radio's stored channels, zones, contacts and talk-group lists. |
| **Zone** | A named list of channels. |
| **VFO** | A free-tuned frequency, not tied to a channel. |
| **Colour code (CC), timeslot (TS)** | DMR settings that a channel's frequency, colour code and timeslot must match on both radios. |
| **TG (talk group)** | A DMR group a call is addressed to. |
| **Key record** | One of the 64 slots in the key store. |
| **Key ID** | The number sent on the air that tells a receiver which key to use. |
| **Global TX key** | The default key for channels whose Key setting is Inherit. |
| **AES-256** | DMRA AES-256 voice encryption. |
| **ARC4 / Enhanced Privacy (EP)** | RC4 with a 40-bit key: MotoTRBO's Enhanced Privacy, the same scheme as TYT's "Universal RC4". |
| **DFU mode** | The bootloader mode the radio is flashed in. |
| **Codec donor** | TYT's MD-9600 V5 firmware file, from which the loader takes the AMBE+2 voice codec at flash time. |
| **Profile** | A build configuration: `release`, `full`, or a `dev-*` profile. |

## 14. Index of screenshots

Every picture is in [`screens/`](screens/). The first column is the file name.

| File | Shows | Used in |
| --- | --- | --- |
| `01-splash` to `04-first-vfo` | First start of a blank radio | [4](#4-first-start) |
| `10-home-fm`, `11-home-fm-next` | FM channels | [5](#5-the-home-screen) |
| `12-zone-list` | Zone list | [5](#5-the-home-screen) |
| `13-home-dmr`, `14-home-dmr-next` | DMR channels | [5](#5-the-home-screen) |
| `15-vfo` | VFO mode | [5](#5-the-home-screen) |
| `20-main-menu` | Main menu | [6](#6-the-main-menu) |
| `21` to `24` | Contacts, DMR contacts, contact actions, DTMF list | [6](#contacts) |
| `25-rssi`, `26-firmware-info` | RSSI meter, Firmware info | [6](#rssi-and-firmware-info) |
| `27-last-heard`, `28` to `34` | Last heard and the seven Radio info pages | [6](#last-heard-and-radio-info) |
| `35-gps` | GPS | [6](#satellite-and-gps) |
| `40-general-*` | General options | [7](#general-options) |
| `41-radio-*` | Radio options | [7](#radio-options) |
| `42-display-*` | Display options | [7](#display-options) |
| `43-sound-*` | Sound options | [7](#sound-options) |
| `44-language`, `45-theme`, `46-aprs`, `47-dual-watch` | Language, Theme, APRS, DW Options | [7](#language-theme-aprs-and-dw-options) |
| `49-messages`, `50-messages-inbox` | Messages | [10](#10-messages) |
| `60` to `78` | The Crypto Keys screens | [8](#8-encryption-keys-on-the-radio) |
| `80` to `87` | Channel details and the channel Key setting | [9](#9-choosing-a-key-for-a-channel) |

## 15. Appendix: remaking the screenshots

The pictures are made from the firmware's own UI code, so they stay in step with it. After a firmware change that affects a
screen, remake them:

```sh
docs/screens/make_screens.sh            # runs every script in docs/screens/scripts/
```

Needs a Linux computer with `gcc`, Python 3 and Pillow. It builds the emulator for the `full` profile (about 20 seconds the first
time) and replaces the PNGs in `docs/screens/`. To add a screen, add `key` and `shot` lines to a script, or write a new `.emu`
file there; the script format is in the [emulator README](../MDUV380_firmware/tools/emu/README.md). Two things to know when writing
scripts:

- **Wait between key presses.** The emulator's key queue is quick, but the firmware needs a moment to switch screens. The scripts
  here put `wait 220` after every key, which is why they are long; without it, keys typed after opening a screen can be lost.
- **Menu positions are remembered.** Going back to a menu returns to the item you left, and lists wrap around. The scripts open
  each menu from the home screen, or count Up/Down from where they know the cursor is.

What the emulator cannot show: anything that needs the radio chips, audio, USB or GPS (transmit and receive screens, the
spectrum and signal readings, real battery and temperature), PTT, the side keys other than SK2, and the orange top button.
Pictures of those need a photograph of the real radio.
