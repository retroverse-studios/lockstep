# The rules as a Python model

**For:** a spec that runs. The game is played and checked before any 6502
exists.

To cover:

- Whole numbers only, in the ranges the 6507 will hold. No floats.
- The same random number generator as the cartridge, so a seed means the same
  game in both.
- A model small enough to read beside the assembly.

Examples: Please Go On's `tools/engine.py`, Phosphor Deep's `tools/rules.py`
and `tools/gen.py`, Collateral's `model/`.
