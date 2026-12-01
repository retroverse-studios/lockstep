# Tables from the model's data

**For:** one source of truth. The script that writes the cartridge's tables
reads the same data the model plays, so the two cannot drift.

To cover:

- Generated `.inc` files in `build/`, never edited by hand.
- Pictures drawn in Python at build time and packed for the kernel.

Examples: the lab kit's `tools/map_model.py`, Hands-on Algorithms Lab's
`tools/make_*.py`, Wake Diver's `tools/views.py`.
