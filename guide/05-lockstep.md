# The cartridge in lockstep

**For:** proof that the 6502 does what the model does, exactly.

To cover:

- A headless, cycle-exact 6507 (the lab kit's `tools/vcs.py`): what it models,
  and that it draws nothing.
- Driving the ROM with the joystick as a player would, and reading its
  variables by name from the symbol file.
- Bringing the model to the same point and comparing memory and picture after
  every move.
- The checks every build owes: 262 lines a frame, no stray reads or writes,
  the stack clear, each routine inside its time.
- Pictures: the 6507 model draws nothing, so pictures need Gopher2600 or
  Stella. See open question 2 in `../docs/decisions.md`.

Examples: the lab kit's `tools/labtest.py` and `tools/run_rom.py`, Please Go
On's `tests/cartlab.py`, Phosphor Deep's `tests/levels.py`, B3/S23's
`shared/tools/gates.py`.
