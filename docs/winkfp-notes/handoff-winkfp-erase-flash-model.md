# Handoff — WinKFP program flow vs. the fake ECU: the erase bug + the flash-memory model

> For the agent implementing the fix. This is a **guide document only** — no
> code is included beyond the reproduction test in §8. Read it top to bottom,
> then `docs/wire-protocol.md` (authoritative on-the-wire facts) and
> `src/sim.rs` / `src/respond.rs` before touching anything.
>
> **Bottom line:** the fake ECU's `flash_erase` erases `[addr, 0x40000)` — so a
> program-area erase @`0x10000` wipes the **calibration area** (AIF record,
> UPROG_EIN region table, ECU identifier) along with the program area. WinKFP
> reads those back after the erase and gets `0xFF` instead of the real bytes,
> and the CABD `SG_PROGRAMMIEREN` job aborts with **error 211 "Datatransmission
> to ECU disturbed"**. The fix is a **region-scoped erase**. On top of that,
> `respond` should treat the 256 KB image as **real mutable flash memory**:
> load it from `--flash` at start, apply erase/write as commands arrive, and
> dump the **final full 256 KB image** via `--dump` (both flags together).

---

## 1. Background — where the WinKFP effort is

`winkfpt.exe` (WinKFP, the OEM flashing tool) is run against the fake ECU
(`dde3-toolkit respond`) to validate the fake ECU against the real OEM
program flow. Two fake-ECU gaps were already fixed so the tool gets deep into
the flow:

| commit | fix | why the tool needed it |
|---|---|---|
| `27853d9` | `AIF_LESEN` (DS2 `0x02`) made param-aware | the CABD job sends `02 ff` (count query) first and was getting a 46-byte record where it expects a 1-byte count → COAPI 1060 |
| `accb258` | `07` flash-write family replies with the real ECU's 10-byte echo ack | the tool parses `12 0A A0 <sub> <addr3> <N> 01 <XOR>`; a bare `12 04 A0` made it abort with COAPI 1060 right after the first `07 0F` |

The `07`-family echo ack is the **real ECU's** reply shape (149 samples in
`captures/dde3-20261123-122003.log`). Keep that.

**Current state (this handoff):** running

```
dde3-toolkit respond --port <pty> --flash captures/actual_flash.bin
```

and driving the real `winkfpt.exe` "program" flow, the tool now:

1. reads the identifier (`FLASH_LESEN` @`0x3FF48`, 16 B) and the AIF
   (`FLASH_LESEN` @`0x3FCB2` / DS2 `0x02`) **correctly** — because `--flash`
   serves the real dump, these now read the real bytes (previously the
   built-in pattern returned garbled bytes → the earlier "Falsche SG Kennung"
   3011 error, now gone);
2. sends `ENDE` (`07 0F`) @`0x010000` and `ERASE` (`07 06`) @`0x010000`;
3. **then fails with error 211 "Datatransmission to ECU disturbed
   SG_PROGRAMMIEREN".**

The identifier/AIF reads are no longer the problem. The problem is what the
fake ECU does to its memory **after the erase**.

---

## 2. The bug — `flash_erase` over-erases into the calibration area

### 2.1 The code

`src/sim.rs`, `SimEcu::flash_erase` (≈ line 627):

```rust
fn flash_erase(&mut self, p: &[u8], len_echo: u8) -> Vec<u8> {
    // `12 09 07 06 <A_hi A_mid A_lo> 00` — no count in the frame; the
    // toolkit erases the whole writable area from `addr` to the end.
    if !self.flash_session_open() {
        return Self::status(p, 4, SB_NACK_FLASH);
    }
    if let Some(addr) = Self::addr_be(p) {
        if addr >= IMAGE_SIZE as u32 {
            return Self::status(p, len_echo, 0xB0);
        }
        self.flash[addr as usize..IMAGE_SIZE].fill(0xFF);   // ← BUG
        Self::flash_ack(p)
    } else {
        Self::nack(p)
    }
}
```

