# Localization

A RADWinUI app can speak several languages, the standard WinUI way and without an MSIX package: its texts live in `.resw` files, XAML picks them up through `x:Uid`, and the build turns them into `resources.pri` next to the exe. Right-to-left languages such as Persian and Arabic lay the whole window out from the right.

The [Quill](Samples#quill) sample is in English, German and Persian.

## Add a language

File > New > Other > Delphi Files > **RADWinUI Resource File** asks for a language (`en-US`, `de-DE`, `fa-IR`) and adds `Strings\<language>\Resources.resw` to the project. The first one should be `en-US`, the default language. Every language you add later starts as a copy of it, ready to translate.

A `.resw` file is a list of keys and values. RAD Studio opens it as XML:

```xml
<data name="Greeting.Text" xml:space="preserve"><value>Hello</value></data>
<data name="SaveButton.Content" xml:space="preserve"><value>Save</value></data>
<data name="SavedFormat" xml:space="preserve"><value>Saved %s.</value></data>
```

## Texts in XAML

Give an element an `x:Uid`. The keys `Uid.Property` set its properties:

```xml
<TextBlock x:Uid="Greeting"/>       <!-- Greeting.Text -->
<Button x:Uid="SaveButton"/>        <!-- SaveButton.Content -->
<TextBox x:Uid="NameBox"/>          <!-- NameBox.PlaceholderText, NameBox.Header -->
```

Attached properties use their namespace, for example `SaveButton.[using:Microsoft.UI.Xaml.Automation]AutomationProperties.Name` for screen readers and `SaveButton.[using:Microsoft.UI.Xaml.Controls]ToolTipService.ToolTip` for the tooltip.

The designer and the live preview show the `en-US` texts. When you build, RADWinUI warns about an `x:Uid` that has no key yet (RW2001) and about a key that no `x:Uid` uses any more (RW2002).

## Texts in code

```delphi
uses RADWinUI.Resources;

Status.Text := Format(TWinUIResources.GetString('SavedFormat'), [FileName]);
Hint := TWinUIResources.GetString('MaybeMissing', 'Default text');
```

`GetString` returns the text in the current language. If that language does not have the key, it returns the `en-US` text, and if `en-US` does not have it either, the default you pass.

The buttons and titles of `MessageDlg`, `ShowMessage` and `InputQuery` translate too: add the keys `RADWinUI_OK`, `RADWinUI_Cancel`, `RADWinUI_Yes`, `RADWinUI_No`, `RADWinUI_Warning`, `RADWinUI_Error`, `RADWinUI_Information`, `RADWinUI_Confirm` (and `RADWinUI_Abort`, `RADWinUI_Retry`, `RADWinUI_Ignore`, `RADWinUI_All`, `RADWinUI_NoToAll`, `RADWinUI_YesToAll`, `RADWinUI_Help`, `RADWinUI_Close`) to your files.

## Pick the language

By default the app uses the language of Windows. To let the user choose, save the choice somewhere and set it before `Run`:

```delphi
begin
  TWinUIApp.Language := SavedLanguage;   // 'de-DE', 'fa-IR', or '' for the Windows language
  TWinUIApp.Run(TMainWindow);
end.
```

You can also set `TWinUIApp.Language` while the app runs. `GetString` follows at once, and windows and pages created from then on show the new language. A window that is already open keeps its texts until its XAML loads again, which is why Quill offers to start again after a new pick.

## Right to left

For Persian, Arabic, Hebrew and Urdu, `TWinUIApp.RightToLeft` is `True` and every window lays out its content from the right: lists, toolbars, the title bar's content and the dialogs. Windows keeps the minimize, maximize and close buttons on the right, so a title bar of your own should leave room for them there (`AppWindow.TitleBar.RightInset`), as Quill does.

## Build and ship

The post-build step builds `resources.pri` with `makepri.exe`, which `scripts\Get-WindowsAppSDK.ps1` downloads with the Windows SDK build tools (an installed Windows SDK works too). If neither is found, the build warns (RW1004) and the app shows the texts written in its XAML.

Ship `resources.pri` next to the exe. `scripts\Deploy-App.ps1` copies it for you, and for a self-contained app it builds one `resources.pri` that holds your texts and WinUI's own.
