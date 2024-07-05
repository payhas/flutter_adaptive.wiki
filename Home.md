## Installation

To install this library you can use this command:

```
$ flutter pub add flutter_adaptive
```
Alternatively, you can add a line like this to your project's pubspec.yaml (and run command *flutter pub get*):

```dart
dependencies:
  flutter_adaptive: ^0.0.1
```

To import library you can write:

```dart
import 'package:flutter_adaptive/flutter_adaptive.dart';
```

## Getting started

The Flutter_Adaptive package has adaptive widgets that have native look in respective platforms. You can specify which theme to use as the default, or use a function like detectPlatform() from the example to detect the platform and use the appropriate theme. But if you want you can change runtime UI to other plarforms. Below is an example code for simple app:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_adaptive/flutter_adaptive.dart';

void main(List<String> args) {
  runApp(Adaptive(
    bundles: {
      AdaptiveTheme(defaultTheme: detectPlatform()),
    },
    builder: (context) {
      return const AdaptiveApp(
        home: MainPage(),
      );
    },
  ));
}

String detectPlatform() {
  if (Platform.isIOS) {
    return 'Cupertino';
  }

  if (Platform.isMacOS) {
    return 'MacosUI';
  }

  if (Platform.isWindows) {
    return 'FluentUI';
  }

  if (Platform.isLinux) {
    return 'Yaru';
  }

  return 'Material';
}

class MainPage extends StatelessWidget {
  const MainPage({super.key});

  @override
  Widget build(BuildContext context) {
    return AdaptivePage(
      child: Center(
        child: AdaptiveElevatedButton(
          child: const AdaptiveText("Adaptive Elevated Button"),
          onPressed: () {
            showAdaptiveModalDialog<void>(
              context: context,
              title: const AdaptiveText("Button"),
              content: const AdaptiveText("Button pressed event"),
              primaryButton: AdaptiveModalDialogAction(
                  onPressed: () => Navigator.pop(context),
                  child: const AdaptiveText("OK")),
            );
          },
        ),
      ),
    );
  }
}
```

In flutter_adaptive the root widget is the `Adaptive` widget. All other flutter-adaptive widgets must be child of `Adaptive` widget. It detects the current platform, performs ui platform changes, select correct builders for adaptive components or widgets. 
In flutter_adaptive `AdaptiveApp` widget is used instead of *MaterialApp*, *CupertinoApp*... app widgets. The `AdaptivePage` widget works like adaptive scaffold widget for platforms. 
> The *Material* ui design is default ui for flutter_adaptive. So if there is no platform implementation for some widget, then Material widget will be used.