The frame carries **no count/size** — only a 3-byte address. The current
implementation interprets "no size" as *"erase everything from `addr` to the
end of the 256 KB image"* (`self.flash[addr..IMAGE_SIZE]`). That is the bug:
an erase @`0x10000` (program area) fills **`[0x10000, 0x40000)`** with `0xFF`,
which includes the entire calibration area.

### 2.2 Reproduction (confirmed)

Drove `SimEcu` (backed by `captures/actual_flash.bin`) through the exact
WinKFP sequence, then a read-back of the calibration area. Full test in §8.
Relevant output:

```
ERASE@10000              -> 12 0A A0 06 01 00 00 00 01   (erase ACKed)
READ@10000(4) post-erase -> 12 08 A0 FF FF FF FF          (program area erased — correct)
WRITE@10000(224)         -> 12 0A A0 02 01 00 00 E0 01    (write ACKed)
READ@10000(4) post-write -> 12 08 A0 AA AA AA AA          (write reads back — correct)
READ@3FCB2(4) cal        -> 12 08 A0 FF FF FF FF          ← calibration area WIPED
```

The program area behaves correctly (erase → FF, write → reads back). But the
calibration area at `0x3FCB2` (the AIF slot) — which held
`20 2C A3 9E …` in the loaded image — now reads **`FF FF FF FF`**. The
program-area erase destroyed it.

### 2.3 Why the real ECU does not do this

The program and calibration areas are **separate erase regions**. Evidence in
this repo:

- The two-phase full write (`write_full`, `src/protocol.rs` ≈ 1256–1294) does
  **erase @`0x10000`** (program) … then, in a second session, **erase
  @`0x38000`** (calibration) — two distinct erase operations. If a program
  erase already wiped the calibration area, the second erase would be pointless.
- The Galletto reference (`fakewritegalleto.txt`, cited at
  `src/protocol.rs:44-46`) likewise erases @`0x10000` and @`0x38000` as
  separate steps.
- The calibration area is where the ECU keeps its **identity** (AIF record,
  UPROG_EIN region table, identifier). A real ECU does not blow away its own
  identity when you erase the program area.

So on the real ECU, `ERASE @0x10000` leaves `[0x38000, 0x40000)` intact. The
fake ECU must do the same.

### 2.4 How this produces error 211

WinKFP's `SG_PROGRAMMIEREN` job reads the identifier and AIF **before** the
erase (to validate the file matches the ECU), then erases the program area and
programs it, then **re-reads** the identifier/AIF (to confirm they survived / to
write them back). Against the fake ECU that re-read returns all-`0xFF` (the
identifier decodes to the ASCII `"0000…"` = the "ZZZ / 000" the tool complained
about in the earlier 3011). The CABD job treats the disturbed read-back as a
failed datatransmission → **211**. (The exact COAPI frame for 211 is a
datatransmission-disturbed condition; the trigger here is the all-FF read-back
of identity data that should have survived the program-area erase.)

---

## 3. Flash layout (256 KB = `0x40000`) — reference

| Range | Region | Notes |
|---|---|---|
| `[0x00000, 0x08000)` | **IROM** | Never exposed — always reads `0xFF`. `FLASH_READ_START = 0x8000`. A real dump has this as FF. |
| `[0x08000, 0x10000)` | boot block / gap | Not part of the writable span. `FLASH_WRITE_START = 0x10000`. |
| `[0x10000, 0x38000)` | **Program area** (176 KB) | Erased by `ERASE @0x10000`. |
| `[0x38000, 0x40000)` | **Calibration area** (32 KB, last `0x8000`) | Erased by `ERASE @0x38000`. Holds the identity data below. |

Key offsets inside the calibration area (constants in `src/sim.rs` /
`src/protocol.rs`):

| Offset | What | Constant |
|---|---|---|
| `0x3FC9A` | UPROG_EIN region/segment table (24 B) | — |
| `0x3FCB2` | AIF programming record, slot 0 (46 B) | `AIF_SLOT` |
| `0x3FF48` | ECU identifier (16 B, ASCII) | — |

Constants: `IMAGE_SIZE = 0x40000`, `FLASH_READ_START = 0x8000`,
`FLASH_WRITE_START = 0x10000`, `CAL_START = 0x38000` (from
`crate::checksum`).

---

