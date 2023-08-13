# Intro
I introduce a codes overview related to new features in this version of the CD.<br>
The [Steam Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=2859078261) describing the contents is here.

# Game Settings
Generally, game settings are defined by the child classes of `CD_BasicSettings` and `CD_DynamicSettings`.<br>
I deleted some setting classes and object variables used in codes.<br>
* `BossDifficulty` is used in the function `SetMonsterDefaults` in `CD_Survival`
* `DisableBoss` is used in the function `WaveEnded` and `CloseTraderTimer` in `CD_Survival`
* 