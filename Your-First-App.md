# Your First App

This page takes you from File > New to a running WinUI 3 window with a button, an event handler and a data binding. It assumes RADWinUI is [installed](Installation).

## 1. Create the project

File > New > Other > Delphi Projects > **RADWinUI Application**. Give it a name and a parent folder. The dialog checks the name as you type and remembers the last folder.

You get:

| File | What it is |
| --- | --- |
| `MainWindow.xaml` | the window: XAML you edit, visually or as text |
| `MainWindow.pas` | `TMainWindow`, your code: event handlers and logic |
| `MainWindow.Xaml.pas` | `TMainWindowBase`, generated from the XAML before each build. Do not edit it |
| `MainViewModel.pas` | `TMainViewModel`, the data the XAML binds to |
| `<Name>.dpr`, `<Name>.dproj` | a Win64 project. Its pre-build step runs XamlCodeGen, its post-build step copies the bootstrap DLL next to the exe |

## 2. Run it

Press **F9**. A WinUI window opens with a counter. Click Increment and it shows "Count: 1".

The window follows the Windows light or dark theme, because the template does not force one.

## 3. Add a control

`MainWindow.xaml` opens in **Design**. F12 switches between Design and Code.

1. Find the **RADWinUI Standard** category in the Tool Palette.
2. Drag a **TWinUIButton** onto the window. It gets a unique name such as `Button1`.
3. In the Object Inspector, set its `Content` to `Say hello`.
4. Drag a **TWinUITextBlock** next to it. It becomes `TextBlock1`.

![The designer with the Tool Palette, Object Inspector and Structure view](images/ide-gallery-palette-light.png)

## 4. Handle an event

Double-click the button in Design. RADWinUI adds the handler to `MainWindow.pas` and takes you there:

```delphi
procedure TMainWindow.Button1Click(Sender: TObject; E: TWinUIRoutedEventArgs);
begin
  TextBlock1.Text := 'Hello from Delphi!';
end;
```

Every `x:Name` in the XAML is a typed field of your window, so `TextBlock1` is a `TWinUITextBlock`. A published method named `<x:Name><Event>` is wired automatically.

## 5. Bind data

The template already binds the counter to the view model:

```xml
<Window ... DataContextType="TMainViewModel">
    <TextBlock Text="{Binding Count, Converter={StaticResource Format}, ConverterParameter='Count: %s'}"/>
```

```delphi
procedure TMainViewModel.SetCount(AValue: Integer);
begin
  FCount := AValue;
  Changed('Count');   // updates every binding of Count
end;
```

The build checks every binding path. Misspell `Count` in the XAML and the build stops with the file, the line and the reason. See [XAML and Data Binding](XAML-and-Data-Binding).

## 6. Add another window

File > New > Other > Delphi Files > **RADWinUI Window**. Give it a unit name, for example `AboutWindow`. Open it from code:

```delphi
TAboutWindow.Create.Show;
```

A window can also be shown modally, with a result, see [Windows and Title Bar](Windows-and-Title-Bar). An app with several screens in one window uses pages instead: File > New > Other > Delphi Files > **RADWinUI Page**. Controls you use on several screens are made with **RADWinUI User Control**. See [Pages and User Controls](Pages-and-User-Controls).

## 7. Ship it

When the app is ready, see [Deployment](Deployment).

## Next steps

- [Designer and Tool Palette](Designer-and-Tool-Palette)
- [Writing Pascal Code](Writing-Pascal-Code)
- [Pages and User Controls](Pages-and-User-Controls) and [App Services](App-Services)
- [Samples](Samples) for complete apps to learn from
