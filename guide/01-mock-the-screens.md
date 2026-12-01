# Mock the screens

**For:** settling what fits on the screen before any kernel exists.

To cover:

- The 2600's grid: 160 colour clocks across, a clock about 1.6 times as wide
  as a line is tall, and what a playfield pixel or a sprite costs.
- Drawing with the cartridge's own font and cells, so the mock cannot promise
  what the cartridge cannot draw.
- A mock is not kernel output. Say so on it.

Examples: Collateral's `tools/mock_screens.py`, Still Life's
`sims/duel_mock.py`.
