# Changelog

## v2.3

**Switch-on / switch-off sequence**

* 8 steps, each with a relay of your choice. Tap a step and pick relay 1 to 8 in a small window; a relay used in another step changes place with it.
* Direction **1 → 8** or **8 → 1**, separately for switching on and off (default: on 1 → 8, off 8 → 1).
* Pause between relays from 0 to 3600 s (0.1 s steps), separately for on and off.
* A relay already in the wanted state is skipped without a pause. *All on*, *All off* and *Stop* stop a running sequence.
* Dashboard: **Sequence on**, **Sequence off**, **Stop** and the progress step by step.
* **Sequence schedule** with up to 8 periods: at the on time the sequence ON starts, at the off time the sequence OFF. The timeline shows it as lane *S*, and *Next event* includes it.
* IR remote: 13 buttons (*Sequence on* and *Sequence off* added).
* Home Assistant: *Sequence* switch, *Sequence progress* sensor, *Sequence stop*, *All on* and *All off* buttons.
  New topics `<base>/sequence/set` (`ON` / `OFF` / `STOP`), `<base>/sequence/state`, `<base>/sequence/progress`, `<base>/all/set`.
* Alexa: optional *Sequence* device ("Alexa, turn on Sequence" / "turn off Sequence"), with its own name.
* The schedule backup file also holds the sequence.
* All settings, learned IR buttons and the licence are kept when updating from an earlier version.