## 4. Fix spec — region-scoped erase

**Goal:** `ERASE @addr` erases from `addr` to the **end of the region that
contains `addr`** — never across a region boundary.

Change `SimEcu::flash_erase` (`src/sim.rs` ≈ 627) so the fill range is
region-bounded:

- `addr` in `[0x10000, 0x38000)` (program) → fill `[addr, 0x38000)`
- `addr` in `[0x38000, 0x40000)` (calibration) → fill `[addr, 0x40000)`
- `addr` in `[0x08000, 0x10000)` (boot/gap) → decide: most likely **NACK
  `0xB0`** (out of writable range) or a no-op ACK. The real ECU is never asked
  to erase here in the observed flows; pick NACK `0xB0` to be safe and note it.
- `addr < 0x08000` (IROM) → **NACK `0xB0`** (you cannot erase IROM).

The region end for a given `addr` is:

```
end = if addr < CAL_START { CAL_START } else { IMAGE_SIZE }
// i.e. program erase stops at 0x38000; cal erase runs to 0x40000.
self.flash[addr..end].fill(0xFF);
```

(`CAL_START` = `0x38000`, `IMAGE_SIZE` = `0x40000` — both already in scope via
`crate::protocol` / `crate::checksum`.)

**Notes / decisions for the implementer:**

- **"From `addr` to end-of-region" vs "the whole region."** In every observed
  flow the erase address is the region start (`0x10000` or `0x38000`), so both
  interpretations give identical results. "From `addr` to end-of-region" is the
  natural generalization and the safe choice; use it. If a future capture shows
  the ECU erasing the *whole* region regardless of `addr`, switch to that — but
  there is no evidence for it.
- **Do not change the ACK.** The erase must still reply with the real ECU's
  10-byte echo ack `12 0A A0 06 <addr3> 00 01 <XOR>` (the `07`-family shape,
  commit `accb258`). Only the *memory mutation* changes, not the reply.
- **Do not touch `flash_write` or `flash_read`** — they already read/write the
  in-memory buffer correctly (the repro confirms write-then-read-back works).
- Keep the `flash_session_open()` gate (UPROG_EIN + seed/key) and the
  out-of-range `0xB0` NACK as they are.

**Acceptance test:** the §8 reproduction test, with the assertion changed so
that after `ERASE @0x10000`, a `FLASH_LESEN` of the AIF slot returns the real
record (`20 2C A3 9E …`), **not** `FF FF FF FF`. The program-area assertions
(erase → FF, write → reads back) must still hold.

---

## 5. New model — `respond` treats the 256 KB image as real flash memory

The user's intent: the fake ECU should **always serve a real flash image**, and
that image should behave like real flash — a 256 KB buffer that is **loaded,
mutated by the session, and dumped out**.

### 5.1 The model

1. **Start:** the 256 KB buffer is populated from `--flash <file>` (a real
   256 KB dump, e.g. `captures/actual_flash.bin`). This file **is** the flash.
   (If `--flash` is omitted, fall back to the current built-in deterministic
   pattern — but the intended/primary mode is `--flash`.)
2. **During the session:** every `ERASE` and `WRITE` command **mutates the
   buffer in place** (already true); every `FLASH_LESEN` **reads the buffer**
   (already true). With the §4 fix, an erase only clears its own region.
3. **End:** `--dump <file>` writes the **final full 256 KB image** — the
   buffer's final state after the whole session — to `<file>`.

`--flash` and `--dump` are used **together**: `--flash` is the *input* image
(starting state), `--dump` is the *output* image (ending state). This lets you
start from a known-good dump, let a flashing tool program it, and capture
exactly what the tool produced.

```
dde3-toolkit respond --port <pty> \
    --flash captures/actual_flash.bin \
    --dump    out_after_winkfp.bin
```

### 5.2 What changes in code (locations only — implementer writes it)

- **`src/respond.rs`, the dump block (≈ line 323):** replace the
  `written_span()` / `dump_image()` logic with a **full-image dump**: always
  write `sim.flash_image()` (the whole 256 KB buffer) to the `--dump` path.
  Drop the "no flash writes received; nothing to dump" special case — with a
  loaded image there is always a 256 KB image to dump (even if the peer wrote
  nothing, dump the loaded image unchanged).
