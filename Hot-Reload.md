# Hot Reload

Change your XAML while the app runs, and see the result at once. No rebuild, no restart, and the app keeps its data.

## Try it

1. Run your app in **Debug** with F9.
2. Open a `.xaml` file of the project and change something: a text, a colour, a margin, a new control.
3. Half a second later the running app shows it. A small bar at the top of its window says *Hot reload: Reloaded MainWindow.xaml*.

It works the same in the code editor, in the Design view, and with both side by side.

## What you keep

- Your view model and everything bound to it: `{Binding}` values, lists, counts.
- The window's size and position.
- Your Pascal fields and state. The `x:Name` fields point to the new elements, and your event handlers keep working.

The text typed into an unbound TextBox, or a scroll position, starts again.

## When it says "Rebuild needed"

Delphi can't change compiled code in a running app. When your edit needs code the app doesn't have yet, the app keeps what it shows and the bar tells you why:

- you removed an `x:Name` element your code uses, or changed its type;
- you added or moved an event handler (`Click="..."`);
- you changed Pascal code.

Build and run again (F9), and carry on editing.

A mistake in the XAML, such as an unknown control, keeps the last good screen and shows the error in the bar. While debugging it also appears in the IDE's Event Log.

## Settings

Tools > Options > Third Party > **RADWinUI** > Hot reload:

- **While typing** (default): half a second after you stop typing.
- **When a .xaml file is saved**: each time you save.
- **Off**.

## Good to know

- Only Debug builds listen for the IDE. A Release build has no hot reload code.
- The IDE sends a file only to apps built from that project's folder.
- `<Window>` settings (Title, Width, Backdrop...) apply the next time the app starts.
- On a VCL form, a [TWinUIHost](WinUI-inside-VCL-Forms) with a `XamlFile` reloads too.
- More detail: [docs/HOT-RELOAD.md](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/HOT-RELOAD.md).
