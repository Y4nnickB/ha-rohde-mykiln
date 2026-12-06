## What's new in 0.7.1

Bug fix release.

### Fixed
- While the kiln cooled down at the end of a program, *Phase* kept showing **Heating up**, *Heating up* stayed on and *Cooling down* stayed off. In that situation myKiln reports the status "Afkoelen bij maximale snelheid" ("Cooling at maximum speed") but does not set its own cooling flag. A firing status that says the kiln is cooling (Dutch, English, German or French) now also counts as cooling down.

### Upgrading
Update through HACS and restart Home Assistant. No reconfiguration is needed. During a firing that is already cooling, the entities switch to *Cooling down* at the next update.

**Full changelog:** see `CHANGELOG.md`.
