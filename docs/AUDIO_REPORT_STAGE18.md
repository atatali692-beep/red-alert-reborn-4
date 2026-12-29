# RED ALERT REBORN — Stage 18 Audio Audit & Asset Report

**Date:** `2026-12-29`  
**Project Version:** `0.18.0-stage18`  
**Catalog:** `RED_ALERT_REBORN/data/audio/audio_catalog.json`  
**Bus Layout:** `RED_ALERT_REBORN/default_bus_layout.tres` (`Master`, `Music`, `SFX` w/ `AudioEffectLimiter`, `Voice`)  
**Generator Script:** `RED_ALERT_REBORN/tools/generate_audio_assets.py` (Python DSP + `ffmpeg` `libvorbis`)  
**Stage 18 Status:** **IN DEVELOPMENT / PARTIAL** — **13/13 SFX OGGs + 3/3 Music Stem OGGs present and verified**, **11/11 EVA voice cues honestly flagged `missing_tts_required`**. **Stage 19 NOT started.**

---

## 1. Summary & Android Budget Check

| Category | Required | Present (Real OGG) | Missing | Total Size |
| :--- | :---: | :---: | :---: | :---: |
| **SFX (`sfx/`)** | 13 | **13** | 0 | `95.8 KB` (`0.094 MB`) |
| **Music Stems (`music/`)** | 3 | **3** | 0 | `470.3 KB` (`0.459 MB`) |
| **EVA Voice Announcements (`eva/`)** | 11 | 0 | **11** | `0 KB` (captions & priority queue active) |
| **Total** | **27** | **16** | **11** | **`566.1 KB` (`0.553 MB`)** |

- **Target Android OGG Budget:** `12.0 MB`
- **Actual Usage:** `0.553 MB` (**`4.6%`** of budget; **`~11.45 MB`** headroom left for the 11 future EVA voice recordings and additional audio polish).
- **Audio Quality & Integrity Checks:** All 16 `.ogg` files passed `OggS` magic-byte check, `ffprobe` Vorbis stream verification, `ffmpeg volumedetect` non-silence/non-clipping check, and `validate_assets.py` SHA-256 verification. Zero Red Alert copyrighted audio was copied; zero silent or dummy placeholder files were created.

---

## 2. Present SFX Assets (13 / 13)

**Source:** Original procedural DSP synthesis via `RED_ALERT_REBORN/tools/generate_audio_assets.py` + `ffmpeg` (`libvorbis -q:a 3`).  
**License:** `Original Project Work — CC-BY-4.0 / Project Owner Owned` (safe for commercial use).

