
## Adaptive Page
The AdaptivePage widget acts as adaptive scaffold widget. It has *appBar* field of type `AdaptiveAppBar`, *child* field for content and *bottomBar* field if you need content at bottom side. 

```dart
return AdaptivePage(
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

### Adaptive App Bar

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

## Adaptive Master-Detail

A responsive master-detail page. Adaprive Master-Detail automatically switches between portrait and landscape mode. The `AdaptiveMasterDetail` class is the main class for Master-Detail layout. 
```dart
return Adaptive(
  bundles: {
    AdaptiveTheme(),
  },
  builder: (context) {
    return AdaptiveApp(
      home: AdaptiveMasterDetail(
        length: 8,
        tileBuilder: (context, index, selected, availableWidth) =>
            AdaptiveMasterTile(
          title: AdaptiveText("Master $index"),
        ),
        pageBuilder: (context, index) => Center(
          child: AdaptiveText("Detail $index"),
        ),
      ),
    );
  },
);
```
The AdaptiveMasterDetail has two builders for master layouts: *tileBuilder* and *masterBuilder*. *tileBuilder* is used mainly with `AdaptiveMasterTile` widgets for building list of tiles layout for master page. *masterBuilder* is used for building custom layouts for master page. 

```dart
final controller = AdaptiveMasterDetailPageController(length: 8);
return AdaptiveApp(
  home: AdaptiveMasterDetail(
    controller: controller,
    masterBuilder: (context) => AdaptiveListTile(
      title: const AdaptiveText("Master"),
      onTap: () {},
    ),
    pageBuilder: (context, index) => Center(
      child: AdaptiveText("Detail"),
    ),
  ),
);
```
If you use *tileBuilder* for building master layout you must use either *length* or *controller* field with *tileBulder*(both of them are used to get count of items on master layout). You can use *appBarTitle*, *appBarActions* for setting appBar title and appBar actions on master layout.

```dart
return AdaptiveMasterDetail(
  length: 8,
  appBarTitle: const AdaptiveText("Master"),
  appBarActions: [
    MasterDetailAppBarActionsItem(
      title: "Settings",
      icon: const AdaptiveIcon(AdaptiveIcons.settings),
      onPressed: () {
        showAdaptiveModalDialog(
          context: context,
          title: const Text("Settings"),
          content: const Text("Application settings"),
          primaryButton: AdaptiveModalDialogAction(
              onPressed: () => Navigator.pop(context),
              child: const AdaptiveText("OK")),
        );
      },
    ),
  ],
  tileBuilder: (context, index, selected, availableWidth) =>
      AdaptiveMasterTile(
    title: AdaptiveText("Master $index"),
  ),
  pageBuilder: (context, index) => Center(
    child: AdaptiveText("Detail $index"),
  ),
)
````
If you use *masterBuilder* for building master layout you can not use *length*, *appBarTitle*, *appBarActions* fields for *masterBuilder*. They are used with *tileBuilder* field. When building custom master layout with *masterBuilder* you can use *controller* for setting index info and changing detail page.

```dart
final controller = AdaptiveMasterDetailPageController(length: 8);
return AdaptiveApp(
  home: AdaptiveMasterDetail(
    controller: controller,
    masterBuilder: (context) {
      return AdaptivePage(
        appBar: const AdaptiveAppBar(
          title: AdaptiveText("Master"),
        ),
        body: SafeArea(
          child: ListView.builder(
            itemCount: length,
            itemBuilder: (context, index) {
              return AdaptiveListTile(
                title: Text("Master $index"),
                onTap: () {
                  controller.index = index;
                },
              );
            },
          ),
        ),
      );
    },
    pageBuilder: (context, index) => Center(
      child: AdaptiveText("Detail $index"),
    ),
  ),
);
```

*pageBuilder* is used to build detail pages. 

### Adaptive Detail Page

The `AdaptiveDetailPage` widget is mainly used for building detail pages for *pageBuilder* field of `AdaptiveMasterDetail` widget. It has *appBarTitle*, *appBarActions* fields for setting appBar for detail page, and *body* field for detail's content.

```dart
pageBuilder: (ctx, index) {
  return AdaptiveDetailPage(
    appBarTitle: AdaptiveText("Detail $index"),
    appBarActions: [
      MasterDetailAppBarActionsItem(
        title: "Call",
        icon: const AdaptiveIcon(AdaptiveIcons.phone),
        onPressed: () {
          showAdaptiveModalDialog<void>(
            context: context,
            title: const Text("Call"),
            content: const Text("Call a friend"),
            primaryButton: AdaptiveModalDialogAction(
                onPressed: () => Navigator.pop(context),
                child: const AdaptiveText("OK")),
          );
        },
      ),
    ],
    body: Center(child: Text("Detail $index")),
  );
},
```

