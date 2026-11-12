# Windows and Title Bar

A RADWinUI app opens as many windows as it needs, the way a VCL app opens forms: tool windows, modal dialogs, a mini player that stays on top. Each window can remember where the user left it, and can have a title bar of its own with a search box or a back button.

The [Tempo](Samples#tempo) sample does all of this.

## Open another window

File > New > Other > Delphi Files > **RADWinUI Window** adds a window to the project. Show it from code:

```delphi
TAboutWindow.Create.Show;
```

A window closes with `Close`, its close button or Alt+F4. Before it goes, two events run, as in the VCL:

```delphi
procedure TEditorWindow.WindowCloseQuery(Sender: TObject; var CanClose: Boolean);
begin
  CanClose := not Dirty;     // keep the window open
end;

procedure TQueueWindow.WindowClose(Sender: TObject; var Action: TWinUICloseAction);
begin
  Action := TWinUICloseAction.Hide;   // only hide it, Show brings it back
end;
```

Assign them in the constructor: `OnCloseQuery := WindowCloseQuery` and `OnClose := WindowClose`. Without `OnClose`, a closed window is freed.

## Tool windows

Set `OwnerWindow` before `Show`. The window then stays above its owner, is minimized with it and closes with it:

```delphi
Queue := TQueueWindow.Create;
Queue.OwnerWindow := Self;
Queue.Show;
```

## Modal windows

`ShowModal` disables the owner until the window closes, centres it on the owner, and hands the result to a callback. The call returns at once, so the rest of the app keeps running:

```delphi
Dialog := TAddStationWindow.Create;
Dialog.OwnerWindow := Self;
Dialog.ShowModal(
  procedure(AResult: TModalResult)
  begin
    if AResult = mrOk then
      AddStation(Dialog.StationName);
  end);
```

In the dialog, a button sets `ModalResult := mrOk`. That closes the window, as in the VCL. Closing it any other way gives `mrCancel`.

## When the app ends

By default the app ends when its main window closes, and the other windows close with it. Set `TWinUIApp.ShutdownMode := TWinUIShutdownMode.LastWindow` to keep it running until its last window has closed. `TWinUIApp.Windows` lists the open windows.

## Size, position and state

| Set | To |
| --- | --- |
| `Left`, `Top`, `Width`, `Height` | place and size the window, in effective pixels |
| `MinWidth`, `MinHeight`, `MaxWidth`, `MaxHeight` | limit the size the user can drag it to |
| `WindowState` | `Normal`, `Minimized`, `Maximized`, `FullScreen` or `CompactOverlay`, a small window that stays above everything |
| `Resizable`, `Minimizable`, `Maximizable`, `AlwaysOnTop` | change the frame and its buttons |
| `CenterOnOwner` | centre the window on its owner |
| `SetIcon('app.ico')` | change its icon in the title bar, the taskbar and Alt+Tab |

Most of these also work as `<Window>` attributes in XAML, for example `WindowState="CompactOverlay"` or `WindowStartupLocation="CenterOwner"`. Select the window in Design and the Object Inspector lists them, with their values in a list and the window's named elements for `TitleBar`.

## Remember where the window was

```delphi
constructor TMainWindow.Create;
begin
  inherited;
  RestorePlacement;    // position, size and maximized, from the last run
  OnClose := WindowClose;
end;

procedure TMainWindow.WindowClose(Sender: TObject; var Action: TWinUICloseAction);
begin
  SavePlacement;
end;
```

The placement goes to `HKEY_CURRENT_USER\Software\<your exe>\Placement`. To keep it somewhere else, such as an INI file, read and set the `Placement` text yourself. A window whose display is gone opens on the nearest one.

## A title bar of your own

Name an element in `TitleBar` on the window. The content then goes up into the title bar area, and the element is where the user drags the window. WinUI's `TitleBar` control is made for this: a title, a subtitle, an icon, a back button and room for a search box.

```xml
<Window ... TitleBar="AppTitleBar">
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
        </Grid.RowDefinitions>
        <TitleBar x:Name="AppTitleBar" Title="Tempo" Subtitle="Radio"
                  IsBackButtonVisible="True" BackRequested="TitleBarBackRequested">
            <TitleBar.Content>
                <AutoSuggestBox PlaceholderText="Search" Width="320"/>
            </TitleBar.Content>
        </TitleBar>
        ...
    </Grid>
</Window>
```

The control keeps its back button and search box clickable, and the caption buttons follow the light or dark theme.

In the Design view and the preview, the TitleBar is a look-alike: its icon, title, subtitle and back button, with its content in place. The search box can be selected and edited there like any other element. The real control only runs in the app.

A title bar made of your own elements drags the window from every point of it. Keep its interactive parts clickable with `SetTitleBarPassthrough([SearchBox, MenuButton])`.

Full reference: [Framework API](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/FRAMEWORK-API.md#several-windows) and [XAML rules](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/XAML.md#a-window-file).
