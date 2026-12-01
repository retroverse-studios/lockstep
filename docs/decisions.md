# Decisions

## Settled

1. **The name is Lockstep.** The heart of the method is the cartridge and its
   model running side by side and agreeing after every move. (2026-12-01)

2. **A project of its own**, not a part of Cartwright, Cartographer or the lab
   kit. (2026-12-01)
   - Cartwright is for people who do not write code yet, and is written in
     TypeScript. It links to this guide from its Learn tab. Its own idea of
     playing a generated game for a few seconds headless before showing it
     (`cartwright/docs/IDEAS.md`) stays a Cartwright feature.
   - Cartographer plays a ROM with no model of it. Lockstep needs a model. The
     two meet in the middle and stay separate.
   - The lab kit's Testing section covers its own 3E cartridges and 96 by 80
     picture. Stella's Evolution, B3/S23 and The Deep Six use the method
     without the kit.

3. **Writing first, not a framework.** The models and simulations belong to
   each game and do not generalise. The guide explains the steps and points at
   real code in the sibling projects instead of toy examples. (2026-12-01)

4. **Public**, under retroverse-studios, like the games. (2026-12-01)

## Open

1. **One shared 6507.** `vcs.py` has been copied from Stella's Evolution to
   B3/S23 (`shared/tools/vcs.py`), The Deep Six (`shared/tools/vcs.py`) and
   the lab kit (`tools/vcs.py`), and the kit is copied into ten cartridges.
   Pulling the 6507 and a general driver into one package here would stop the
   copies drifting. Do it when a game outside the kit next needs it, not
   before.

2. **The picture checker.** Phosphor Deep's `tests/walk.py` calls
   `~/.claude/skills/atari-2600/scripts/check.mjs`, which exists on one
   machine only. The guide must name something another developer can get
   (Gopher2600, or Stella), or the checker must be published.

3. **Working with an AI.** The method suits an AI writing the 6502: the model
   is a spec that can be checked, and the lockstep test catches code that
   looks right and is not. How much of the guide says so, and where.

4. **Published as a page?** Possibly at a retroverse.studio address, linked
   from the hub's workbench as a method, not a tool.
