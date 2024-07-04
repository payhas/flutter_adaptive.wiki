
## Adaptive App

The AdaptiveApp is kind of wrapper class for `MaterialApp`, `CupertinoApp` and other *App* classes for platforms. When used the *AdaptiveApp* must be child of root widget *Adaptive* class.

```dart
final lightTheme = const AdaptiveThemeData(
  brightness: Brightness.light,
);
return Adaptive(
  bundles: {
    AdaptiveTheme(),
  },
  builder: (context) {
    return AdaptiveApp(
      theme: lightTheme,
      debugShowCheckedModeBanner: false,
      home: AdaptivePage(
        body: Center(
          child: AdaptiveText("Adaptive App"),
        ),
      ),
    );
  },
);
```

## Adaptive Page
The AdaptivePage widget acts as adaptive scaffold widget. It has *appBar* field of type `AdaptiveAppBar`, *child* field for content and *bottomBar* field if you need content at bottom side. 

```dart
return const AdaptivePage(
  appBar: AdaptiveAppBar(
    title: const AdaptiveText("Adaptive Page"),
    actions: [
      AdaptiveAppBarAction(
        onPressed: () {},
        label: const Text('Settings'),
        icon: const AdaptiveIcon(AdaptiveIcons.settings),
      ),
    ],
  ),
  child: const Center(
    child: AdaptiveText("Adaptive Page"),
  ),
);
```

## Adaptive App Bar

The AppBar is the top bar with a title, action buttons. It is mainly used in `AdaptivePage` as its appBar. It has field of type `List<AdaptiveAppBarAction>` for *actions*.

```dart
return AdaptivePage(
  body: Center(child: Text("Adaptive Page")),
  appBar: AdaptiveAppBar(
    title: Text("Main Page"),
    actions: [
      AdaptiveAppBarAction(
        onPressed: () {},
        icon: const AdaptiveIcon(AdaptiveIcons.phone),
      ),
    ],
  ),
);
```
## Adaptive Checkbox

The AdaptiveCheckBox is used for showing checkboxes in platforms. It has boolean *value* field and *onChanged* callback function for checkbox value changes.

```dart
return AdaptiveCheckbox(
  value: isChecked,
  onChanged: (bool? value) {
    setState(() {
      isChecked = value!;
    });
  },
);
```
## Adaptive Circular Progress Indicator

The AdaptiveCircularProgressIndicator is used for showing circular progress indicator, which spins to indicate that the application is busy. To create a determinate progress indicator, use a non-null value between 0 and 100. To create an indeterminate progress indicator, use a null value.

```dart
return AdaptiveCircularProgressIndicator(
  value: null,
);
```
## Adaptive Context Menu Item

The AdaptiveContextMenuItem is used for actions field in *AdaptiveContextMenu* widget. It has *text* for showing in menu and *onPressed* callback function for calling when menu item is pressed.

```dart
AdaptiveContextMenuItem(
  text: "Create",
  onPressed: () => displayDialog(context, "Create"),
);
```
## Adaptive Context Menu

The AdaptiveContextMenu is used fow showing context menu when child widget is long pressed on mobile and mouse right-button clicked on desktop platforms. It has *actions* for list of actions in this menu and *child* for which context menu is showed.

```dart
return AdaptiveContextMenu(
  actions: [
    AdaptiveContextMenuItem(
      text: "Create",
      onPressed: () => displayDialog(context, "Create"),
    ),
    AdaptiveContextMenuItem(
      text: "Read",
      onPressed: () => displayDialog(context, "Read"),
    ),
  ],
  child: Container(
    color: Colors.green,
    child: const FlutterLogo(
      size: 200.0,
    ),
  ),
);
```
## Adaptive Date Picker

Them AdaptiveDatePicker shows a dialog containing a date picker. It has *minDate* and *maxDate* for minimum and maximum dates for date picker. *onDateTimeChanged* is called when date changes. When the date picker is first displayed, it will show the month of initialDate, with initialDate selected.

```dart
return AdaptiveDatePicker(
 initialDate: date,
 minDate: DateTime(1900),
 maxDate: DateTime(2100),
 onDateTimeChanged: (DateTime newDate) {
   setState(() {
     date = newDate;
   });
});
```
## Adaptive Elevated Button

The AdaptiveElevatedButton is used for showing elevated buttons. Elevated buttons are used to add dimension to otherwise mostly flat layouts. The AdaptiveElevatedButton has *child* for showing as label and *onPressed* callback for action.

```dart
return AdaptiveElevatedButton(
  onPressed: () {
    showAdaptiveModalDialog<String>(
      context: context,
      title: const Text("Simple Dialog"),
      content: const Text("Adaptive Modal Dialog content"),
      primaryButton: AdaptiveModalDialogAction(
          onPressed: () => Navigator.pop(context, 'OK'),
          child: const Text('OK')),
      secondaryButton: AdaptiveModalDialogAction(
          onPressed: () => Navigator.pop(context, 'Cancel'),
          child: const Text('Cancel')),
    );
  },
  child: const Text("Simple Dialog"),
);
```
## Adaptive Icon Button

