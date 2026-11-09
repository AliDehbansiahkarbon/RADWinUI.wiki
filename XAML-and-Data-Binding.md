# XAML and Data Binding

Each RADWinUI window is a `.xaml` file and a `.pas` unit. Before every build, XamlCodeGen reads the XAML and writes a base class (`<File>.Xaml.pas`) with one typed field per named control and the event wiring. Your class in `<File>.pas` inherits it.

The XAML itself is compiled into the exe. No `.xaml` file ships with your app.

![A window's XAML in the Code view, with XML colouring](images/xaml-code-view-dark.png)

## A window file

```xml
<Window xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        x:Class="TMainWindow"
        Title="Counter" Width="480" Height="320" WindowStartupLocation="CenterScreen"
        DataContextType="TMainViewModel">
    <Grid RequestedTheme="Default"
          Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
        ...
    </Grid>
</Window>
```

The rules:

- The root is `<Window>` with `x:Class="TName"`. XamlCodeGen writes `TNameBase`, and your `TName` inherits it.
- A window has exactly one content element.
- `<Window>` takes `Title`, `Width`, `Height`, `MinWidth`, `MinHeight`, `Backdrop` (None, Mica, MicaAlt, Acrylic), `ExtendsContentIntoTitleBar`, `WindowStartupLocation` (Manual, CenterScreen) and `DataContextType`.
- Every `x:Name` is unique, is not a Pascal keyword, and does not hide a window member such as `Title`, `Content` or `Show`.

Pages (`<Page>`) and user controls (`<UserControl>`) are XAML files of the same kind, with their own rules. See [Pages and User Controls](Pages-and-User-Controls).

## Look and theme

A normal window paints its root panel with the theme background, as in the example above. It then follows the Windows light or dark setting.

For a Mica or Acrylic window, set `Backdrop` on the Window and use `Background="Transparent"` on the root panel so the backdrop shows through. Windows shows a solid colour instead of the blur while the window is inactive, and whenever Energy saver is on or Transparency effects is off.

## Events

| Written as | Handler |
| --- | --- |
| `<Button x:Name="OkButton"/>` and a published `OkButtonClick` | wired by name: `<x:Name><Event>` |
| `<Button Click="SaveClick"/>` | the published `SaveClick` must exist |

A handler is `(Sender: TObject; E: <args class>)` or just `(Sender: TObject)`. The args class is the event's own, for example `TWinUIRoutedEventArgs` for `Click`.

## Data binding

### 1. A view model

```delphi
type
  TMainViewModel = class(TWinUIBindableObject)   // in its own unit
  private
    FCount: Integer;
    procedure SetCount(AValue: Integer);
  published
    property Count: Integer read FCount write SetCount;
  end;

procedure TMainViewModel.SetCount(AValue: Integer);
begin
  FCount := AValue;
  Changed('Count');   // updates every binding of Count
end;
```

Bindings use classic published properties. Call `Changed('<Property>')` in the setter so the UI updates.

### 2. Declare it on the window

```xml
<Window ... DataContextType="TMainViewModel">
```

The window then has a typed `ViewModel` property:

```delphi
ViewModel := TMainViewModel.Create;
```

### 3. Bind

```xml
<TextBlock Text="{Binding Count}"/>
<TextBox Text="{Binding Name, Mode=TwoWay}"/>
<TextBlock Text="{Binding Home.City}"/>
```

- One-way is the default. `Mode=TwoWay` writes user input back into the published property.
- Paths can be nested (`Home.City`) through classes declared in the project's `.pas` files.

The window code frees its view model (`ViewModel.Free` in the destructor).

For a text box that updates the view model on every key press, add `UpdateSourceTrigger=PropertyChanged`:

```xml
<TextBox Text="{Binding Name, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}"/>
```

### Lists

A `TWinUIBindableList<T>` (unit `RADWinUI.Binding`) is the `ItemsSource`, and the item template binds to the published properties of `T`:

```delphi
FContacts := TWinUIBindableList<TContact>.Create;   // owns its items
FContacts.Add(TContact.Create('Ada', 'ada@example.com'));
ContactList.ItemsSource := FContacts;
Contact.Name := 'New name';
FContacts.ItemChanged(Contact, 'Name');             // the bound TextBlock updates
```

```xml
<ListView x:Name="ContactList">
    <ListView.ItemTemplate>
        <DataTemplate x:DataType="TContact">
            <TextBlock Text="{Binding Name}"/>
        </DataTemplate>
    </ListView.ItemTemplate>
</ListView>
```

- The list belongs to your Delphi code: free it in the window destructor. The UI follows `Add`, `Insert`, `Delete` and `Clear`.
- Items that derive from `TWinUIBindableObject` can call `Changed` themselves instead of `ItemChanged`.
- Bindable properties are published strings, integers, `Int64`, floating point, Boolean, enumerations and objects.

### Converters

| Converter | Does |
| --- | --- |
| `BoolToVisibility` | True shows, False collapses |
| `InverseBoolToVisibility` | the opposite |
| `Format` | formats the value with a Delphi format string with one `%s` in `ConverterParameter` |

```xml
<TextBlock Text="{Binding Count, Converter={StaticResource Format}, ConverterParameter='Count: %s'}"/>
```

Register your own in the `.dpr`, before `Run`:

```delphi
TWinUIApp.RegisterConverter('Upper',
  function(const AValue: TWinValue; const AParameter: string): TWinValue
  begin
    Result := UpperCase(AValue.AsString);
  end);
```

```xml
<TextBlock Text="{Binding City, Converter={StaticResource Upper}}"/>
```

A third argument to `RegisterConverter` converts back for two-way bindings. Return enum values with `WinUIBox(TWinUIVisibility.Collapsed)`.

## Checked at build time

The build stops with the file, the line and the reason when:

- a handler named in the XAML is missing, or has the wrong signature;
- a binding path is not a published property of `DataContextType` (or of the template's `x:DataType`);
- `Mode=TwoWay` binds a read-only property;
- a converter is unknown;
- a `Format` parameter does not have exactly one `%s`.

An element that sets its own `DataContext` stops the checks below it. Scopes without a declared type are not checked.

## Design-time sample rows

Show sample rows in the designer without touching the running app:

```xml
<ListView x:Name="People" ItemsSource="{Binding People}">
    <d:ListView.Items>
        <x:String>Alex Morgan</x:String>
        <x:String>Bea Chen</x:String>
    </d:ListView.Items>
    <ListView.ItemTemplate>
        <DataTemplate>
            <TextBlock Text="{Binding Name}" d:Text="{Binding}"/>
        </DataTemplate>
    </ListView.ItemTemplate>
</ListView>
```

Keep `xmlns:d`, `xmlns:mc` and `mc:Ignorable="d"` on the root. XamlCodeGen removes every design-time attribute and element before it checks the XAML.

Full rules: [XAML reference](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/XAML.md).
