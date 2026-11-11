# Writing Pascal Code

RADWinUI apps use Delphi strings, Delphi objects and Delphi events. You never need raw COM code, although the raw WinRT layer stays available underneath.

## The program

```delphi
begin
  TWinUIApp.Run(TMainWindow);   // bootstrap, DPI awareness, create and show the window
end.
```

## Controls are typed fields

Every `x:Name` in the XAML is a field of your window, with the WinUI type in Delphi form:

```xml
<ColorPicker x:Name="ColorPicker1"/>
```

```delphi
// in TMainWindow methods
ColorPicker1.Color := Red;   // ColorPicker1: TWinUIColorPicker
```

The class names follow one pattern: `TWinUI` plus the WinUI name. `TWinUIButton`, `TWinUITextBox`, `TWinUINavigationView`, `TWinUIRoutedEventArgs`. There are 1102 of them, generated from Microsoft's metadata, and the class tree mirrors WinUI: `TWinUIButton` inherits `TWinUIContentControl`, `TWinUIControl`, `TWinUIFrameworkElement` and so on.

How WinUI types appear in Pascal:

| WinUI | Pascal |
| --- | --- |
| string | `string` |
| a control or other runtime class | its wrapper class (`TWinUIUIElement`) |
| `Object` (`Content`, `Header`, `Tag`) | `TWinValue` |
| a collection of elements (`Children`) | `TWinUIList<TWinUIUIElement>` |
| `Items` | `TWinUIValueList` |
| enums and structs | `TWinUI` aliases (`TWinUIOrientation`, `TWinUIThickness`) |
| numbers and Boolean | unchanged |

Colors are `TWinUIColor` records:

```delphi
var
  Red: TWinUIColor;
begin
  Red.A := 255;
  Red.R := 255;
  Red.G := 0;
  Red.B := 0;
  ColorPicker1.Color := Red;
end;
```

## Events

Each WinUI event gives you two ways to listen.

A VCL-style single handler, which the designer uses:

```delphi
Button.OnClick := ButtonClick;
```

Any number of anonymous methods:

```delphi
Id := Button.Click.Add(
  procedure(Sender: TObject; E: TWinUIRoutedEventArgs)
  begin
    StatusText.Text := 'Clicked';
  end);
Button.Click.Remove(Id);
```

An exception that escapes a handler goes to `TWinUIApp.OnException` (a message box by default) and the app keeps running.

## Windows

```delphi
TAboutWindow.Create.Show;
```

A `TWinUIWindow` has, among others:

| Member | Does |
| --- | --- |
| `Show`, `Center` | activates the window, centres it on its display |
| `Title`, `Width`, `Height`, `MinWidth`, `MinHeight` | as in XAML, sizes in effective pixels |
| `Backdrop` | None, Mica, MicaAlt or Acrylic |
| `Transparency` | False gives the root panel a solid theme colour instead of the backdrop |
| `SystemTransparency` | False while Windows has transparency off (Energy saver, or Transparency effects off) |
| `BindTransparencySwitch(Switch)` | turns a ToggleSwitch into a ready-made Transparency switch |
| `FindElement<T>('Name')` | finds an element by name |
| `LoadContent(Xaml)` | builds content from a XAML string at run time |
| `OnClosed` | runs after the window closes |

The application frees a window after it closes, like `caFree` in the VCL. Tool windows, modal windows with a result, window placement and title bars of your own are in [Windows and Title Bar](Windows-and-Title-Bar).

Every window shows the program's `MAINICON`, so set your icon in Project > Options > Application as usual.

## Pages, dialogs and notifications

Screens of one window are pages that a frame shows: `ContentFrame.Navigate(TProfilePage, Person)`. See [Pages and User Controls](Pages-and-User-Controls). Message boxes, file pickers, Windows notifications and the files and links Windows opens your app for are in [App Services](App-Services). From another thread, `TWinUIApp.Queue(Proc)` runs code on the UI thread.

## Lifetime

Wrappers follow VCL ownership:

- `TWinUIButton.Create(Window)` creates a control owned by the window. The owner frees what it owns.
- A window owns every wrapper created for its content and frees them when it is destroyed.
- Wrapping the same WinUI object twice gives the same wrapper, so `Sender = MyButton` works.
- Event args are freed after each event call. Do not keep them.

## Timers

`TWinUITimer` is a repeating UI-thread timer like the VCL `TTimer`: `Interval` in milliseconds, `Enabled` and `OnTimer`.

## Animations

The `RADWinUI.Motion` unit animates any element on the compositor thread, so animations stay smooth while your code works:

```delphi
TWinUIMotion.Enter(Card, 120);              // fade in and slide up after 120 ms
TWinUIMotion.Leave(Page);                   // fade out and slide away
TWinUIMotion.Reveal(ChartCanvas, 200, 900); // draw in from left to right
TWinUIMotion.Lift(Card, True);              // hover lift, False puts it back
TWinUIMotion.Pulse(Dot);                    // a short pop
```

Start size-dependent animations (`Reveal`, `Grow`, `Sweep`, `Lift`) once the element has a layout, for example from its `Loaded` handler. The Lucent sample uses all of them.

## Errors

A failing WinRT call raises `EWinRTError` with the HRESULT and Windows' error message. If the Windows App Runtime is missing, the app raises `EWinAppRuntimeError` at start. Catch it in the `.dpr` to show your own message or start the runtime installer.

Full reference: [Framework API](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/FRAMEWORK-API.md).