The AdaptiveIconButton is used for showing icon button or button with icon as a label. Icon buttons are commonly used in the appBar or toolbar actions field, but they can be used in many other places as well. The AdaptiveIconButton has *icon* field for showing icon and *onPressed* field for action.

```dart
return AdaptiveIconButton(
  onPressed: () {},
  icon: AdaptiveIcon(AdaptiveIcons.send),
);
```
## Adaptive Linear Progress Indicator

The AdaptiveLinearProgressIndicator is a widget that shows progress along a line. If *value* field is null it shows an indeterminate progress indicator, if *value* is between 0 an 100 it shows a determinate progress indicator.

```dart
return AdaptiveLinearProgressIndicator(
  value: 56,
);
```
## Adaptive List Tile

The AdaptiveListTile shows list tiles, for ex. Material's `ListTile` ot Cupertino's `CupertinoListTile`. It is single fixed-height row that typically contains some text as well as a leading or trailing icon. The AdaptiveListTile *leading*, *title*, *subtitle*, *trailing* fields for content and *onTap* callback for action.

```dart
return AdaptiveListTile(
  title: Text("Adaptive List Tile"),
  onTap: () {},
);
```
## Adaptive Modal Bottom Sheet

The `showAdaptiveModalBottomSheet` function uses AdaptiveModalBottomSheet for showing modal bottom sheets. A modal bottom sheet is an alternative to a menu or a dialog and prevents the user from interacting with the rest of the app. The AdaptiveModalBottomSheet has *title* for showing title, list of `AdaptiveBottomSheetAction`s for *actions*.

```dart
showAdaptiveModalBottomSheet<String>(
  context: context,
  title: const Text('This is the title'),
  actions: [
    AdaptiveBottomSheetAction(
      title: const Text('Add'),
      onPressed: (_) => Navigator.pop(context, 'Add'),
      leading: const Icon(Icons.add, size: 25),
    ),
    AdaptiveBottomSheetAction(
      title: const Text('Delete'),
      onPressed: (_) => Navigator.pop(context, 'Delete'),
      leading: const Icon(
        Icons.delete,
        size: 25,
        color: Colors.red,
      ),
    ),
  ],
  cancelAction: AdaptiveBottomSheetCancelAction(
    title: const Text('Cancel'),
  ),
);
```
## Adaptive Modal Dialog

The `showAdaptiveModalDialog` function uses AdaptiveModalDialog for showing dialogs above the current contents of the app. The AdaptiveModalDialog has *title* field for title, *content* field for dialog's content, *primaryButton* and *secondaryButton* fields of type `AdaptiveModalDialogAction` for primary and secondary actions.

```dart
showAdaptiveModalDialog<String>(
  context: context,
  title: const Text("Simple Dialog"),
  content: const Text("Adaptive Modal Dialog content"),
  primaryButton: AdaptiveModalDialogAction(
      onPressed: () => Navigator.pop(context, 'OK'),
      child: const Text('OK')),
  secondaryButton: AdaptiveModalDialogAction(
      onPressed: () => Navigator.pop(context, 'Cancel'),
      child: const Text('Cancel')),
);
```
## Adaptive Slider

The AdaptiveSlider is used for showing a slider widget. Used to select from a range of values. It has *value* field for current value and *onChanged* callback for value changes.

```dart
return AdaptiveSlider(
  value: _currentSliderValue,
  onChanged: (double value) {
    setState(() {
      _currentSliderValue = value;
    });
});
```
## Adaptive Switch

The AdaptiveSwitch is used for showing switch wigdet. Switch widget is used to toggle the on/off state of a single setting. The AdaptiveSwitch has boolean *value* field for value, *onChanged* callback for value changes.

```dart
return AdaptiveSwitch(
  value: isSwitchOn,
  onChanged: (value) {
    setState(() {
      isSwitchOn = value;
    });
  },
);
```
## Adaptive Text Button

The AdaptiveTextButton is used for showing text buttons. Text buttons do not have visible borders and must therefore rely on their position relative to other content for context. The AdaptiveTextButton has *child* widget and *onPressed* callback for button click or press action.

```dart
return AdaptiveTextButton(
  onPressed: () {}, 
  child: const Text("Adaptive Text Button"),
);
```
## Adaptive Text Input

The AdaptiveTextInput is used for showing text input widget, for ex. `TextField` widget in Material. It lets the user enter text, either with hardware keyboard or with an onscreen keyboard. It has *placeholder* field that describes the input field.

```dart
return AdaptiveTextInput(
  placeholder: "Message");
```
## Adaptive Text

The AdaptiveText is used for showing simple texts or labels. The AdaptiveText widget displays a string of text with single style. It has *data* field which is string that showed.

```dart
return AdaptiveText("Home");
```
