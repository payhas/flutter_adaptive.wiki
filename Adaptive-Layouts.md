# Adaptive Layouts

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

## Adaptive Detail Page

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

## Adaptive Master Tile
The `AdaptiveMasterTile` widget is mainly used for building master layout using *tileBuilder* field of `AdaptiveMasterDetail` widget. It has *title* for setting title, *onTap* callback function for press or click action. Also you can set *leading*, *subtitle*, *trailing* for tile.

```dart
tileBuilder: (context, index, selected, availableWidth) =>
    AdaptiveMasterTile(
  title: AdaptiveText("Master $index"),
  onTap: () {},
),
```