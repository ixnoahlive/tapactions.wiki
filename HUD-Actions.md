This will list all actions related to the Minecraft HUD, such as the Scoreboard and Bossbar!

Currently, all HUD actions are within the `tap:` namespace!

## `bossbar`
* name
  * The text to display on the bossbar
* health
  * The health of the bossbar
  * Defaults to 100.
* max_health
  * The max health of the bossbar
  * Defaults to 100.
* duration
  * The time in seconds before the bossbar is hidden
  * Defaults to a very long time
* no-clear
  * Specify any text in this parameter (e.g. `noclear=true`) to only update the bossbar.
  * Defaults to disabled