| Key | Path (`res://`) | Duration | Size | Codec / SR / Ch | Mean / Max dB | SHA-256 (prefix) | Status |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `ui_click` | `res://assets/audio/sfx/ui_click.ogg` | `0.08s` | `4.0 KB` | `vorbis / 44100 Hz / 1ch` | `-22.1 / -2.9 dB` | `984aa23e4506` | `present_original_synthesized` |
| `ui_order` | `res://assets/audio/sfx/ui_order.ogg` | `0.16s` | `4.1 KB` | `vorbis / 44100 Hz / 1ch` | `-11.8 / -2.2 dB` | `c54bb8d144a4` | `present_original_synthesized` |
| `ui_error` | `res://assets/audio/sfx/ui_error.ogg` | `0.24s` | `5.7 KB` | `vorbis / 44100 Hz / 1ch` | `-16.2 / -2.9 dB` | `ad9a3604262d` | `present_original_synthesized` |
| `cannon_fire` | `res://assets/audio/sfx/cannon_fire.ogg` | `0.48s` | `7.4 KB` | `vorbis / 44100 Hz / 1ch` | `-17.6 / -0.6 dB` | `7388254755d3` | `present_original_synthesized` |
| `mg_burst` | `res://assets/audio/sfx/mg_burst.ogg` | `0.36s` | `6.6 KB` | `vorbis / 44100 Hz / 1ch` | `-18.5 / -1.3 dB` | `d04b84fc3e5f` | `present_original_synthesized` |
| `missile_launch` | `res://assets/audio/sfx/missile_launch.ogg` | `0.65s` | `8.9 KB` | `vorbis / 44100 Hz / 1ch` | `-16.2 / -1.3 dB` | `afaee46bbc25` | `present_original_synthesized` |
| `arc_zap` | `res://assets/audio/sfx/arc_zap.ogg` | `0.42s` | `7.1 KB` | `vorbis / 44100 Hz / 1ch` | `-14.0 / -1.3 dB` | `d9628fb41005` | `present_original_synthesized` |
| `explosion_inf` | `res://assets/audio/sfx/explosion_inf.ogg` | `0.35s` | `6.4 KB` | `vorbis / 44100 Hz / 1ch` | `-12.3 / -0.5 dB` | `c8017f13fecf` | `present_original_synthesized` |
| `explosion_veh` | `res://assets/audio/sfx/explosion_veh.ogg` | `0.85s` | `10.4 KB` | `vorbis / 44100 Hz / 1ch` | `-10.8 / 0.0 dB` | `ef488bc1856b` | `present_original_synthesized` |
| `explosion_bld` | `res://assets/audio/sfx/explosion_bld.ogg` | `1.35s` | `14.7 KB` | `vorbis / 44100 Hz / 1ch` | `-10.4 / 0.0 dB` | `b9d030eac108` | `present_original_synthesized` |
| `crush_inf` | `res://assets/audio/sfx/crush_inf.ogg` | `0.28s` | `5.9 KB` | `vorbis / 44100 Hz / 1ch` | `-15.9 / -2.1 dB` | `fd6bf64954a2` | `present_original_synthesized` |
| `build_deploy` | `res://assets/audio/sfx/build_deploy.ogg` | `0.72s` | `8.7 KB` | `vorbis / 44100 Hz / 1ch` | `-14.2 / -1.2 dB` | `335de9a279ee` | `present_original_synthesized` |
| `repair_tick` | `res://assets/audio/sfx/repair_tick.ogg` | `0.28s` | `5.9 KB` | `vorbis / 44100 Hz / 1ch` | `-20.7 / -2.4 dB` | `e9357ee18207` | `present_original_synthesized` |

---

## 3. Present Music Stem Assets (3 / 3)

**Source:** Original loopable procedural compositions via `RED_ALERT_REBORN/tools/generate_audio_assets.py` + `ffmpeg` (`libvorbis -q:a 2`).  
**License:** `Original Project Work — CC-BY-4.0 / Project Owner Owned` (safe for commercial use).

| Key | Title | Path (`res://`) | Duration | Size | Codec / SR / Ch | Mean / Max dB | SHA-256 (prefix) | Status |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `menu` | Command Briefing | `res://assets/audio/music/menu.ogg` | `18.00s` | `46.0 KB` | `vorbis / 32000 Hz / 2ch` | `-13.2 / -2.1 dB` | `c267a467097c` | `present_original_synthesized` |
| `ambient` | Frontier Watch | `res://assets/audio/music/ambient.ogg` | `19.20s` | `275.3 KB` | `vorbis / 32000 Hz / 2ch` | `-16.3 / -2.0 dB` | `8aa4155aa73d` | `present_original_synthesized` |
| `combat` | Steel Horizon | `res://assets/audio/music/combat.ogg` | `16.00s` | `149.0 KB` | `vorbis / 32000 Hz / 2ch` | `-17.0 / -1.2 dB` | `e368b0e36127` | `present_original_synthesized` |

---

## 4. Missing EVA Voice Assets (11 / 11)

**Status:** `missing_tts_required`  
**Reason:** No offline TTS engine (`espeak`, `espeak-ng`, `pico2wave`, `flite`, `festival`, `spd-say`, `piper`, `mimic`, `gtts`, `pyttsx3`, `edge_tts`) and no recorded human voice bank exist inside this container environment. Per Stage 18 rules, **no fake beeps, silence, or placeholder OGG files** were created. The priority queue, cooldown limiter, and on-screen EVA caption/toast system remain fully operational.