### Adaptive Master Tile
The `AdaptiveMasterTile` widget is mainly used for building master layout using *tileBuilder* field of `AdaptiveMasterDetail` widget. It has *title* for setting title, *onTap* callback function for press or click action. Also you can set *leading*, *subtitle*, *trailing* for tile.

```dart
tileBuilder: (context, index, selected, availableWidth) =>
    AdaptiveMasterTile(
  title: AdaptiveText("Master $index"),
  onTap: () {},
),
```

## Adaptive Navigation
The `AdaptiveNavigation` widget is a navigation widget that uses navigation drawers, navigation rails, bottom navigation bars according to size of application window or screen. On small size it shows bottom navigation bar and/or navigation drawer. On large size it shows sidebar for application menu. You can configure the default behaviour using *showNavigationDrawerOnMobile*(default = *false*), *showBottomNavigationBarOnMobile*(default = *true*), *showOnlyModalNavigationDrawerOnDesktop*(default = *false*), *showOnlyNavigationRailOnDesktop*(default = *false*), *showOnlyModalNavigationDrawerOnTablet*(default = *false*) fields. *groupDestinations* field of type `AdaptiveGroupDestination` is used for application menu destinations. 

```dart
return const AdaptiveApp(
  home: AdaptiveNavigation(
    groupDestinations: [
      AdaptiveGroupDestination(destinations: [
        AdaptiveDestination(
          showOnDrawerSidebar: true,
          showOnNavigationRail: true,
          showOnBottomAppBar: true,
          icon: AdaptiveIcon(AdaptiveIcons.home),
          label: "Home",
          page: AdaptivePage(
            child: Center(
              child: AdaptiveText("Home Page"),
            ),
          ),
        ),
        AdaptiveDestination(
          showOnDrawerSidebar: true,
          showOnNavigationRail: true,
          showOnBottomAppBar: true,
          icon: AdaptiveIcon(AdaptiveIcons.settings),
          label: "Settings",
          page: AdaptivePage(
            child: Center(
              child: AdaptiveText("Settings Page"),
            ),
          ),
        ),
      ], name: "Home")
    ],
  ),
);
```
> In `AdaptiveNavigation` the first default displayed content is the content of first destination.

When *showNavigationDrawerOnMobile* is true then drawer is shown even if bottom navbar is shown for the app. If you don't want to show bottom navbar on mobile you can set *showBottomNavigationBarOnMobile* to false. If *showOnlyModalNavigationDrawerOnDesktop* is set to *true* then modal drawer is used even if window/screen size is large. If *showOnlyNavigationRailOnDesktop* is set to *true* then navigation rail is used even if window/screen size is large. If *showOnlyModalNavigationDrawerOnTablet* is set to *true* then modal drawer is used instead of navigation rail when window/screen size is tablet size.

> If there is not implementation for some navigation widgets on platforms then that widget might not be displayed for adaptive navigation.

### Adaptive Group Destination
The `AdaptiveGroupDestination` groups the application menu destinations for the `AdaptiveNavigation`. It has *name* field for group name, and list of *destinations* of type `AdaptiveDestination`.

### Adaptive Destination
The `AdaptiveDestination` works as application destinations for the application menu selections. It has requires fields, *icon* field for destination's icon, *label* field for destinations name or label, *page* field of type `AdaptivePage` for destination content. You can configure the behaviour of destination by using *showOnNavigationRail*, *showOnBottomAppBar*, *showOnDrawerSidebar* (default = *true*), *showOnDrawerWhenBottomWithDrawer* (default = *true*) fields.

```dart
AdaptiveDestination(
  showOnDrawerSidebar: true,
  showOnNavigationRail: true,
  showOnBottomAppBar: true,
  icon: AdaptiveIcon(AdaptiveIcons.settings),
  label: "Settings",
  page: AdaptivePage(
    child: Center(
      child: AdaptiveText("Settings Page"),
    ),
  ),
),
```

*showOnNavigationRail* shows destination when navigation rail is used for navigation(when window/screen is tablet size). *showOnBottomAppBar* shows destination when bottom app bar is used for navigation(on mobile mode). *showOnDrawerSidebar* shows destination on drawer sidebar on desktop mode(large size). *showOnDrawerWhenBottomWithDrawer* shows destination on drawer when bottom navigation bar is also used(when both drawer and bottom navbar is used).