# FAQ

### Are these real WinUI 3 controls?

Yes. They are Microsoft's own WinUI 3 controls from the Windows App SDK, the same NavigationView, InfoBar, CalendarView, Mica and Acrylic that Windows 11 apps use. They are not VCL or FMX styles that look like WinUI.

### Do I need .NET, C#, Visual Studio or Python?

No. Everything is Delphi. The XAML code generator and the metadata generator are Delphi programs too.

### Which Delphi versions are supported?

RAD Studio 13 Florence, in both the 64-bit IDE and the classic 32-bit IDE.

### Can I build Win32 or ARM64 apps?

Not yet. Apps are Win64. The IDE package works in both IDEs, but the apps you build are 64-bit.

### Which Windows versions run my app?

Windows 10 version 1809 or later. Windows 11 is recommended, and some materials such as Mica only show on Windows 11.

### Why are there no prebuilt binaries?

RADWinUI ships as source. RAD Studio builds everything on your machine, so there is nothing unsigned to trust. See [Installation](Installation).

### Why must RAD Studio run without administrator rights?

WinUI 3 does not run elevated. An app started from an elevated IDE does not open.

### Does my app ship `.xaml` files?

No. The XAML is compiled into the exe.

### Can I edit `MainWindow.Xaml.pas`?

No. It is generated from the XAML before every build, so your changes would be lost. Put your code in `MainWindow.pas`.

### Can I use any WinUI control, or only the 69 in the Tool Palette?

Any of them. RADWinUI has a Pascal class for every WinUI runtime class (1102 of them). The palette holds the common ones. Type any other control in the Code view of the `.xaml` file.

### Can I write a window entirely in code, without XAML?

Yes. Create the controls with their `TWinUI` classes, owned by the window, and set the window's `Content`:

```delphi
Panel := TWinUIStackPanel.Create(Self);
Panel.Spacing := 12;
Panel.Padding := Thickness(32);
Button := TWinUIButton.Create(Self);
Button.Content := 'Greet';
Button.OnClick := GreetClick;
Panel.Children.Add(Button);
Content := Panel;
```

`LoadContent` also builds content from a XAML string at run time.

### Why does the designer run in another process?

So a problem inside WinUI can never take RAD Studio down. No WinUI code runs inside the IDE process.

### Does the designer change my XAML formatting?

No. Each designer action is one small edit of the XAML text: one attribute, or one element inserted, moved or deleted. Formatting, comments and attribute order elsewhere stay as they are, and Ctrl+Z undoes every edit.

### What does my end user need?

For a small app, Microsoft's free Windows App Runtime 2.6 (x64), installed once per PC. For a self-contained app, nothing. See [Deployment](Deployment).

### Is RADWinUI code-signed?

No. Sign your own apps with your certificate.

### Can I ship my app as an MSIX package?

RADWinUI builds apps that run from a folder and does not make MSIX packages. RADWinUI is MIT-licensed source without a signing certificate of its own, so packaging and signing belong to you as the app's author. Notifications, file types and links work without a package, see [App Services](App-Services).

### What license does RADWinUI use?

The MIT License. The Windows App SDK files that an app redistributes are covered by Microsoft's terms. See [Third-party notices](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/THIRD-PARTY-NOTICES.md).

### How can I help?

Report problems, send pull requests, improve the docs or write a sample. Please read [CONTRIBUTING.md](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/CONTRIBUTING.md) first.
