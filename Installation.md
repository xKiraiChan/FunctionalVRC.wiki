Installation requires 4 steps:
- Adding [FSharp.Core.dll](https://www.nuget.org/api/v2/package/FSharp.Core/4.7.2)
  - Place into `VRChat`
  - Use `lib/net45/FSharp.Core.dll`
- Adding FunctionalBypass
  - Place into `VRChat/Plugins`
  - This disables MelonLoader's tyrannical integrity checks.
    - The F# compiler creates symbols with `@` in the name and those are not whitelisted.
  - Alternatively, you can use a modified `bootstrap.dll` or [FreedomLoader](https://freedom.rinlovesyou.com/FreedomLoader.zip)
    - [See the benefits of FunctionalBypass over alternatives](https://github.com/xKiraiChan/FunctionalVRC/wiki/FunctionalBypass-Benefits).
- Adding FunctionalLoader
  - Place into `VRChat/Plugins`
  - This automatically loads `FunctionalLib`
  - If you use `--local-fvrc-lib` in your command line
    - It won't auto update
    - It will read from `VRChat/Dependencies`
    - You will suffer
- Adding FunctionalVRC
  - Place into `VRChat/Mods`

`FunctionalLoader` and `FunctionalVRC` will **not** be precompiled for you.

~~You have to clone the repository and build it yourself, or take your chances with malware and get it from someone else that compiled it~~

Precompiled binaries **may** be available on the matrix server, otherwise you need to read the line above
