# Samples

Open `samples\RADWinUISamples.groupproj`, Build All, and run any of them. Each sample also builds alone from its `.dproj`, or from a command line:

```text
.\scripts\Build.ps1 -Project samples\Gallery\Gallery.dpr -Config Release
```

## Showcase apps

### Gallery

![RADWinUI Gallery, light theme](images/app-gallery-light.png)

30 controls in seven guided demos, search, Light and Dark themes, Mica and Acrylic, the XAML and Pascal source of each demo, and live Pascal binding. Start here to see what WinUI offers. [More](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/samples-Gallery.md)

### Luma

<img src="images/app-luma.png" alt="Luma, an Acrylic desktop companion" width="300" />

An Acrylic desktop companion with a live clock, battery and memory readings, a 25-minute focus timer and the native calendar. It follows the Windows accent colour. [More](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/samples-Luma.md)

### Lucent

![Lucent, an app publishing studio](images/app-lucent.png)

An app publishing studio in frosted glass over drifting ribbons: eight animated pages, live simulated data, a drag-and-drop release board, charts with a hover tooltip and a hero move to each app's page. It uses every `RADWinUI.Motion` animation. [More](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/samples-Lucent.md)

### Haven

![Haven, a savings dashboard](images/app-haven.png)

A bento-style savings dashboard that follows the Windows theme and accent colour, with a weekly chart, a countdown dial, a calendar and a goals checklist, all bound to a Delphi view model. Start it with `-light` or `-dark` to pick a theme. [More](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/samples-Haven.md)

### Tab Bars

![Tab Bars, the six animated tab bars](https://github.com/AliDehbansiahkarbon/RADWinUI/raw/master/docs/images/app-tabbars.png)

One window with all six animated tab bars of the Tool Palette, each on a card of its own, with live accent colours, speed and labels, and a tour that taps through them all. [More](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/samples-TabBars.md)

### Action Buttons

![Action Buttons, the six animated buttons](https://github.com/AliDehbansiahkarbon/RADWinUI/raw/master/docs/images/app-actionbuttons.png)

The six animated buttons of the Tool Palette on one see-through page: hold to confirm, a paper plane, a confetti burst, copy feedback, a shine sweep and slide to confirm, with accent colours and a Play all wave. [More](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/samples-ActionButtons.md)

### Data Controls

![Data Controls, customers and orders](https://github.com/AliDehbansiahkarbon/RADWinUI/raw/master/docs/images/app-datacontrols.png)

Customers and their orders in a FireDAC data module, shown and edited with the data-aware controls of the Tool Palette: a grid with a navigator, a form for the current customer, the orders as a master/detail grid and every customer as a tile. [More](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/samples-DataControls.md)

### Quill

A notes app that uses the app services where a real app would: open, save and folder pickers, "Save changes?" and rename dialogs, reminders as Windows notifications you can answer, and one running Quill that Windows starts for `.qnote` files and `quill://` links. It speaks English, German and Persian, right to left. See [App Services](App-Services) and [Localization](Localization). [More](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/samples-Quill.md)

### Crew

A team directory in a NavigationView, built from pages: the person handed to the profile page as a parameter, a People page that keeps its search, a profile that asks before it is left with unsaved changes, and a person card user control used three times. See [Pages and User Controls](Pages-and-User-Controls). [More](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/samples-Crew.md)

### Tempo

A radio player with several windows: WinUI's TitleBar with a search box and a back button, a Queue tool window, a modal Add station window that returns a result, a compact overlay mini player, full screen, and a main window that opens where you left it. See [Windows and Title Bar](Windows-and-Title-Bar). [More](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/samples-Tempo.md)

### Customers_VCL

A classic VCL screen, list, toolbar and status bar, whose details panel is WinUI in a `TWinUIHost`, bound two-way to the selected customer. It shows how to modernize a VCL application one panel at a time ([WinUI inside VCL Forms](WinUI-inside-VCL-Forms), [More](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/samples-Customers_VCL.md)).

## Small samples

Each one shows one topic:

| Sample | Shows |
| --- | --- |
| Counter | a button, an event handler and a counter: the smallest app |
| Greeter | a text box, a button and a greeting, with a Mica Transparency switch |
| ListDemo | a ListView whose items are added from code |
| Contacts | a `TWinUIBindableList<T>` with an item template, and design-time sample rows that differ from the real data |
| Profile | a view model with two-way binding and converters |
| AppServicesDemo | one button for each dialog, picker, notification and activation service, with a log of every result ([More](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/samples-AppServicesDemo.md)) |

## Made with RADWinUI

Apps that people build with RADWinUI live in the [community folder](https://github.com/AliDehbansiahkarbon/RADWinUI/tree/master/community) of the repository, as source with screenshots. Build them with `community\Community.groupproj`. Made something yourself? The [rules for sharing an app](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/community/README.md) explain how to send it in.

### Notch

![Notch opened at the top of the screen](https://github.com/AliDehbansiahkarbon/RADWinUI/raw/master/community/Notch/screenshots/panel.png)

By Ali Dehbansiahkarbon. A desk companion that hangs from an edge of the screen as a black pill with the time. Rest the pointer on it or press Ctrl+Alt+N (or a shortcut you pick in its settings), and it opens into a panel of widgets you pick and arrange: your apps, live Claude Code and Codex activity with usage limits, remote desktops, the calendar, links, notes, the music playing on the PC and a focus timer. It can be see-through and turns upright on the left and right edges. [More](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/community/Notch/README.md)

## Copying a sample out of the repository

A sample outside the RADWinUI folder finds RADWinUI through the `RADWINUI_ROOT` environment variable. Set it in Windows, or in Tools > Options > IDE > Environment Variables.