- **`src/respond.rs`, `dump_image` (≈ line 106):** no longer needed for the
  `--dump` path (the compact-span / `0x10000..0x40000` padding logic is
  superseded by the full-image dump). Remove or repurpose it. **Check first**
  whether `dump_image` / `written_span` is used by anything else (the `log sum`
  write-verification or E2E tests) before deleting — grep for `dump_image` and
  `written_span`.
- **`src/main.rs` (flag parsing, ≈ 239–306):** `--flash` and `--dump` are
  already parsed independently and can both be set — **no change needed** to
  allow them together. Just make sure the help text reflects the new
  "input image / output image" semantics.
- **`src/sim.rs`:** `flash_image()` (returns the buffer) and
  `with_flash_image` / `from_flash_file` (load a 256 KB image) already exist —
  the load side is done. Only the §4 erase fix is needed here.

### 5.3 Considerations / edge cases

- **IROM prefix.** The real ECU never exposes `[0, 0x8000)` — it always reads
  `0xFF`. A real `--flash` dump already has FF there, so loading one is fine.
  If you keep a non-`--flash` fallback (deterministic pattern), consider forcing
  `[0, FLASH_READ_START)` to `0xFF` so the fallback still mimics the real ECU.
  (Optional; note it if you do.)
- **Image size.** `with_flash_image` already rejects images that are not exactly
  `IMAGE_SIZE` (256 KB). Keep that — the model is "a 256 KB file is the flash."
- **`written_span` / `mark_written`.** These track what the peer wrote, used by
  the old compact dump and possibly by `log sum`. If you stop using them for the
  dump, confirm `log sum`'s write-verification (added for the 224-B full write,
  HANDOVER item 3) still works — it may rely on `written_span`. Don't break it.
- **Byte-exactness.** The dump must be the buffer verbatim (256 KB), so a
  `--flash` X → program → `--dump` Y round-trip is inspectable: `cmp`-ing X and
  Y shows exactly what the tool changed.

---

## 6. Verification plan

1. **Unit (the erase fix):** add/adjust the §8 reproduction test. After
   `ERASE @0x10000`: program area @`0x10000` reads FF; **AIF slot @`0x3FCB2`
   reads the real record (not FF)**; a write @`0x10000` then reads back. Also
   add a cal-erase case: `ERASE @0x38000` clears `[0x38000, 0x40000)` and
   leaves the program area untouched.
2. **E2E (no regression):** `cargo test` — the existing `tests/e2e_fake_ecu.rs`
   (full read, cal read, full write, cal write over a socat pty) must still
   pass. They need a real 256 KB dump at `captures/actual_flash.bin` (private —
   supply your own) plus `socat`.
3. **WinKFP re-run (the real goal):**
   ```
   dde3-toolkit respond --port <pty> --flash captures/actual_flash.bin --dump out.bin
   ```
   then run the real `winkfpt.exe` "program" flow against it (log to
   `captures/winkfp tests/`). **Expected:** the tool gets **past the erase** and
   continues the program sequence (AIF_SCHREIBEN / CODIERDATEN / checksum /
   DIAGNOSE_ENDE …). If it still fails, the *next* frames it sends reveal the
   next gap — iterate the same way: real-car sample → fake-ECU parity. The
   11-23 capture (`captures/dde3-20261123-122003.log`) is the only real-ECU
   source for `07`-family replies; if the tool needs a reply shape not in it,
   ask the user for a real-car capture before guessing.

---

## 7. Cheat sheet — facts already locked (don't re-derive)

- Reply framing: `0x12` prefix, `<DS2 payload> <XOR>`, 9600 8E1. LEN byte =
  total wire length incl. XOR (stamped by `SimEcu::handle`).
- `07`-family echo ack (ENDE/ERASE/WRITE/DATENBEREICH):
  `12 0A A0 <sub> <addr3> <N> 01 <XOR>` (real ECU, 149 samples).
- `FLASH_LESEN` request `12 09 06 00 <addr3> <count@7> <xor>` → reply
  `12 <LEN> A0 <count bytes> <XOR>`.
