# WinUI inside VCL Forms

You do not have to rewrite a VCL application to give it a modern screen. `TWinUIHost` puts WinUI 3 content on an ordinary VCL form: the area it covers shows real WinUI controls, and everything around it stays VCL. Modernize one panel today, the next one later.

The [Customers_VCL](Samples#customers_vcl) sample replaces the details panel of a classic VCL screen.

## Add a host to a form

1. Add RADWinUI's source folders to the project's search path: `src\Interop`, `src\Generated`, `src\Runtime` and `src\Framework`.
2. Add the post-build step that copies the Windows App SDK bootstrap DLL next to the exe:
   `call "<RADWinUI folder>\scripts\RADWinUI-PostBuild.cmd" "$(OUTPUTDIR)"`
3. Build for **Win64**.
4. Drop **TWinUIHost** from the Tool Palette (category **RADWinUI**) on the form and set its `Align`.

In the form designer the host is a placeholder with the name of its content. Run the app to see the WinUI controls.

## Write the content

The `Xaml` property holds the content. The namespaces can be left out:

```xml
<StackPanel Padding="24" Spacing="12">
  <TextBox x:Name="NameBox" Header="Name" Text="{Binding Name, Mode=TwoWay}"/>
  <ToggleSwitch Header="Newsletter" IsOn="{Binding Newsletter, Mode=TwoWay}"/>
  <Button x:Name="SaveButton" Content="Save" Style="{StaticResource AccentButtonStyle}"/>
</StackPanel>
```

Or keep it in a `.xaml` file next to the exe and name it in `XamlFile`.

If the XAML has a mistake, the form still opens: the host shows the error in red, and `LoadError` holds it.

## Bind it to your data

Give the host a `DataContext`, usually a class derived from `TWinUIBindableObject` whose setters call `Changed`:

```delphi
DetailsHost.DataContext := FCustomer;
```

Two-way bindings write the user's changes straight back to your object.

## Handle its events

Write handlers as you do for VCL controls, as published methods of the form:

```delphi
procedure TCustomersForm.SaveButtonClick(Sender: TObject);   // found by the button's name
procedure TCustomersForm.RevertClick(Sender: TObject);       // <Button Click="RevertClick"/>
```

`Click`, `Toggled`, `Checked`, `Unchecked`, `TextChanged`, `PasswordChanged`, `SelectionChanged`, `ValueChanged`, `ItemClick`, `Loaded`, `Tapped`, `GotFocus` and `LostFocus` work this way. For any other event, wire it in `OnLoaded`:

```delphi
DetailsHost.FindElement<TWinUICalendarDatePicker>('DueDate').DateChanged.Add(
  procedure(Sender: TObject; E: TWinUICalendarDatePickerDateChangedEventArgs)
  begin
    StatusBar.SimpleText := 'Due date changed';
  end);
```

`FindElement<T>` gives you any named element to read or change from Pascal.

## Light or dark

The content is transparent, so it follows the host's `Color`: dark text on a light colour, light text on a dark one. Set `Theme` to `htLight` or `htDark` to force one.

## Keyboard

Tab and Shift+Tab move between the VCL controls and the WinUI fields in the form's tab order. Inside the content, Enter, Escape and the arrows belong to WinUI.

## Good to know

- A VCL app with hosts does not call `TWinUIApp.Run`: it stays a VCL app.
- If the form's window handle is recreated (changing `BorderStyle`, docking), the content loads again and `OnLoaded` runs again.
- More detail: [docs/VCL-HOSTING.md](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/VCL-HOSTING.md).
