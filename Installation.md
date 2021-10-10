Installation requires 3 steps:
- Adding [FSharp.Core.dll](https://www.nuget.org/api/v2/package/FSharp.Core/4.7.2)
  - Place into `VRChat`
  - Use `lib/net45/FSharp.Core.dll`
- Adding FunctionalLoader
  - Place into `VRChat/Plugins`
  - This disables MelonLoader's tyrannical integrity checks.
    - The F# compiler creates symbols with `@` in the name and those are not whitelisted.
  - Alternatively, you can use a modified `bootstrap.dll` or [FreedomLoader](https://freedom.rinlovesyou.com/FreedomLoader.zip)
- Adding FunctionalVRC
  - Place into `VRChat/Mods`

`FunctionalLoader` and `FunctionalVRC` will **not** be precompiled for you.

You have to clone the repository and build it yourself, or take your chances with malware and get it from someone else that compiled it