- `FLASH_LOESCHEN` request `12 09 07 06 <addr3> 00 <xor>` → 10-B echo ack.
- `FLASH_SCHREIBEN` request `12 <LEN> 07 02 <addr3> <N@7> <data…> <xor>` →
  10-B echo ack. (224-B data blocks = 233-byte wire frames.)
- Flash-session gate: `0x06`/`0x07` NACK `0xA2` until UPROG_EIN (`0x0D`) **and**
  seed/key are both done; cleared by DIAGNOSE_ENDE (`0x9F`).
- Identifier @`0x3FF48` (16 B ASCII); AIF slot @`0x3FCB2` (46 B); region table
  @`0x3FC9A` (24 B) — all in the calibration area, all must survive a
  program-area erase.

---

## 8. Appendix — the reproduction test (drop into `src/sim/tests.rs`)

This is the test that exposed the bug (it **passes today** and shows the
calibration area wiped; after the §4 fix, change the last assertion to expect
the real AIF bytes). `captures/actual_flash.bin` is required (private, 256 KB).

```rust
#[test]
fn winkfp_program_flow_erase_scoped() {
    let img = std::fs::read("captures/actual_flash.bin").unwrap();
    let mut s = SimEcu::with_flash_image(img).unwrap();
    let seed_key = |s: &mut SimEcu, z: u8| {
        let r = s.handle(&[0x12, 0x08, 0x90, 0x42, 0x4D, 0x57, z]);
        let key = crate::protocol::key_from_seed_reply(&r, z);
        s.handle(&[0x12, 0x08, 0x90, key[0], key[1], key[2], key[3]])
    };

    // Bootstrap exactly like WinKFP does (see the failing run's log).
    s.handle(&[0x12, 0x04, 0x00]);            // IDENT
    seed_key(&mut s, 0x2C);
    s.handle(&[0x12, 0x04, 0x0D]);            // UPROG_EIN
    s.handle(&[0x12, 0x09, 0x07, 0x0F, 0x03, 0xFC, 0xB2, 0x00]); // ENDE @0x3FCB2
    seed_key(&mut s, 0x2C);
    s.handle(&[0x12, 0x04, 0x0D]);            // UPROG_EIN
    // ... (identifier/AIF reads — all served correctly from the image) ...
    seed_key(&mut s, 0x01);
    s.handle(&[0x12, 0x09, 0x07, 0x0F, 0x01, 0x00, 0x00, 0x00]); // ENDE @0x10000
    let _ = s.handle(&[0x12, 0x09, 0x07, 0x06, 0x01, 0x00, 0x00, 0x00]); // ERASE @0x10000

    // Program area erased → FF (correct, both before and after the fix).
    let r = s.handle(&[0x12, 0x09, 0x06, 0x00, 0x01, 0x00, 0x00, 0x04]);
    assert_eq!(&r[3..7], &[0xFF; 4], "program area erased");

    // A write then reads back (already correct today).
    let mut w = vec![0x12, 0xE9, 0x07, 0x02, 0x01, 0x00, 0x00, 0xE0];
    w.extend(std::iter::repeat(0xAAu8).take(224));
    w.push(crate::protocol::xor_cs(&w[1..]));
    let _ = s.handle(&w);
    let r = s.handle(&[0x12, 0x09, 0x06, 0x00, 0x01, 0x00, 0x00, 0x04]);
    assert_eq!(&r[3..7], &[0xAA; 4], "write reads back");

    // THE BUG: calibration area (AIF slot) must SURVIVE a program-area erase.
    // Today this is FF FF FF FF (wiped). After the fix it is the real record.
    let r = s.handle(&[0x12, 0x09, 0x06, 0x00, 0x03, 0xFC, 0xB2, 0x04]);
    // BUG (today):  assert_eq!(&r[3..7], &[0xFF; 4]);
    // FIX (target): assert_eq!(&r[3..7], &[0x20, 0x2C, 0xA3, 0x9E]); // real AIF
    assert_ne!(&r[3..7], &[0xFF; 4], "calibration area must NOT be wiped by a program-area erase");
}
```
