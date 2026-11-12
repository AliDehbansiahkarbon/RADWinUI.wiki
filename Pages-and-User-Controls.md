# Pages and User Controls

A larger app is more than one window. RADWinUI builds it the Delphi way, from parts that each have a `.xaml` file and a `.pas` unit:

- a **page** is one screen of a window. A frame shows one page at a time and remembers where the user came from, so the back button works.
- a **user control** is a piece of UI you use again, such as a card or a header, on any window or page of the project.

The [Crew](Samples#crew) sample is built this way: a NavigationView with four pages and a person card used three times.

## Add a page

File > New > Other > Delphi Files > **RADWinUI Page**. Give it a unit name, for example `ProfilePage`. You get `ProfilePage.xaml` with a `<Page>` root and `ProfilePage.pas` with `TProfilePage`. Design and edit it like a window.

```xml
<Page xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
      x:Class="TProfilePage">
    <StackPanel Spacing="12" Margin="32">
        <TextBlock x:Name="PageTitle" Style="{StaticResource TitleTextBlockStyle}"/>
        <Button x:Name="BackButton" Content="Back"/>
    </StackPanel>
</Page>
```

## Show pages in a frame

Put a `<Frame x:Name="ContentFrame"/>` in your window. Its field is a `TWinUIPageFrame`:

```delphi
ContentFrame.Navigate(THomePage);
ContentFrame.Navigate(TProfilePage, Person);  // hand over an object, a string, a number or a Boolean
ContentFrame.GoBack;
```

The page receives what you handed over when it is shown:

```delphi
procedure TProfilePage.NavigatedTo(const AArgs: TWinUINavigationArgs);
begin
  FPerson := AArgs.Parameter.AsObject as TPerson;
  PageTitle.Text := FPerson.Name;
end;

procedure TProfilePage.BackButtonClick(Sender: TObject);
begin
  Frame.GoBack;
end;
```

- `GoBack` and `GoForward` show a page again with the same parameter. `CanGoBack`, `BackStack` and `ClearBackStack` tell and change the history.
- A page is freed when the user leaves it, and created again when they come back. Set `KeepAlive := True` in its constructor to keep it with its state, for example a search the user typed.
- WinUI's page transitions play as pages come and go.

## Ask before leaving a page

`NavigatingFrom` runs before the frame leaves a page. Set `Cancel` to stay. To ask the user first, cancel, ask, and call `Proceed` when the answer says go on:

```delphi
procedure TProfilePage.NavigatingFrom(var AArgs: TWinUINavigatingArgs);
var
  Proceed: TProc;
begin
  if not Dirty then
    Exit;
  AArgs.Cancel := True;
  Proceed := AArgs.Proceed;
  MessageDlg('Save changes?', TMsgDlgType.mtConfirmation, [TMsgDlgBtn.mbYes, TMsgDlgBtn.mbNo, TMsgDlgBtn.mbCancel],
    procedure(AResult: TModalResult)
    begin
      if AResult = mrYes then
        Save;
      if AResult <> mrCancel then
        Proceed;
    end);
end;
```

## A NavigationView menu

```xml
<NavigationView x:Name="Nav" IsBackButtonVisible="Visible">
    <NavigationView.MenuItems>
        <NavigationViewItem Content="Home" Tag="THomePage"/>
        <NavigationViewItem Content="People" Tag="TPeoplePage"/>
    </NavigationView.MenuItems>
    <Frame x:Name="ContentFrame"/>
</NavigationView>
```

```delphi
constructor TMainWindow.Create;
begin
  inherited;
  ContentFrame.AttachNavigationView(Nav, [THomePage, TPeoplePage], TSettingsPage);
  ContentFrame.Navigate(THomePage);
end;
```

The `Tag` of each item names its page class. A click shows the page, the settings item shows the settings page, the back button goes back, and the selected item follows every navigation. Items inside another item's `MenuItems` work too: their parent opens to show the selected one.

## Make a user control

File > New > Other > Delphi Files > **RADWinUI User Control**, for example `PersonCard`. You get `PersonCard.xaml` with a `<UserControl>` root and `PersonCard.pas` with one property, `Caption`, to start from. Each property you add is a published property plus one `AddProperty` line, and each event a published `OnName` property plus one `AddEvent` line:

```delphi
  published
    property PersonName: string index 0 read GetText write SetText;
    property OnOpened: TWinUIWinValueEventHandler index 0 read GetHandler write SetHandler;

class procedure TPersonCard.DefineType(AType: TWinUICustomType);
begin
  inherited;
  AType.AddProperty('PersonName', TWinUIPropertyKind.Text);
  AType.AddEvent('Opened');
end;

procedure TPersonCard.PropertyChanged(AIndex: Integer);
begin
  NameText.Text := PersonName;   // a property changed, from XAML, a binding or Pascal
end;
```

`Fire(0)` raises the first event.

## Use a user control

Declare a `using:` namespace on the root of the window or page, and use the control like any other:

```xml
<Page ... xmlns:local="using:MyApp" x:Class="THomePage">
    <local:PersonCard x:Name="AdaCard" PersonName="Ada Lovelace" Opened="CardOpened"/>
</Page>
```

`AdaCard` is a field of type `TPersonCard`. The build checks the attributes: a misspelt property or an unknown control stops it with the file and the line.

In the Design view and the preview, which run without your code, a user control shows as a labelled frame of its size.

Full reference: [Pages and navigation](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/FRAMEWORK-API.md#pages-and-navigation-radwinuipages), [User controls](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/FRAMEWORK-API.md#user-controls) and [XAML rules](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/XAML.md#page-and-user-control-files).
