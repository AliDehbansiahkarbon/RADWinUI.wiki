# Updating RADWinUI

A loaded package cannot be overwritten, so remove the old one before you build the new one.

1. Close your RADWinUI projects.
2. Component > Install Packages, select the RADWinUI package, **Remove**.
3. Restart RAD Studio (without administrator rights).
4. Get the new version:
   - in a clone, `git pull`;
   - with a release ZIP, extract the new release to a new folder.
5. Run the Windows App SDK script again in the RADWinUI folder. It only downloads packages that are not there yet, so it is quick when nothing changed:

   ```text
   powershell -ExecutionPolicy Bypass -File scripts\Get-WindowsAppSDK.ps1
   ```

   RADWinUI now uses Windows App SDK 2.6.5, so apps need the Windows App Runtime 2.6. Add `-InstallRuntime` once to install it on your PC, and tell your users to install it too (see [Deployment](Deployment)).

6. Open the project group of your IDE (`RADWinUI.groupproj` or `RADWinUI32.groupproj`), **Build All**, then **Install** the package.

Read the [Changelog](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/CHANGELOG.md) to see what changed.

## Your existing projects

- A package update never rewrites your projects.
- The generated `<Window>.Xaml.pas` units are written again before every build, so they always match the new version.
- If you extracted the new release to another folder, point `RADWINUI_ROOT` to it, or open the project's build events and check the RADWinUI path.
- Projects made by 0.9.3-rc.3 or older run `py -3 ...xamlcodegen.py` before each build. Change that pre-build event in Project > Options > Building > Build Events to:

  ```text
  "<RADWinUI>\bin\XamlCodeGen.exe" "$(MSBuildProjectDirectory)"
  ```

- New window templates paint the window with the theme background. For an older project with a black transparent surface, add these two attributes to the root Grid of its XAML:

  ```xml
  <Grid RequestedTheme="Default"
        Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
  ```
