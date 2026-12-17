# Lockstep

How to build an Atari 2600 game with a Python model beside it. Mock the
screens, write the rules in Python, ask the model questions with computer
players, and then test the cartridge against the model, move by move, until
the two agree.

Every RetroVerse 2600 game from Stella's Evolution on was made this way. This
repository writes the method down, with real examples from those games, so
other developers can use it.

**Status, 2026-12-01:** a scaffold. The outline of the guide, its decisions,
and a list of where each step already appears in the sibling projects. No
chapter is written yet.

## The method in five steps

1. **Mock the screens.** Draw them at the 2600's real proportions before any
   kernel exists, to settle what fits.
2. **Write the rules as a Python model.** Use whole numbers the 6507 can
   match. The model is the spec you can run.
3. **Ask the model questions.** Computer players, solvers and simulations
   answer design questions: is it fair, can it be finished, how long is a
   game.
4. **Make the cartridge's tables from the model's data**, so the two cannot
   drift apart.
5. **Run the cartridge in lockstep with the model.** Drive the ROM in a
   cycle-exact 6507, play the model to the same point, and compare memory and
   picture exactly. Check that every frame is 262 lines on the way.

## Read

| File | What |
| --- | --- |
| `guide/` | The guide, a chapter a step. Outlines only so far |
| `docs/examples.md` | Where each step appears in the sibling projects |
| `docs/decisions.md` | What is settled and what is open. Start here |

## Related

- [Atari lab kit](https://github.com/retroverse-studios/atari-lab-kit): the
  cartridge framework and the cycle-exact 6507 most of the examples use.
- [Cartwright](https://github.com/michael-borck/cartwright): make a game with
  no code, or with batari Basic or assembly.
- [Cartographer](https://cartographer.retroverse.studio/): a tool that plays a
  ROM by itself, with no model of it, and searches for a way through.
- [RetroVerse 2600](https://2600.retroverse.studio/): the games and the tools.

## How it is made

Michael Borck worked out the method while directing generative AI models to build Atari 2600 games, and the models wrote most of the code and the text here under his direction. He reviews and approves what is published. [`AI-USE.md`](AI-USE.md) has the full account.

## Licence

The code is MIT ([LICENSE](LICENSE)). The writing is CC BY-NC-SA 4.0
([LICENSE-DOCS](LICENSE-DOCS)).

Atari and Atari 2600 are trademarks of their owner. This is a hobby project
with no connection to Atari.
