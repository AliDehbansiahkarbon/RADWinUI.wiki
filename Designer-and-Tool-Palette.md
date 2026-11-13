# Designer and Tool Palette

`.xaml` files open in a **Design** view next to **Code**. F12 switches between them. Design shows the real WinUI rendering, hosted in its own process, so a WinUI problem never takes RAD Studio down.

The XAML text is always the single source of truth. The designer only edits that text in small, undoable changes, so the editor's undo, a diff and version control see every change.

![The designer with the Tool Palette, Object Inspector and Structure view, light theme](images/ide-gallery-light.png)

## What you can do in Design

| Do | Get |
| --- | --- |
| Click an element | a selection box, and the Object Inspector lists its properties and events |
| Change a property in the Object Inspector | one attribute changes in the XAML (Ctrl+Z undoes it) |
| Double-click an element | creates or opens its default event handler (`Click` for buttons, `ColorChanged` for a color picker, the change event for text, selection and value controls) |
| Events tab: double-click or `...` | jumps to the handler in the `.pas`, or adds it |
| Drag from the Tool Palette, or double-click an entry | inserts the control |
| Drag the selected element | in a Grid or Canvas it moves freely, in a StackPanel it reorders at the blue line. With several selected, dragging one moves them all |
| Ctrl+click | adds an element to the selection, or takes it out |
| Ctrl+drag | a marquee: the elements of that panel it touches join the selection |
| Ctrl+A | selects every element of the current panel (or of the window's content) |
| Delete | removes the selected elements |
| Ctrl+C, Ctrl+X, Ctrl+V | copy, cut and paste, of every selected element |
| Ctrl+Arrow | moves the selected elements of a Grid or Canvas by 1 pixel (with Shift by 8) |
| Ctrl+Z, Ctrl+Y or Ctrl+Shift+Z | undo and redo |
| F9, Ctrl+F9 | Run and Compile the active project, as usual |

The Window and its required root content cannot be deleted.

## Tool Palette

When a `.xaml` file is in Design, the Tool Palette shows 69 WinUI controls in nine RADWinUI categories, plus RADWinUI's own controls in a tenth, Overlay. They are named like VCL components (`TWinUIButton`), while the XAML keeps the WinUI name (`<Button/>`).

<p align="center">
  <img src="images/tool-palette-light.png" alt="RADWinUI controls in the Tool Palette, light theme" width="230" />
  &nbsp;&nbsp;
  <img src="images/tool-palette-dark.png" alt="RADWinUI categories in the Tool Palette, dark theme" width="200" />
</p>

| Category | Controls |
| --- | --- |
| RADWinUI Standard | Button, TextBlock, TextBox, CheckBox, RadioButton, ComboBox, ListBox, ToggleSwitch, Slider, ProgressBar, Image, HyperlinkButton |
| RADWinUI Layout | Grid, StackPanel, Canvas, Border, ScrollViewer, RelativePanel, Viewbox, SplitView, Expander |
| RADWinUI Input | PasswordBox, NumberBox, AutoSuggestBox, RichEditBox, RadioButtons, ToggleButton, RepeatButton, DropDownButton, SplitButton, ToggleSplitButton, RatingControl, ColorPicker |
| RADWinUI Date and Time | CalendarDatePicker, DatePicker, TimePicker, CalendarView |
| RADWinUI Collections | ListView, GridView, TreeView, FlipView, ItemsView, PipsPager |
| RADWinUI Navigation | NavigationView, TabView, BreadcrumbBar, SelectorBar, CommandBar, MenuBar, AppBarButton, AppBarToggleButton, AppBarSeparator, Pivot |
| RADWinUI Text and Media | RichTextBlock, PersonPicture, FontIcon, SymbolIcon, MediaPlayerElement, WebView2, AnimatedVisualPlayer |
| RADWinUI Status | ProgressRing, InfoBar, InfoBadge |
| RADWinUI Shapes | Rectangle, Ellipse, Line, Polygon, Polyline, Path |
| RADWinUI Overlay | NotchPanel, GlowTile, HotKey, MediaSession |

Where a control lands:

- in a **StackPanel**, at the position you drop it;
- in a **Grid**, in the cell under the pointer, placed with a Left/Top `Margin`;
- in a **Canvas**, at `Canvas.Left` and `Canvas.Top`.

New windows from the wizard have a Grid root. Inserted controls get unique names such as `Button1` and `ColorPicker1`.

Every WinUI control works in XAML, not only the 69 in the palette. Type any other control in the Code view.

The Overlay controls are written in Delphi and live in the `rw:` XAML namespace (`<rw:NotchPanel/>`). Dropping one adds `xmlns:rw="using:RADWinUI.Controls"` to the window. They are made for overlay windows such as a notch or a widget, see [Controls written in Delphi](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/CUSTOM-CONTROLS.md).

## Object Inspector

Delphi's own Object Inspector shows the WinUI properties of the selected element on the **Properties** tab and its events on the **Events** tab. Boolean and enum properties get drop-down lists.

- The **Name** is the field name in your window class.
- The control selector at the top selects the Window or any other visual control. The selection follows in Design and in the Structure view.
- Typing a method name on the Events tab assigns it. Clearing it removes the explicit assignment from the XAML.

### Align

Direct children of a **Grid** have an **Align** property, like VCL controls:

| Value | Layout |
| --- | --- |
| `alNone` | free positioning with Left/Top alignment |
| `alTop`, `alBottom` | full-width strips |
| `alLeft`, `alRight` | vertical strips between the top and bottom strips |
| `alClient` | fills the remaining centre |

Example: set a sidebar's Width to 240 and Align to `alRight`, then set the editor's Align to `alClient`. The sidebar keeps its width and the editor fills the rest as the window resizes. Align writes normal WinUI Grid rows and columns, so the running app uses the native layout.

## Structure view

<img src="images/structure-view-dark.png" alt="The window's control tree with icons in the Structure view" width="240" />

The Structure view shows the Window and its control tree with the same icons as the Tool Palette. Click a node to select the control, double-click it to open its default event. Delete, undo and redo work while the Structure view has the focus.

## AI in the XAML editor

Set up an AI plugin in RAD Studio's AI options first: Claude, OpenAI, Gemini or Ollama, with your own key or local model. Kai's completion does not cover XAML files and cannot be called by other packages, so RADWinUI uses the IDE's AI engine.

- **Suggestions while typing.** Start an element in the Code view of a `.xaml` file, such as `<Butt`, and pause: the rest of the line shows as dimmed text after the cursor. Press **Tab** to insert it, **Esc** to dismiss it, or keep typing: matching characters keep the rest of the suggestion. Empty lines and finished elements get none; right-click and choose Complete XAML with AI there.
- **Settings.** Tools > Options > Third Party > **RADWinUI** turns the suggestions on or off and sets their pause (250 ms by default). Changes are saved at once.
- **Create XAML with AI.** Press **Ctrl+Alt+Space**, or right-click and choose it, and describe the UI in the bar that opens over the IDE, for example "a login form with email, password, remember me and a sign-in button". The XAML goes in at the cursor, indented, as one edit that **Ctrl+Z** takes out. Esc closes the bar, Up recalls earlier prompts, and Enter on an empty bar completes the XAML at the cursor.
- **Tools > RADWinUI** has Preview, Docked Preview, Create XAML with AI... and Settings..., which opens Options on the RADWinUI page.
- With lines selected, Ctrl+Alt+Space puts them in the bar: say what to make of them, and the answer replaces them.

The engine knows the Tool Palette's controls, your user controls, the names already in use and RADWinUI's XAML rules. Names in the answers are checked and written as XAML spells them: `<butt` and Tab gives `<Button ...>`, and an answer with an element that does not exist is not shown. The Messages view says why nothing was inserted, for example when you typed on before the answer came.

## Comments in XAML

**Ctrl+/** comments the current line, or each selected line, out with `<!-- -->`, and back in. Lines that already hold `--` are refused, because XAML comments cannot contain it. The key follows your keyboard layout (Ctrl with the key that types "/"), and **Toggle XAML Comment** is also in the code editor's right-click menu.

## Live preview

**Tools > RADWinUI > RADWinUI Preview** renders the XAML of the active window in its own window and follows every edit within about 150 ms, unsaved text included. **Tools > RADWinUI > RADWinUI Docked Preview** shows the same preview in a dockable IDE panel. A broken edit keeps the last good view and shows WinUI's error with the line number.

## Design-time sample data

Give bound controls sample values that only the designer and preview show. The app never sees them:

```xml
<Window ... xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            mc:Ignorable="d">
    <TextBox Text="{Binding Name}" d:Text="Ada Lovelace"/>
```

Lists can show sample rows with `d:ListView.Items`, `d:GridView.Items`, `d:ListBox.Items` or `d:ComboBox.Items`. See `samples\Contacts` and [XAML and Data Binding](XAML-and-Data-Binding#design-time-sample-rows).

## Pages and user controls

Pages and user controls open in Design like windows. A user control of your project shows as a labelled frame there, because the designer runs without your app's code. It is not on the Tool Palette yet: type it in the Code view, as in [Pages and User Controls](Pages-and-User-Controls#use-a-user-control).

## What the designer does not edit

Templates, styles and animations are not edited visually. Write them in the Code view: the designer keeps them as they are.

More detail: [Object Inspector integration](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/OBJECT-INSPECTOR.md) and [XAML reference](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/XAML.md#preview-and-designer).
