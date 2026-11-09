# Troubleshooting

## Install and build

| Symptom | Fix |
| --- | --- |
| `RADWinUI : error RW1001 : Windows App SDK files are missing`, or a post-build `copy` error in RADWinUIPreview | Run `powershell -ExecutionPolicy Bypass -File scripts\Get-WindowsAppSDK.ps1` once in the RADWinUI folder, then Build All again. See [Installation](Installation#step-0-get-the-source-and-the-windows-app-sdk-files). |
| `RADWinUI : error RW1002 : RADWinUI was not found` | The project is outside the RADWinUI folder. Set `RADWINUI_ROOT` to the RADWinUI folder (in Windows, or in Tools > Options > IDE > Environment Variables), then build again. |
| `RADWinUI : error RW1003 : ...XamlCodeGen.exe is missing`, or `XamlCodeGen did not run` | Open the project group of your IDE and use Build All once. It makes `bin\XamlCodeGen.exe`. |
| The IDE offers no Install for the package | You opened the group of the other IDE. Use `RADWinUI.groupproj` in the 64-bit IDE and `RADWinUI32.groupproj` in the classic 32-bit IDE. |
| The package cannot be written when you build | An older package is still loaded. Remove it (Component > Install Packages), restart RAD Studio, then build. |
| No Tools > RADWinUI Preview, no RADWinUI categories in the Tool Palette | Build All the group of your IDE, install its package, then restart RAD Studio. |
| A build stops at a pre-build event that runs `py -3 ...xamlcodegen.py` | The project was made by 0.9.3-rc.3 or older. See [Updating RADWinUI](Updating-RADWinUI#your-existing-projects). |
| The build stops with a XAML error, a file and a line | That is a build-time check doing its job: a missing handler, a wrong binding path or an unknown converter. The message says what to fix. See [XAML and Data Binding](XAML-and-Data-Binding#checked-at-build-time). |
| `<Name> is not a user control of this project`, or `... has no property or event ...` | A `local:` element needs a `.xaml` file with `<UserControl x:Class="TName">` in the project folder, and every attribute must be one of its properties or events. See [Pages and User Controls](Pages-and-User-Controls#use-a-user-control). |
| An app with a NavigationView crashes when it closes | Fixed in the current version. Update RADWinUI and rebuild the app. |

## Running apps

| Symptom | Fix |
| --- | --- |
| Nothing happens when the app starts from the IDE | Start RAD Studio without administrator rights. WinUI 3 does not run elevated. |
| The app exits at start with a runtime error, or `EWinAppRuntimeError` | Install the Windows App Runtime 2.6 (x64), or deploy the app self-contained. |
| `Microsoft.WindowsAppRuntime.Bootstrap.dll was not found in: ...` | Build once (the post-build step copies it next to the exe), or set `RADWINUI_ROOT`. |
| The window is black or transparent instead of the theme colour | Give the root panel `RequestedTheme="Default"` and `Background="{ThemeResource ApplicationPageBackgroundThemeBrush}"`. |
| Mica or Acrylic shows a plain colour | Windows turns the blur off while the window is inactive, when Energy saver is on, or when Transparency effects is off in Settings > Personalization > Colors. An app cannot override it. `TWinUIWindow.SystemTransparency` tells you whether it is on. |
| An app closed unexpectedly | Look in `%LOCALAPPDATA%\RADWinUI\Crashes` for its report and minidump. |

## Logs

| Log | Where |
| --- | --- |
| IDE, designer, Object Inspector and code generation messages | `%TEMP%\RADWinUI\ide.log` |
| App crash reports and minidumps | `%LOCALAPPDATA%\RADWinUI\Crashes` |

## Reporting a problem

Open an [issue](https://github.com/AliDehbansiahkarbon/RADWinUI/issues) with:

- your RAD Studio version, the IDE you use (32-bit or 64-bit) and your Windows version;
- what you did, what you expected and what happened;
- the `.xaml` file and the window unit if it is about a window;
- `%TEMP%\RADWinUI\ide.log` for IDE problems, or the newest report in `%LOCALAPPDATA%\RADWinUI\Crashes` if an app closed unexpectedly.
