FunctionalBypass can disable and re-enable code integrity checks arbitrarily.

- All mods in the `VRChat/Mods` folder will be loaded *without* integrity checks.
- All mods in the `VRChat/SafeMods` folder will be loaded *with* integrity checks.

In theory, mods that have integrity checks, such as all of [kn](https://github.com/knah/)[ah](https://en.wikipedia.org/wiki/Fascist_(insult))'s mods, should load. 
- I am unable to test this theory, because FunctionalVRC is currently based on the open beta (1137).

(This is a benefit over a patched `Bootstrap.dll` or [FreedomLoader](https://freedom.rinlovesyou.com/) because you don't have to rewrite mods over and over to remove the checks)