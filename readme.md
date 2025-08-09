# Loop — The Possibility Engine

A kinetic, modular learning system that merges **analog motion**, **digital logic**, and **tactile creativity**. A hand crank moves a smartphone in a predictable path over **NFC tags**. The app reads tag **order** and **timing** to generate **Art**, **Music**, or **Math**.

> Tag it. Crank it. Build infinite possibilities.

---

## 1) MVP Overview

**Goal:** Build a weekend-ready prototype that scans ~1 tag/sec and renders real-time output on Android.

**Scope:**
- **Rig:** 220 mm radius tag ring, smooth hand crank, light governor.
- **Tags:** ~20 NTAG213 tags encoded with a compact binary spec (≤137 B each).
- **App:** Reads tags, buckets timing (Δt), and runs three interpreters (Art/Music/Math).
- **Demo:** Arrange a sequence, crank once around, see/hear the result.

Done = Smooth scans (>98% read rate), visible art strokes, 1‑bar music loop, `5 × 3 = 15` evaluation.

---

## 2) Quick Start

### Hardware (MVP)
- Base: 300 × 400 mm plywood/MDF (12–18 mm).
- Rotation: 12" turntable bearing *or* 8–10 mm shaft + 2 pillow blocks.
- Arm: 300 mm; tag center radius **R = 220 mm**.
- Governor: felt brake / small viscous damper.
- Phone mount: offset clamp so the NFC sweet spot passes over the tag path.
- **Tag spacing S ≈ 60 mm** (≈23°). Target speed **~6 rpm** → ~1 tag/sec.

### Tags
- 25× **NTAG213** stickers/cards (137 B payload). Keep antennas aligned tangentially.
- Color-code by module: Art / Music / Math / System.

### App (Android)
- Foreground NFC read, parse binary payload, compute Δt, feed mode interpreter.
- Modes: **Art**, **Music**, **Math** (toggle on-screen).

---

## 3) NFC Tag Encoding v0.1

Binary frame (≤137 bytes total).

```
[0..1]  Magic:        0x4C 0x50           // "LP"
[2]     Version:      0x01
[3]     Module:       u8   // 0=SYS,1=ART,2=MUS,3=MATH,4=LOGIC,5=SENSOR
[4]     Opcode:       u8   // per-module
[5]     Flags:        u8   // bit0=sticky,1=latent,2=timed
[6]     ArgLen:       u8   // N
[7..]   Args:         N bytes (varint/enums/mini-structs)
[..]    CRC16-CCITT:  2B   // poly 0x1021, init 0xFFFF
```

**Core opcodes**

- **SYS (0):** `NOP(0)`, `REPEAT(1)`, `END(2)`
- **ART (1):** `COLOR(0)`, `BRUSH(1)`, `DRAW(2)`, `AMPLIFY(3)`, `MIRROR(4)`
- **MUS (2):** `INSTRUMENT(0)`, `TEMPO(1)`, `SCALE(2)`, `NOTE(3)`, `REST(4)`, `FX(5)`
- **MATH (3):** `NUMBER(0)`, `OP(1)` (+,−,×,÷), `EQUALS(2)`

**Compact args**

- `NOTE`: u8 MIDI pitch (0–127)  
- `TEMPO`: u8 BPM (30–255)  
- `COLOR`: RGB444 (2 bytes r4 g4 b4)  
- `OP`: u8 enum {0:+,1:−,2:×,3:÷}  
- `SCALE`: u8 {0:major,1:minor,…} + `root`: u8 {0:C..11:B}  
- Typical tag payload: 8–32 bytes (plenty of headroom).

**Debounce:** ignore same **UID** within 300 ms.

---

## 4) Timing (Δt) Rules

- **Music:** Δt ≤400 ms → 1/16; ≤800 ms → 1/8; else → 1/4. *(Option: also map to velocity.)*
- **Art:** stroke width = map(Δt, 200..1200 → 1..6 px), clamped.
- **Math:** Δt ignored.

---

