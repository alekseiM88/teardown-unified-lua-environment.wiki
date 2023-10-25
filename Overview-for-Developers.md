## This page will give you the rundown on most of what the Unified Lua Environment does, as well as some ideas on how to convert an existing mod to use the Unified Lua Environment, rather than Teardown's default system.


### File Structure
Rather than using the filename `main.lua` to refer to the main script file of a mod, ULE uses the filename `ule_main.lua`.
Similarly the filename `ule_options.lua` is used instead of `options.lua`.

**For a mod to detected by the ULE and to show up in the ULE mod menu, it _needs_ to have `ule_main.lua` in its root directory.**

***
### Overridden Functions
These are the default functions of Teardown's modding API that have been overridden by the ULE and as such behave differently.
Most of these now require the Lua context to be passed as the first argument, usually this will be whatever is assigned to _G.



`SetValue()` has been reimplemented and now requires the context as its first argument.
It can also now take a function as an optional last argument, this will be called when SetValue's lerp is finished.  
`SetValue(context, variable, value, [transition], [duration], [callback])`


All the registry getters and setters have been overridden, now all having an optional first argument for the Lua context.
This is so `savegame.mod` is automatically detoured like in regular mods, meaning refactoring code only requires adding the new first argument, rather than a bunch of manual string concatenation

These changes also apply to `ListKeys()`, `ClearKey()`, and `HasKey()` too.

If the `context` argument is not provided then all the registry functions behave like their unoverridden counterparts.

***
### New Functions
All new functions in the ULE are prefixed with "ULE_" and have the rest of their names in pascal case.  


`ULE_Lerp(a, b, t)`  
Function for linear interpolation, I needed it so I could reimplement `SetValue()` but you can use it too if you want.


`ULE_IncludeLua(context, path)`  
`#include` doesn't work at all in ULE, it silently destroys everything, so this function is its replacement.  
The `path` argument is the same as what you would usually give `#include`.


`ULE_FindModNameByULEName(ulename)`  
A mod in ULE can define a variable called `ULE_name` in its respective 'global' table. This function searches through
the active mods' global tables and, if a global table has a `ULE_name` variable that matches the supplied string, returns the searched for
mod's actual name, basically its key in the `ULE_mods` table. You should probably avoid trying to access `ULE_mods` directly.


`ULE_FindModByULEName(ulename)`  
Like the above but instead of returning the mod's regular name, it returns the mod's respective global table.


`ULE_FindMod(name)`  
Basically just indexes into the `ULE_mods` table using `name` and returns what is at that index, nil if there isn't anything at that index.


`ULE_DestroyMod(name)`  
`name` is used to index into `ULE_mods`. Calls `ULE_OnDestroy()` function on mod at `name` and then nils out that mod's index.  
Leaving it to hopefully be garbage collected, although if something else is still referencing it then it won't be.  
This is a problem, I should really try to fix it at some point.


`ULE_InitModListAndDestroySource(context, paths)`  
By far the most interesting addition. With this you can effectively have mutliple disparite mods as single 'real' mod.  
`paths` is a table where the keys are the names of the mods you're starting, and the values are the Lua file paths relative to the `ule_main.lua` file. Each file pointed to by `paths` is treated like its own `ule_main.lua` file and lives as its own mod.  
The filenames in `paths` should not have any non-alphanumeric characters, as the filenames will be used to create their savegame registry keys


There are a few other new functions defined by the ULE, but you probably shouldn't call them yourself.

***
### New Callbacks
The ULE adds a few new callbacks that you can use in your mods.
For a callback function to work in your mod, simply define a function with
the name of the callback you want to use at the top level of your mod, much like how
you'd do it with the built-in callbacks.

`ULE_LateInit()`  
ULE calls this on every mod after every mod's `init()` function has been called.

`ULE_OnDestroy()`  
ULE calls this on a mod right before it is niled out of `ULE_mods` by the `ULE_DestroyMod()` function.

***
### Special Variables Available to ULE-Based Mods
These are variables that are created by the ULE and are available in a mod's global table.

`ULE_modKey`
This is this mod's key in the `ULE_mods` table.  
Remember that the preferred way to simply index into `ULE_mods` is with `ULE_FindMod(name)`

`ULE_modRegistryKey`  
This string is used in the overridden versions of all of the registry functions to detour `savegame.mod` when it is used.

`ULE_modPath`  
This is the absolute path to this mod's root directory, prefixed with "RAW:" and ending in a forward slash.  
You'll want to use this string in place of "MOD/" in functions that use the MOD/LEVEL/RAW: notation. Keep in mind that
functions that use this notation style assume "MOD/" if nothing is specified, so you'll always need to prefix your relative paths with `ULE_modPath` for them to work in ULE.

`ULE_rawPath`  
This is just the absolute path to this mod's root directory, with nothing else added to it.  
You probably don't most use for this, it is mainly here to make deserialization work better.