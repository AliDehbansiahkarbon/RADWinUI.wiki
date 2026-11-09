# Deployment

A RADWinUI app is an ordinary Win64 exe. It needs no .NET, no Delphi runtime packages, no registration and no administrator rights. The XAML is compiled into the exe.

You choose between two ways to ship it:

| | Small app | Self-contained app |
| --- | --- | --- |
| What you ship | `<App>.exe` and `Microsoft.WindowsAppRuntime.Bootstrap.dll`, about 1 MB | the exe with the Windows App Runtime in its folder, about 55 MB |
| What the user installs | Microsoft's free Windows App Runtime 2.6 (x64), once per PC, like the VC++ runtime or WebView2 | nothing: copy the folder and run |
| Runtime updates | Windows keeps the installed runtime up to date | only when you ship a new build |
| Choose it when | your users can install a prerequisite, or your setup installs it for them | you want no prerequisite, offline installs or a portable folder |

## Small app, the usual Delphi way

No script is needed.

1. **Build.** Choose the **Release** configuration and the **Windows 64-bit** platform, then Project > Build. The exe is in `Win64\Release`.
2. **Collect the files** in a new folder:
   - `<App>.exe`;
   - `Microsoft.WindowsAppRuntime.Bootstrap.dll`. Projects made with File > New copy it next to the exe on every build. Otherwise take it from `third_party\WindowsAppSDK\2.6.5\Microsoft.WindowsAppSDK.Foundation\runtimes\win-x64\native\` in the RADWinUI folder;
   - the images and data files your own code loads.
3. **Add Microsoft's license** for the bootstrap DLL (`license.txt` from the same `Microsoft.WindowsAppSDK.Foundation` folder, for example as `Microsoft.WindowsAppSDK.LICENSE.txt`).
4. **Sign the exe** with your code-signing certificate:

   ```text
   signtool sign /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 /f MyCertificate.pfx /p <password> <App>.exe
   ```

   Do not re-sign the bootstrap DLL: Microsoft has signed it.
5. **Ship** the folder as a ZIP or in your setup (Inno Setup, InstallAware, MSI and so on).
6. **Tell your users** to install the Windows App Runtime 2.6 (x64) from Microsoft's [Windows App SDK downloads](https://learn.microsoft.com/windows/apps/windows-app-sdk/downloads) page. Your setup may run Microsoft's unmodified `WindowsAppRuntimeInstall-x64.exe` for them.

To test, copy the folder to a PC without RAD Studio and start the exe.

## With the script

`scripts\Deploy-App.ps1` does the same steps, writes a `README.txt` and the license notices, and then checks the result by running it from a folder outside the repository:

```text
.\scripts\Deploy-App.ps1 -Project <path>\MyApp.dpr                  # small app
.\scripts\Deploy-App.ps1 -Project <path>\MyApp.dpr -SelfContained   # self-contained app
```

The output goes to `build\deploy\MyApp`. Useful options:

| Option | Does |
| --- | --- |
| `-Out <folder>` | writes to another folder (new, empty, or an earlier output of the script) |
| `-Verify $false` | skips the test run |
| `-Dcc64 <path>` | uses a specific `dcc64.exe` |

Sign the exe **after** the script: the self-contained build embeds a manifest, which changes the exe.

## Self-contained apps

A self-contained folder holds about 210 runtime files next to the exe, plus a manifest embedded in the exe. Building that layout by hand is not practical, so use `-SelfContained`.

Keep in mind:

- each app carries its own runtime copy, and Windows does not update it;
- push notifications and other features that need the runtime's Singleton package do not work self-contained, as in Microsoft's own self-contained mode.

## When the runtime is missing

A small app stops at start with `EWinAppRuntimeError`. Catch it in the `.dpr` to show your own message or start the runtime installer.

## Not covered yet

- ARM64 builds.
- MSIX packages. RADWinUI apps ship as a folder, packaging and signing them is up to you as the app's author.

Licensing details: [Deployment reference](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/DEPLOYMENT.md#licenses).
