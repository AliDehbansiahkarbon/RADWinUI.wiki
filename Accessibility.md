# Accessibility

People who use Narrator or NVDA, the keyboard instead of a mouse, or a Windows contrast theme can use a RADWinUI app the way they use any Windows 11 app. WinUI's controls take care of this by themselves, and RADWinUI's own controls do it the same way.

## What you get

- **Screen readers.** Every control says what it is and what it does: a button, a tab, a group that expands. The tab bars are tab controls whose tabs a screen reader reads ("Home, tab item, 1 of 4") and selects. The action buttons are buttons named by their text. The DBNavigator is a toolbar whose buttons have names such as "Next record".
- **Keyboard.** Tab moves between controls and shows the focus ring. Enter and Space press a button. In a tab bar the arrow keys, Home and End move the selection.
- **Contrast themes.** With a contrast theme on (Settings > Accessibility > Contrast themes), RADWinUI's own controls paint with the colours of the theme.

## What you add: names

A control that shows text needs nothing more. A button that only shows an icon needs a name, or a screen reader can only say "button":

```xml
<Button AutomationProperties.Name="Settings" ToolTipService.ToolTip="Settings">
  <FontIcon Glyph="&#xE713;"/>
</Button>
```

A list, a grid or a tab bar reads better with a name too:

```xml
<ListView x:Name="StationList" AutomationProperties.Name="Stations"/>
<rw:SlidingPillTabBar AutomationProperties.Name="Sections" Items="Home:Home, Search:Search, Profile:Contact"/>
```

When you build, RADWinUI warns about a button that shows no text and has no name, ToolTip or `x:Uid` (RW2003), with the file and the line.

With [several languages](Localization), the names come from your `.resw` files like any other text: the key `SaveButton.[using:Microsoft.UI.Xaml.Automation]AutomationProperties.Name` names `<Button x:Uid="SaveButton">`.

## Try it

1. Press **Ctrl+Win+Enter** to start Narrator (the same keys stop it).
2. Run the Tab Bars sample and press Tab until a tab bar has the focus: Narrator says its name and the selected tab. Press the arrow keys to move between the tabs.
3. Run the Action Buttons sample, Tab to a button and press Enter or Space.
4. Turn on a contrast theme in Settings > Accessibility > Contrast themes and start a sample again.

**Accessibility Insights for Windows**, a free Microsoft tool, shows what a screen reader sees of every control.

## Controls of your own

A control you write in Delphi tells screen readers what it is through a few methods it overrides: its role, its name and what it can do (be clicked, toggled, expanded or have an item selected). See [Controls written in Delphi](https://github.com/AliDehbansiahkarbon/RADWinUI/blob/master/docs/CUSTOM-CONTROLS.md#screen-readers-and-the-keyboard).
