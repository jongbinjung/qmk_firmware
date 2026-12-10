# Layer Lock on the bottom-left corner key — design

Keymap: `keyboards/keychron/q4/ansi/keymaps/jongbinjung/`. Board: Keychron Q4 ANSI v2.

Supersedes section 1 ("Layer Lock placement") of
`2026-10-30-caps-word-layer-lock-design.md`. Everything else in that spec
(VI modal, Caps Word, idle timeout, the `RM_TOGG` guard) still holds.

## Goals

1. Move the Layer Lock key (`QK_LLCK`) off the space bar and onto the
   bottom-left corner key (Ctrl on both base layers) for every lockable layer
   except VI.
2. Make SYS_FN (Fn1+Fn2, bootloader on Fn3) impossible to lock.

## Before

`QK_LLCK` sat on the space position of MAC_FN, WIN_FN, SHR_FN, NUMPAD, FNPAD
and HHKB_FN. Consequences:

- Space could not be typed on a locked layer (it unlocked instead), which hurt
  most on a locked NUMPAD.
- VI was unreachable from those layers, since its activator is Space.
- SYS_FN's space was transparent and fell through to the `QK_LLCK` on the Fn
  layer underneath. `QK_LLCK` locks the highest active layer, so Fn1+Fn2+Space
  locked SYS_FN, even though the readme listed it as not lockable. Once
  locked, Fn3 stayed a live bootloader key and Space no longer unlocked it
  (no Fn layer left underneath); only Fn1+Fn2 again or the 60 s idle timeout
  cleared it.

## Design

### Placement

| Layer            | Corner key before | after     | Space before | after     |
|------------------|-------------------|-----------|--------------|-----------|
| MAC_FN, WIN_FN   | `_______`         | `QK_LLCK` | `QK_LLCK`    | `_______` |
| SHR_FN           | `_______`         | `QK_LLCK` | `QK_LLCK`    | `_______` |
| NUMPAD, FNPAD    | `_______`         | `QK_LLCK` | `QK_LLCK`    | `_______` |
| HHKB_FN          | `KC_LCTL`         | `QK_LLCK` | `QK_LLCK`    | `_______` |
| SYS_FN           | `_______`         | `KC_NO`   | `_______`    | `_______` |
| VI               | `KC_LCTL`         | unchanged | `_______`    | unchanged |

"Corner key" is the first key of the bottom row in `LAYOUT_ansi_61`
(`KC_LCTL` on MAC_BASE and WIN_BASE, LED index `I_LCTL`).

### Behaviour

- **Lock:** hold the layer key, tap the corner key, release. Tab and grave are
  layer-taps, so they must be held past the 200 ms tapping term; the Fn keys
  are `MO` and switch at once.
- **Unlock:** tap the corner key again. Fn1, Fn2 and Fn3 layers also unlock on
  a tap of their Fn key. NUMPAD and FNPAD unlock only via the corner key or
  the 60 s idle timeout.
- **Space on these layers** is transparent, so it is the base `LT(VI,KC_SPC)`:
  a tap types a space on a locked layer, a hold puts VI on top.
- **The corner key is not Ctrl** while one of these layers is active. This is
  a real loss only on HHKB_FN, which had an explicit `KC_LCTL` there. Esc/Ctrl
  and Enter/Ctrl are untouched.
- **VI is the exception.** Its corner key stays `KC_LCTL` and it still locks
  with Space+Esc and unlocks with i, a, o.
- **Missed lock:** if Tab or grave is released inside the tapping term, the
  layer key resolves as a tap and the corner key is a plain Ctrl tap. This is
  expected from QMK's default (lazy) layer-tap handling and is milder than the
  stray space the old placement produced. Confirmed on the device 2026-12-10.

### SYS_FN guard

SYS_FN's corner key is `KC_NO` rather than transparent, so a press there no
longer reaches the `QK_LLCK` on MAC_FN, WIN_FN or SHR_FN. There is no other
path to `QK_LLCK` while SYS_FN is the highest layer, so SYS_FN cannot be
locked. Locking the Fn layer first and then pressing the other Fn key still
gives a momentary SYS_FN, as before.

### Known edge

HHKB_FN is the only layer above VI in the layer order. With HHKB_FN held or
locked, holding Space turns VI on underneath it, where it is mostly hidden by
HHKB_FN's `KC_NO` keys. An Esc tap in that state locks VI, which shows once
HHKB_FN is released (space bar amber). Harmless; left as is. Seen on the
device 2026-12-10.

### Indicators

No code change. The lighting is derived from the keymap:

- The corner key lights amber (`QK_LLCK` is in the layer/lock colour group) on
  the six lockable layers, and Space goes dark there.
- SYS_FN's corner key stays dark (`KC_NO` is a pass-through).
- The locked-layer light is unchanged: the layer's activator key (Tab, grave,
  Fn1, Fn2, Fn3, or Space for VI) turns amber via `lock_leds[]`.

### Files

- `keymap.c`: bottom rows of the seven layers above; the Layer Lock convention
  comment; a comment on SYS_FN explaining the `KC_NO`.
- `config.h`: comment on `LAYER_LOCK_IDLE_TIMEOUT` only.
- `tools/check_indicators.py`: three new assertions:
  - lockable layers light `LCtl` amber and leave `Spc` dark;
  - VI leaves `LCtl` and `Spc` dark;
  - SYS_FN's corner entry is `KC_NO`.
- `readme.md`:
  - six layer diagrams move `LOCK` to the corner and blank the space bar;
  - SYS_FN's corner shows `x`;
  - headings say "corner Ctrl locks";
  - the Layer Lock, numpad and mouse-key sections are reworded.

## Verification

- `qmk compile` for `keychron/q4/ansi/v2` and `v1`: both build, no warnings
  (v2 48,144 bytes, v1 48,220 bytes, same as before the change).
- Checker passes, including the three new assertions.
- On device (user, flashed v2 and confirmed 2026-12-10):
  1. Hold Tab 300 ms, tap the corner key, release Tab: NUMPAD persists, Tab
     LED amber. Tap Space: types a space, NUMPAD stays. Tap the corner key:
     back to base.
  2. Hold Fn3, tap the corner key, release: HHKB_FN persists, Fn3 LED amber.
     Tap Fn3: unlocked.
  3. Hold Fn1 then Fn2, tap the corner key, release both: back on the base
     layer, nothing locked, Fn3 is not the bootloader.
  4. Hold Space, tap Esc: VI locks as before; the corner key is Ctrl.

## Context

Done on top of the same-day upstream sync: `master` fast-forwarded to
`upstream/master` at `261e936c14` and merged into `jb/q4` as `20838c7499`.
The only upstream change that reaches this board is `ec8a1b6549`, "Fix
ChibiOS control OUT buffer sizing" (`tmk_core/protocol/chibios/usb_main.c`).

## Out of scope

- Any change to VI's lock gesture or to the idle timeout.
- A dedicated lock key for SYS_FN.
- Reordering layers to put VI above HHKB_FN.
