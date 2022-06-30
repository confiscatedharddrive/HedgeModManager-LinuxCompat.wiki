WARNING: This does NOT support use of codes or code injections, likely a case of Sonic Origins using Denuvo Anti-Tamper. Only simple mods (music changes, asset flips, etc.) are supported for now.

## Instructions:
1. Grab the Sonic Origins mod loader from the releases page.
2. Extract HedgeModNoGUI_Origins to where your `SonicOrigins.exe` file is located. If using the Steam version, this should be under `common>SonicOrigins>build>main>projects>exec` in your `steamapps` folder.
3. Customize the cpkredir.ini and ModsDB.ini files to make sure your mods get loaded in (guide below).
4. Launch Sonic Origins through your game launcher (e.g. Steam or Epic).
5. Your mods should be working! If not, refer back to the guide below, or create an issue on the GitHub.

## Using CPKREDIR:
In the `cpkredir.ini` file you can customize a few options.

`Enabled=1` uses a boolean value (0 to disable, 1 to enable)

`ModsDbIni=""` tells `CPKREDIR` where your `ModsDB.ini` file is located. This should be in the `mods` folder placed in the same location as your `SonicOrigins.exe`

Everything else should be fine without changes in this file. Go to your `mods` folder and find the `ModsDB.ini` file.

In the `ModsDB.ini` file is where you'll point to which mods you'll want active in the game. Here are the basic know-hows:

Everything under `[Main]` will include active mods you'll want loaded in the game. The mods will get loaded in priority depending on what's on top, descending down. You can choose to change the hierarchy using the `ReverseLoadOrder` boolean (similar to the `Enabled` value in `cpkredir.ini`, `0` is disabled, `1` is enabled).

`ActiveMod` is how you will list each mod you want active in the game. The value starts from `0`, and ascends per `1` value with each added mod. 

Example:

`ActiveMod0="modexample1"`

`ActiveMod1="modexample2"`

`ActiveModCount=` will need to reflect the exact amount of mods you have loaded and defined under `ActiveMod`. Make sure it's correct. For this value, it start at `1`, not `0`. So for our example above, the value would be `2` (`ActiveModCount=2`). The `FavoriteModCount` value relates to the GUI so you can ignore that. Unsure if deleting the value breaks anything, so best to leave it alone.

Moving on, everything under `[Mods]` will list the exact directory of each mod's `mod.ini` file, which should be included with every mod you download for the game. You'll want to make sure the names used here in the list match the name used in `ActiveMod`. 

Example:

`ActiveMod0="examplemod1"`

`examplemod1="Z:\path\to\origins.exe\mods\ExampleMod\mod.ini"`

Because both the mod loader and the game rely on Wine, we'll want to emulate the path directories used by Wine, such as the example above. You should change the drive letter to match how it's configured in your Wine settings, so it points to the right files.

For this `[Mods]` section, feel free to include all mods in your mod folder. Since they only become active when called for in `[Main]`, it makes it easier to organize and enable/disable on the fly.

After you've saved your `.ini` files, your mods should be good to go! Just launch Sonic Origins from your launcher and it should all work proper.