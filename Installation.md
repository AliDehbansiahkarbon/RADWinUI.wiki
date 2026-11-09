# Installation

RADWinUI ships as source code. RAD Studio builds everything on your machine, so there are no prebuilt binaries to trust or sign. The whole install takes a few minutes.

## Before you start

| You need | Why |
| --- | --- |
| RAD Studio 13 Florence with Delphi and the Win64 platform | compiles your apps and the IDE package |
| Windows App Runtime 2.6 (x64) | runs WinUI 3 apps on your PC |
| Windows 10 version 1809 or later, Windows 11 recommended | |

You do not need Python, .NET or Visual Studio.

> **Important:** start RAD Studio **without** administrator rights. WinUI 3 does not run elevated, so an app started from an elevated IDE does nothing.

## Step 0: get the source and the Windows App SDK files

Download a release ZIP and extract it to a new folder, or clone the repository.

**In a clone, run this once in the RADWinUI folder before you open anything in RAD Studio:**

```text
powershell -ExecutionPolicy Bypass -File scripts\Get-WindowsAppSDK.ps1
```

It downloads the Windows App SDK packages from nuget.org into `third_party\WindowsAppSDK`. A release ZIP already contains the one file the build needs, so you can skip this step there.

Add `-InstallRuntime` when the Windows App Runtime 2.6 is not installed on your PC yet:

```text
powershell -ExecutionPolicy Bypass -File scripts\Get-WindowsAppSDK.ps1 -InstallRuntime
```

Not sure whether the runtime is installed? Ask PowerShell (no administrator rights needed):

```text
Get-AppxPackage Microsoft.WindowsAppRuntime.2* | Select-Object Name, Version, Architecture
```

## Step 1: remove an older package

If an older RADWinUI package is installed, remove it first: Component > Install Packages, select it, Remove, then restart RAD Studio. A loaded `.bpl` cannot be overwritten.

## Step 2: open the project group of your IDE

File > Open Project, then in the RADWinUI folder pick the group that matches the IDE you run:

| IDE | Project group | Package it installs |
| --- | --- | --- |
| 64-bit IDE (`bin64\bds.exe`) | `RADWinUI.groupproj` | `RADWinUIWizard.bpl` |
| Classic 32-bit IDE (`bin\bds.exe`) | `RADWinUI32.groupproj` | `RADWinUIWizard32.bpl` |

Each group holds three projects, in build order:

1. **XamlCodeGen** makes `bin\XamlCodeGen.exe`, which turns each `.xaml` file into Pascal before every build.
2. **RADWinUIPreview** is the preview and designer host. It runs WinUI in its own process, so the IDE stays stable.
3. **RADWinUIWizard** (or **RADWinUIWizard32**) is the IDE package.

Each project has one platform, so there is nothing to switch.

## Step 3: Build All

Right-click the project group > **Build All**.

## Step 4: Install

Right-click the package (`RADWinUIWizard.bpl` or `RADWinUIWizard32.bpl`) > **Install**.

## Check the install

After the install you have:

- File > New > Other > Delphi Projects > **RADWinUI Application**
- File > New > Other > Delphi Files > **RADWinUI Window**, **RADWinUI Page** and **RADWinUI User Control**
- Tools > **RADWinUI Preview** and Tools > **RADWinUI Docked Preview**
- Nine RADWinUI categories in the Tool Palette when a `.xaml` file is in Design

Continue with [Your First App](Your-First-App).

## Command-line build

`scripts\Build-Wizard.ps1` builds both packages from a command line. It never installs or registers anything: install the package in the IDE as in step 4.

## Using a RADWinUI folder from another place

The package finds the RADWinUI folder from its own location. Projects outside the RADWinUI folder find it through the `RADWINUI_ROOT` environment variable. Set it in Windows, or in Tools > Options > IDE > Environment Variables.

Something went wrong? See [Troubleshooting](Troubleshooting).
