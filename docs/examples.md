# Where each step already appears

A survey of the sibling projects on 2026-12-01. Paths are relative to each
project's repository under retroverse-studios. Check a file still says what
this list says before quoting it in the guide.

## 1. Mock the screens

| Project | File | What |
| --- | --- | --- |
| Collateral | `tools/mock_screens.py`, `tools/mock_layouts.py` | Concept screens on the 2600 grid: 160 colour clocks across, two TV lines a row, the lab kit's 3 by 5 font |
| Still Life | `sims/duel_mock.py` | One made-up moment of the two-player screen, with the cartridge's own cells and letters, to see whether two wells fit and still read |

## 2. The rules as a Python model

| Project | File | What |
| --- | --- | --- |
| Please Go On | `tools/engine.py` | The conversation engine, written before any 6502. The cartridge is held to it letter for letter |
| Phosphor Deep | `tools/rules.py`, `tools/gen.py` | A turn's rules, and the dungeon generator |
| Collateral | `model/` | The whole game's rules, which play complete games |
| Agar | `sims/moss_model.py`, `sims/mites_model.py` | The cultures' growth rules |
| Hands-on AI, Security and Algorithms labs | `sims/*_model.py` | One model a room |

## 3. Ask the model questions

| Project | File | The question |
| --- | --- | --- |
| Still Life | `sims/rules_experiment.py` | Which Life-like rules make a playable well? A careless player and a gardener try each |
| Many Worlds | `tools/sim.py` | Is each deck fair? A coin-flip player should usually lose, a careful one usually win |
| Collateral | `model/sim.py` | 10,000 games a captain: does the careful one always pay the loan, and is a game 30 to 45 turns? |
| Please Go On | `tools/solve.py` | Can every book be finished? Walks every state with the real chooser |
| Phosphor Deep | `tests/levels.py` (model half) | Can all 65,535 seeds be walked from the start to the stairs? |
| Stella's Evolution | `games/01-stella-was-alone/tools/check_levels.py` | Can every level be finished? Reads the level records and physics tables from the built ROM and replays the game's exact fixed-point physics |

## 4. Tables from the model's data

| Project | File | What |
| --- | --- | --- |
| Atari lab kit | `tools/map_model.py` | One Spec writes the map's tables for the 6507 and is the model its test drives |
| Hands-on Algorithms Lab | `tools/make_*.py` | Each room's tables from its model |
| Agar, Still Life, Hands-on AI Lab | `tools/make_tables.py` | The same, a script a cartridge |
| Wake Diver | `tools/views.py` | Draws every look of the first-person view at build time, 42 strips, and packs them for the cartridge |

## 5. The cartridge in lockstep with the model

| Project | File | What |
| --- | --- | --- |
| Atari lab kit | `tools/vcs.py` | A headless, cycle-exact 6507 with RAM, RIOT and the 3E cartridge. Logs every TIA write with its scanline and cycle; draws nothing |
| Atari lab kit | `tools/labtest.py` | Drives a cartridge with the joystick and reads its variables and picture by name |
| Atari lab kit | `tools/run_rom.py` | Frame by frame: frames that are not 262 lines, stray reads and writes, the longest each routine took |
| Atari lab kit | `tools/harness.py` | Calls one routine at a time, for arithmetic away from a cartridge |
| Please Go On | `tests/cartlab.py`, `tests/test_cart.py` | Says sentences to the cartridge and to the model and compares the replies |
| Phosphor Deep | `tests/levels.py` | Reads each level's seed from the cartridge, makes the level in the model, compares every tile |
| B3/S23 | `shared/tools/gates.py`, `games/*/tools/check_*.py` | Gates a build must pass, and Life and the picture checked against a model |
| The Deep Six | `shared/tools/gates.py` | The same gates for its six cartridges |

## Also worth a chapter

- **Pictures for manuals and sites from the cartridge itself**: `tools/shots.py`
  in Please Go On, Many Worlds, Still Life and Phosphor Deep.
- **Two flicker frames laid over each other**, as the eye sees them: the lab
  kit's `tools/look.py`.
- **Things that have bitten already**: the last section of the lab kit's
  `KIT.md`.
