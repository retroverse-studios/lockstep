# How AI was used to make Lockstep

Some people in the Atari 2600 scene would rather not use guides or tools made with AI. This page is here so they can decide with the facts in front of them. It will be updated as the guide is written.

## Where the project is

Lockstep is a scaffold so far: the outline of a guide, a list of decisions, and a list of where each step already appears in other RetroVerse projects. No chapter is written yet. There is no code here, no ROM, no artwork and no web page.

## What generative AI models did

- Drafted the README and the outline of each of the five chapters in [`guide/`](guide/).
- Drafted the decision log ([`docs/decisions.md`](docs/decisions.md)).
- Surveyed the sibling projects and wrote the list of examples ([`docs/examples.md`](docs/examples.md)).

The projects the examples point at were also made with generative AI models. The method itself is a way of directing those models: a Python model of the game is the spec, and the lockstep test catches 6502 code that looks right and is not.

## What I did

I worked out the method while directing generative AI models to build Atari 2600 games. I decided that it should be a guide of its own, written down for other developers, and what is settled in the decision log. I review and approve what is published. I am a long-time watcher of the scene, not a 2600 expert.

## What comes next

The chapters will be written the same way: by generative AI models under my direction. If code is added, such as one shared 6507 model, it will be listed here when it exists.

## What AI did not make

The Atari 2600, and the emulators the guide names as the way to get pictures from a cartridge, which were written by people: [Stella](https://stella-emu.github.io/) and Gopher2600.

## How the work is checked

- Nothing here runs, so nothing here has been tested.
- The list of examples was a survey of the sibling projects on 2026-12-01. A file may have changed since, and the list says to check each one before quoting it.
- The tests the guide describes live in the projects it points at, and are checked there.
- Mistakes may remain. If you find one, please [open an issue](https://github.com/retroverse-studios/lockstep/issues) or send a pull request.

## The project history

Both commits so far carry a co-author line that names the model which helped. Treat the whole of Lockstep as made with AI help.
