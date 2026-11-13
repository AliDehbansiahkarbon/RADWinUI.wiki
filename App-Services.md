# App Services

What a desktop app needs besides its windows: message and input boxes, the Windows file and folder pickers, Windows notifications, and one running copy of the app that Windows starts for your files and links. Each one is a few lines of Pascal.

WinUI shows dialogs without blocking, so a result arrives in a callback instead of a function result. The callback always runs on the UI thread.

The [Quill](Samples#quill) sample uses all of them in a notes app, and AppServicesDemo has one button for each.

## Message and input boxes

New windows and pages already have `RADWinUI.Dialogs` in their uses clause, as VCL forms have `Vcl.Dialogs`. The names are the VCL's.

```delphi
ShowMessage('Saved.');
ShowMessageFmt('%d notes exported', [Count]);

MessageDlg('Delete the file?', mtConfirmation, mbYesNo,
  procedure(AResult: TModalResult)
  begin
    if AResult = mrYes then
      DeleteFile(FileName);
  end);

InputQuery('Rename', 'New name:', 'notes.txt',
  procedure(AOk: Boolean; const AValue: string)
  begin
    if AOk then
      RenameTo(AValue);
  end);

MessageDlg('The file was not found.', mtError, [mbOK]);   // no callback needed

InputBox('Rename', 'New name:', 'notes.txt',
  procedure(const AValue: string)   // notes.txt again when cancelled
  begin
    RenameTo(AValue);
  end);
```

- The dialogs do not block: the code after the call runs at once, the answer arrives in the callback.
- Up to three buttons. Esc gives the Cancel or No result.
- When several dialogs are asked for at once, they open one after the other.
- The dialog belongs to the window in use, and follows its light or dark theme.

## Open, save and folder pickers

```delphi
FOpenDialog := TWinUIOpenDialog.Create;
FOpenDialog.Filter := 'Text files (*.txt)|*.txt|All files (*.*)|*.*';
FOpenDialog.Execute(
  procedure(AOk: Boolean)
  begin
    if AOk then
      Memo.Text := TFile.ReadAllText(FOpenDialog.FileName);
  end);
```

- `TWinUIOpenDialog` (with `MultiSelect` and `Files`), `TWinUISaveDialog` (with `DefaultExt`, `FileName` and `OverwritePrompt`) and `TWinUIFolderDialog` (with `Folder`).
- Filters are written as in the VCL. Several filters give the user a file type list.
- Keep the dialog object in a field until its callback has run.

## Windows notifications

Add `RADWinUI.Notifications`.

```delphi
N := TWinUINotification.Create;
try
  N.Title := 'Reminder';
  N.Text := 'Team meeting in 10 minutes';
  N.Argument := 'meeting';
  N.AddTextBox('reply', 'Reply');
  N.AddButton('Snooze', 'snooze');
  N.Show;
finally
  N.Free;
end;
```

A click on the notification, on one of its buttons, or a reply typed into it comes back to the app in `TWinUIApp.OnActivated`, below. That also works when the app was closed: Windows starts it. Notifications work in apps with or without MSIX.

## One running app, files and links

Set these before `TWinUIApp.Run` in the `.dpr`:

```delphi
TWinUIApp.SingleInstance := True;
TWinUIApp.OnActivated := TMainWindow.Activated;
TWinUIApp.Run(TMainWindow);
```

```delphi
class procedure TMainWindow.Activated(Sender: TObject; const AActivation: TWinUIActivation);
begin
  case AActivation.Kind of
    TWinUIActivationKind.&File: OpenFiles(AActivation.Files);
    TWinUIActivationKind.Protocol: OpenLink(AActivation.Arguments);    // myapp://open/42
    TWinUIActivationKind.Notification: HandleClick(AActivation.Arguments, AActivation.Input('reply'));
  end;
end;
```

- `OnActivated` runs once after the main window shows, with how the app was started, and again for every later click on a notification or second start of the app.
- With `SingleInstance`, a second start hands its file or link to the running app, which comes to the front, and the second process ends without a window.
- `TWinUIApp.RegisterFileTypes(['.note'], 'My notes')` and `RegisterProtocol('myapp', 'My app')` make Windows start your app for those files and links. Call them from your setup or on first run, and the `Unregister` methods on uninstall.
- `TWinUIApp.LaunchActivation` tells how the app was started, already in the main window's constructor.

## Work from other threads

`TWinUIApp.Queue(Proc)` runs `Proc` on the UI thread after the current event, from any thread, like `TThread.Queue` in the VCL.

Full reference: [Framework API](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/FRAMEWORK-API.md#dialogs-and-pickers-radwinuidialogs).
