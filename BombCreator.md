Twitch Plays command reference

All commands are entered as `!bombcreator <command> <parameters>`.
* `artwork` - Changes the artwork displayed on the back side of bomb creator.
* `time <days:><hours:><minutes:><seconds>` - Sets bomb time. Note, if !timemode is on, this setting is ignored.
* `modules <module count>` - Sets the number of modules present on the bomb.
* `strikes <strike count>` - Sets the number of strikes present on the bomb.
* `veto <vanilla module name>` - Sets/Removes the veto on that specific vanilla module.
* `seed <vanilla rule modifier seed>` - Sets the Vanilla rule modifier seed.  (Twitch plays Admin or higher required)
* `static mode` / `finite mode` / `infinite mode` - Sets the Factory mode.  If `strikes` or `time` is present on the command, that respective variable will apply globally to ALL bombs in finite mode / infinite mode.
* `needy <needy count>` - Sets the number of needy modes. (Twitch plays mod or higher required to set needy count above 5.)
* `mods <mod percentage>` / `vanilla <vanilla percentage>` - Sets the percentage of mods or vanilla modules that will be present.
* `pacing on` / `pacing off` - Enables/Disables pacing events.
* `front face` / `all faces` - Determines if modules spawn only on front face, or on ALL faces.
* `bombs <bomb count>` - Sets the number of bombs present.  Note. If factory mode is infinite mode, this setting is ignored.
* `duplicates` / `no duplicates` - Enables/Disables duplicates mode.
* `hold` - Holds the bomb creator.
* `drop` - Drops the bomb creator.
* `flip` - Flips the bomb creator.
* `help` - What you are reading right now. :)
