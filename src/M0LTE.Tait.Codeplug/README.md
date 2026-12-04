# M0LTE.Tait.Codeplug

A Tait TM8100/TM8200 codeplug library, reverse-engineered from Free Serial Analyzer captures of the
Windows CPS. It reads and writes the codeplug over the serial programming interface without the CPS,
exposes a typed, version-pinned field map for the whole CPS Data form and the channel table, and
applies the Packet.NET (PDN) upgrade profiles. The read + write path is hardware-validated against a
real TM8100.

The CLI front-end that ships from the same repo, `tait-codeplug`, is a thin layer over this library:
see [github.com/M0LTE/tait-codeplug](https://github.com/M0LTE/tait-codeplug) for prebuilt binaries.

## The protocol, in short

- ASCII-hex, line-oriented, CR-terminated, strictly lock-step (every command gets one `>` prompt
  before the next).
- Records share the `.m8p` framing `<addr:4hex><len:2hex><data><checksum:2hex>`; checksum is the
  CCDI-family negated sum over the decoded bytes (whole record sums to 0 mod 256). `addr` is
  `(section << 8) | index`.
- Session: `^` (reset -> `v`), `#` (enter programming -> `>`), `ld` -> `{C05}`, `d00` -> `{C01}`.
  Read a section: `r<section>`. Write: `b`, `i<arg>`, a run of `w<record>`, `e`. Teardown: `^`.
- Baud opens at 9600, switches to 19200 for the transfer.

The full write-up is in [`docs/research/tait-codeplug-protocol.md`](https://github.com/packet-net/packet.net/blob/main/docs/research/tait-codeplug-protocol.md)
and the programming brief it came from is [`docs/research/tait-codeplug-programming-brief.md`](https://github.com/packet-net/packet.net/blob/main/docs/research/tait-codeplug-programming-brief.md),
both in the packet.net repo where this code started life.

## What is here

- `CodeplugChecksum` / `CodeplugRecord` / `CodeplugImage` - the record model, checksum, and .m8p
  load/save + section map. Fully offline and unit-tested.
- `Fields/` - the typed, version-pinned field map (`CodeplugFields`, `CodeplugEnums`,
  `ChannelBits`): channels (frequency, bandwidth, power, CTCSS/DCS, birdie killer), the whole CPS **Data**
  form (its General, Serial Communications, RF Modems, SDM and TOTAL Transparent Mode tabs live in the
  one data/signalling record; the GPS and Customer Data tabs are separate records; plus the unit data
  identity), and audio taps. Each field is pinned by a test.
- `FieldConsole` - name/value access used by the `dump`/`get`/`set` CLI verbs.
- `CodeplugFields.ApplyPdnBasic()` / `ApplyPdnExtra()` / `ApplyPdnInternal()` - the PDN upgrade profiles (see below).
- `ISerialLine` / `SerialPortLine` - the byte seam (mirrors `Packet.Radio.Tait.ISerialIo`); tests
  substitute a scripted mock radio.
- `TaitProgrammer` - the lock-step transport state machine (connect, interrogate, read, write).

## Using it

```csharp
using M0LTE.Tait.Codeplug;

// Offline: load a CPS .m8p save and read a field.
CodeplugImage image = CodeplugImage.LoadM8p(File.ReadAllText("radio.m8p"));
CodeplugFields fields = CodeplugFields.Open(image);
Console.WriteLine(FieldConsole.Get(fields, "ch0.bandwidth"));

// Live: read the codeplug off a radio latched into programming mode (power-cycle it as you connect).
using var programmer = new TaitProgrammer(new SerialPortLine("/dev/ttyUSB0"));
CodeplugImage live = programmer.ReadImage();
```

## Upgrade profiles

Composable patches that *upgrade a radio to the Packet.NET feature set* without touching its RF
config (channels, frequencies, power), so they layer safely onto a radio already provisioned for its
environment. They change the data record (0x09), the audio block (0x3B), the digital I/O lines they
program (0x37), the PTT table (0x19), the three Key Settings items (0x0F, 0x03, 0x18) and the network
table (0x15). For a radio arriving from a foreign application, prefer a clean flash of a full codeplug
first, then apply a profile.

They nest: `audio-and-ptt` is the aux-connector modem wiring, `pdn-basic` is that plus the CCDI
command channel, `pdn-extra` is that plus the FFSK modem, and `pdn-internal` is `pdn-extra` moved onto
the internal options connector. Apply the one that describes the radio - the outer ones carry the inner
ones. `audio-and-ptt` is exposed on its own for a radio that needs only the wiring: one whose data
settings are already right, or one being set up for an external modem without the CCDI side.

- **`audio-and-ptt`** wires the modem to the **auxiliary connector**: the
  `audio packet-defaults` block (Rx tap-out **R2**, type Split so the speaker keeps working, unmute
  **Except on PTT**; EPTT1 tap-in **T12**; R2 is after the radio's per-width scaler and T12 goes through it, so the level is the same at every channel width, and Tait recommend the pair for mixed widths), **AUX_GPI1 as an active-low External PTT 1 input** (the line
  a soundcard interface or TNC keys), and **External PTT 1 transmitting Data from the Audio Tap In**
  rather than Voice from the aux mic - without that last one the line keys the radio but puts the wrong
  audio on air. Those three records - 0x19, 0x37 and 0x3B - come out byte-identical to a CPS save of the
  same configuration on a default TM8100 codeplug, apart from the two tap numbers in 0x3B (the save used R1 and T13). It never touches the data record. It also programs
  the front-panel **F1 key to Squelch Override** (see [Function keys](#function-keys)) and winds the
  **Tx timer out to its 250-second maximum** (see [Tx timer](#tx-timer)) - neither is part of the
  wiring, but both are wanted on every radio these profiles provision, and this is the one they all
  pass through.
- **`pdn-basic`** is `audio-and-ptt` plus the CCDI command channel that carries `Packet.Radio.Tait`'s
  telemetry and control: averaged/instantaneous RSSI, forward/reverse power, PA temperature,
  status/identity, transmitter keying, and the PROGRESS stream for carrier-sense (DCD) and external-PTT
  edges. It sets CCDI-mode-allowed on, power-up state to Command (so the radio is always
  CCDI-reachable), progress messages on, the command baud to 28800, and the **data port to Mic** - the
  front-panel connector the host's serial lead plugs into, and so where the CCDI channel it has just
  turned on comes out on a radio with no options board.
- **`pdn-extra`** includes `pdn-basic` and adds the TNC-less internal FFSK packet modem plus the SDM
  side channel used for mode signalling: transparent mode on, **ignore-escape-sequence off** (so the
  transport can escape back to command mode - without this the radio wedges), ignore-subaudible on the
  data path, the transparent terminal baud (28800) and over-air FFSK baud (2400), and SDM + CCDI SDM
  output. The over-air baud must match at both ends; adjust the bauds for your setup.
  Like `pdn-basic` it leaves the audio taps and AUX_GPI1 wired for the auxiliary connector, so the same
  codeplug also serves an external soundcard or TNC on that connector.
- **`pdn-internal`** is `pdn-extra` for a radio carrying a Packet.NET internal options board (a USB
  sound-card plus serial interface on the internal options connector). On top of `pdn-extra` it moves the
  data port off Mic and onto Internal Options with no flow control, routes the audio for a sound-card modem (Rx
  tap-out **R2** split, flat discriminator audio, unmuted Except on PTT so the modem hears every burst
  from its first millisecond and does its own carrier detect; EPTT1 tap-in T12 - the same `audio
  packet-defaults` block as the other profiles), and programs **IOP_GPIO1 as an active-low External PTT 1 input**, the
  line the board's PTT transistor pulls low. Because the keying line moves onto the options connector
  it also **releases AUX_GPI1** back to Unassigned - the input `audio-and-ptt`, and so `pdn-basic`,
  programs for a modem on the auxiliary connector - so only the board can key the radio and a floating
  aux pin cannot. External PTT 1 stays set to transmit Data from the Audio Tap In: that is the keying
  source the board's line is wired to, only the pin changes. RF configuration is still untouched.

## PTT sources

The PTT form is record 0x19: three 31-bit entries packed LSB-first with no padding, one per keying
source - `PttSource.Ptt`, `ExternalPtt1`, `ExternalPtt2` - so entry *n* starts at bit 31*n*. One field
of each entry is mapped: bits 11-12, which carry the CPS's "PTT Transmission Type" and "Audio Source"
pair. As with the digital lines these are whole combinations lifted from real CPS saves rather than a
bit per dropdown, exposed as `PttTransmission`: `Voice` (Transmission Type Voice, Audio Source AUX MIC -
the default for all three sources) and `DataFromAudioTapIn` (Transmission Type Data, Audio Source Audio
Tap In - what an external modem keying the radio wants). Anything else reads `Other`, is preserved, and
is refused for writing. `get radio.m8p | grep ptt.` lists all three; `set radio.m8p ptt.eptt1
DataFromAudioTapIn` sets one.

## Programmable I/O digital lines

The Digital tab of the Programmable I/O form is record 0x37: one variable-length entry per line (a
6-bit line index, an 8-bit label length, the CPS "Pin" label as 7-bit ASCII, then 62 configuration
bits), fifteen entries on a TM8100. The 62 configuration bits are **not** mapped field by field. What
`CodeplugFields` knows are whole-line configurations lifted byte-for-byte from real CPS saves, exposed as
`DigitalIoRole`: `Unassigned` (the default for every line), `ExternalPtt1Input` (Input, External PTT 1,
active low - the configuration Tait's 3DK manual specifies for an external modem's PTT, as saved by the
CPS in the TARPN TM8105 template), and `BusyStatusOutput` (Output, Busy Status). Anything else reads as
`Other`, is preserved untouched, and cannot be written. `GetDigitalIoRole` / `SetDigitalIoRole` take a
`DigitalIoLine`; the console names them `gpio.aux_gpi1` .. `gpio.aux_gpio7`, `gpio.iop_gpio1` ..
`gpio.iop_gpio7` and `gpio.ch_gpio1`.

## Function keys

The Key Settings form is record 0x0F: four 20-bit entries, one per front-panel key, in `FunctionKey`
order `F1`..`F4`, all zero on a default codeplug. As with the digital lines, an entry is read and
written **whole** - it carries the function and its parameters together, and one save cannot say which
bits are which - exposed as `FunctionKeyRole`. `Unassigned` and `SquelchOverride` (the key opens the
receiver's mute, so the speaker passes audio whatever the squelch and subaudible signalling would
otherwise do) can be written; `AudibleIndicatorsVolume`, `ActionDigitalOutputLine` and
`BacklightingToggle` are recognised on read only. Anything else reads as `Other`, is preserved
untouched, and cannot be written.

Programming a key is not one record but three items, which is why only the roles with a matched
before/after CPS capture can be written:

| item | what it holds |
|---|---|
| `0x0F` | the key table itself - the 20-bit entry per key |
| `0x03` | 65 14-bit entries, one per assignable function, recording whether it is in use by a key. Squelch Override is entry 43: `0x2000` unused, `0x0C00` used. It follows the *function*, not the key - it is identical in a save with Squelch Override alone and one with three other keys alongside it |
| `0x18` | a list of 22-bit entries, one per programmed key in the order they were programmed, its length in the item index. Absent entirely on a default codeplug. Squelch Override's entry is `0x10` |

The 0x18 list is otherwise undecoded, so it is maintained as a set: the entry is appended when the
function comes into use and dropped when the last key using it is cleared. Setting `F1` to Squelch
Override on a factory-default TM8100 codeplug reproduces a CPS save of that edit byte for byte in every
record of the file; clearing it again restores the default records exactly, 0x18 included. Only `F1`
has been captured - the key table entry is unambiguously per-key, but bench the result if you program
Squelch Override onto another key.

`GetFunctionKeyRole` / `SetFunctionKeyRole` take a `FunctionKey`; the console names them `key.f1` ..
`key.f4`. `get radio.m8p | grep key.` lists all four; `set radio.m8p key.f1 SquelchOverride` sets one.

## Tx timer

`TxTimerSeconds` is the CPS's **Tx Timer Duration**, Networks > Basic Settings > Basic Network Settings
tab: how long the radio may transmit before the timer drops the carrier. It reads and writes in
**seconds**, `0` means **no time-out at all**, and `MaxTxTimerSeconds` (250) is the CPS's maximum. A
factory-default codeplug carries 60. The console names it `txtimer`.

Item 0x15 is the network table - one entry per network, packed LSB-first, the first starting at bit 0
of record 0x15/0. The timer is two fields of that entry, which the CPS keeps in step:

| field | where | what it holds |
|---|---|---|
| duration | bits 52..59 | the time-out in seconds, `0`..`250` |
| flag | bit 7 | set whenever a duration is programmed, cleared when it is zero |

Writing the duration maintains the flag, so the result is byte-identical to the CPS's own save of the
same edit. Three CPS saves of one TM8100 codeplug (DBVer 0095) - the duration at its 60 s default, at
30 s, and at 0 - differ in this record and in **no other byte of the file**, which is what pins both
fields; `set txtimer` on the first reproduces each of the other two exactly, and restores the first.

Only the **first network** is mapped. A default codeplug carries exactly one, and no capture pins where
the next network's entry starts, so a codeplug with several networks has only its first one read and
written here.

## Status and safety

The read + write path is hardware-validated against a real TM8100 (a same-image write round-tripped
every writable record byte-identical), and the field map is validated field-by-field against
real-radio CPS saves. Field writes are byte-identical to the CPS's own saves. Safety rails:

1. Snapshot the current codeplug before writing (the CLI's `patch` verb does this automatically).
2. Codeplug region only - this never writes firmware.
3. Version-pin: the write path refuses a radio whose database version is not in its validated set
   (currently 0094 / 0095); the field offsets are version-specific.
4. The field map enforces the CPS's own input rules (value ranges, character sets, and the "only
   available if ..." availability dependencies), so the library will not write a state the CPS rejects.
5. Bench on a sacrificial radio first, and re-read (after a power-cycle) to verify a write.

A single-record write is acked but not committed by the radio, so a live field change writes the whole
codeplug; that is the validated write path.

## Licence

AGPL-3.0-or-later. See [LICENSE](https://github.com/M0LTE/tait-codeplug/blob/main/LICENSE).
