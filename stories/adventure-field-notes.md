# Adventure field notes

These notes are the compact source material for the Slow Clock compendium.

## Volatco B at J7 polyForth Bring-up

Fox, Owl, Hedgehog, and Squirrel establish a repeatable Volatco B polyForth session. Their trail markers are the J7 connector path, correct cable orientation, signal sanity checks, a `921600` connection, and a stable `ok` prompt.

## Owl at J8

Owl makes a robust development loop from an uncertain serial session. The trail runs through J8 IDE serial, manual reset through J4, and a dependable flash/load/debug cycle.

## Jezek and the Quiet Trail

Hedgehog, Rabbit, and Owl make a low-duty-cycle sensing loop. The system wakes on useful events, crosses wake/sleep boundaries safely, and records signals while keeping idle draw low.

## Hedgehog Night Watch

Hedgehog, Rabbit, Owl, and Squirrel test long-duration recovery behavior. The field note follows J5 mode selection, a watchdog pulse source on J7, health beacons, and automatic recovery from a forced hang.