## 5) Example Tag Payloads (hex; CRC omitted here)

```
MUS INSTRUMENT=PIANO(id=1):  4C50 01 02 00 01 01 01  | CRC
MUS SCALE=MAJOR,ROOT=C:      4C50 01 02 02 00 02 00 00  | CRC
MUS NOTE E4 (0x40):          4C50 01 02 03 00 01 40  | CRC
ART COLOR Blue (0x00F):      4C50 01 01 00 01 02 0F 00  | CRC
MATH NUMBER=5:               4C50 01 03 00 00 01 05  | CRC
```

Use a writer to compute CRC16-CCITT over `[0 .. 6+N]`.

---

## 6) Android App — Skeleton

```kotlin
data class Event(
  val uid: ByteArray,
  val module: Int,
  val opcode: Int,
  val args: ByteArray,
  val t: Long,
  val dt: Long
)

override fun onNewIntent(intent: Intent) {
  val now = SystemClock.elapsedRealtime()
  val (uid, payload) = Nfc.read(intent) ?: return
  if (Debounce.seen(uid, now, 300)) return
  val msg = Parser.parse(payload) ?: return
  val evt = Event(uid, msg.module, msg.opcode, msg.args, now, now - State.lastT)
  State.apply(evt)
  when (State.mode) {
    Mode.ART -> ArtEngine.render(State, evt)
    Mode.MUS -> MusicEngine.render(State, evt)
    Mode.MATH -> MathEngine.render(State, evt)
  }
  State.lastT = now
}
```

**Folders**
```
app/
  core/ (crc, parser, varint, enums)
  modes/art/ (Brush.kt, CanvasView.kt)
  modes/music/ (Synth.kt, Sequencer.kt)
  modes/math/ (Eval.kt)
  ui/ (MainActivity, ModeToggle, Logger)
```

---

## 7) Build Steps (Rig)

1. Cut base; mount bearing/shaft.
2. Fabricate 300 mm arm; attach crank.
3. Print **radial jig** (R=220 mm, S=60 mm) and place tags.
4. Install phone clamp; align NFC coil over path.
5. Add governor; mark RPM scale; test with paper tags.
6. Encode deck; adjust spacing/speed until you get ~1 tag/sec reads.

---

## 8) Starter Tag Deck (20)

**Music (8):** PIANO, DRUMS, SCALE MAJOR/C, SCALE MINOR/A, TEMPO 100, FX DELAY, NOTE C4, NOTE E4, NOTE G4  
**Art (6):** COLOR Blue, COLOR Red, BRUSH Wave, BRUSH Dot, AMPLIFY, MIRROR  
**Math (4):** NUMBER 5, NUMBER 3, OP ×, EQUALS  
**System (2):** REPEAT, END

---

## 9) Troubleshooting

- **Reads are inconsistent:** Align phone’s NFC sweet spot; orient all tags tangentially; slow to ~6 rpm; increase dwell ≥150 ms.
- **Double reads:** Raise debounce window (300–400 ms), ensure single pass per tag.
- **Audio sloppy:** Enable low-latency mode; pre-load samples; avoid heavy GC during scans.
- **Misses at corners:** Ensure path keeps coil centered over tag; widen ring or reduce arm wobble.

---

## 10) Repo Layout (suggested)

```
/loop/
  /hardware/
    jig_r220_s60.stl
    rig_sketch.dxf
    bom_mvp.md
  /tags/
    deck_v01.csv
    writer.py
    examples_hex.md
  /app/
    build.gradle
    app/src/...
  /docs/
    loop_mvp_spec.md
    demo_sequences.md
  README.md
```

---

## 11) Roadmap

- **v0.2**: Signed decks (Ed25519), UID-masked parameter tweaks, Δt→velocity mapping.
- **v0.3**: Sensors (TEMP/TIME/POS), Loop World sandbox, community tag sharing.
- **v1.0**: Classroom kit, curriculum, IoT outputs (LEDs/robots).

---

## 12) License