| Key | Caption | Priority | Expected Path (`res://`) | Status |
| :--- | :--- | :---: | :--- | :--- |
| `unit_ready` | `Unit ready.` | 2 | `res://assets/audio/eva/unit_ready.ogg` | `missing_tts_required` |
| `building_ready` | `Construction complete.` | 3 | `res://assets/audio/eva/building_ready.ogg` | `missing_tts_required` |
| `building_placed` | `Structure deployed.` | 2 | `res://assets/audio/eva/building_placed.ogg` | `missing_tts_required` |
| `building_captured` | `Structure captured!` | 4 | `res://assets/audio/eva/building_captured.ogg` | `missing_tts_required` |
| `base_under_attack` | `Warning: base under attack!` | 5 | `res://assets/audio/eva/base_under_attack.ogg` | `missing_tts_required` |
| `low_power` | `Warning: low power.` | 4 | `res://assets/audio/eva/low_power.ogg` | `missing_tts_required` |
| `insufficient_funds` | `Insufficient funds.` | 2 | `res://assets/audio/eva/insufficient_funds.ogg` | `missing_tts_required` |
| `harvester_under_attack` | `Harvester under attack!` | 4 | `res://assets/audio/eva/harvester_under_attack.ogg` | `missing_tts_required` |
| `superweapon_detected` | `Warning: superweapon detected!` | 6 | `res://assets/audio/eva/superweapon_detected.ogg` | `missing_tts_required` |
| `victory` | `Mission accomplished.` | 6 | `res://assets/audio/eva/victory.ogg` | `missing_tts_required` |
| `defeat` | `Mission failed.` | 6 | `res://assets/audio/eva/defeat.ogg` | `missing_tts_required` |

### How to Complete the 11 EVA Voice Files Later
1. Record original voice talent or generate commercially licensed TTS WAVs for the 11 captions above.
2. Encode as mono Ogg Vorbis (`44100 Hz` or `22050 Hz`, `-q:a 3`, ~10–30 KB per clip) into `RED_ALERT_REBORN/assets/audio/eva/<key>.ogg`.
3. Update each entry in `RED_ALERT_REBORN/data/audio/audio_catalog.json` (`path`, `status`, `license`), register SHA-256 hashes in `RED_ALERT_REBORN/assets/assets_manifest.json`, and run `validate_assets.py`. `AudioManager.load_catalog()` will automatically load all 11 streams with zero code changes.

---

## 5. Reference Audit & Test Verification

- **Production Reference Audit (`res://` across `.gd`, `.tscn`, `.tres`, `.json`):** **0 broken paths** and **0 unknown production audio keys**.
- **Test Note:** `RED_ALERT_REBORN/tests/run_stage11_tests.gd` intentionally invokes `audio.play_sfx("boom", 0.5)` as a synthetic key to exercise the cooldown fallback (left unchanged to preserve Stage 11 tests).
- **Gameplay Hooks Verified (`scripts/core/main.gd`):** `explosion_inf`, `explosion_veh`, `explosion_bld`, `crush_inf`, `build_deploy`, plus EVA events `base_under_attack`, `building_captured`, `building_placed`, `building_ready`, `unit_ready`.
- **Verification Scope:**
  - **Static / Container-Verified:** `validate_assets.py` (28 assets, SHA-256), `ffprobe` & `ffmpeg volumedetect` on all 16 OGG files, Python logic simulation of `AudioManager` (rate-limiting, simultaneous distinct SFX, priority EVA order `superweapon_detected` → `base_under_attack` → `unit_ready`, voice cap `12`, volume clamping).
  - **Pending External Godot 4.8 Runtime:** Executing `tests/run_stage18_tests.gd` inside Godot 4.8, `gdlint`, real speaker/headset playback mix tuning, and physical Android audio latency testing (Godot 4.8 / `gdlint` / Android SDK are unavailable in this container).
