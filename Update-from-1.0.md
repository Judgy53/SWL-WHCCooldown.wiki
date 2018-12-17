# Intro
Because I messed up config in the 1.0 version, I had to rename the whole project and some other things to make sure nothing would break later. So updating from this version require some extra steps (preferably before installing the new version). Those should be one time only unless I mess up again.

# Instructions
* Delete the old addon folder named WHC_Cooldown (notice the `_` that the new folder doesn't have)
* Remove old config data (not actually required and a bit advanced, but do it if you want to keep your game somewhat clean)
   * Open the following folder : `%LOCALAPPDATA%/Funcom/SWL/Prefs/ACCOUNT_NAME` (ACCOUNT_NAME being your login. If you have multiple accounts, you probably want to do this for all of them)
   * Delete the file `Prefs_2.bxml`. This will ensure the game tries to read our changes.
   * Open the file `PrefsVersion.txt`. Add 1 or 2 random number at the end of the file and save it. Example : `4475` could become `447521`. This will ensure the new config won't be erased by the one on Funcom's server.
   * Open the file `Prefs_2.xml` (without a b this time) and search for `WHCC_Cfg`. Delete the whole archive, it starts with `<Archive name="WHCC_Cfg">` and ends with `</Archive>`.
   * In that same file, search for `WHCC_Enabled`. Delete the line that contains that. Now, save the file.
* Finally, install the new version.

# Contact
Those instructions are not straight-forward, so if you have any trouble, PM me on discord Judgy#4057 or [open an issue](https://github.com/Judgy53/SWL-WHCCooldown/issues/new).