# Admin panal layout in easy way

## Usage

```dart
  return ReadyDashboard(
      items: [],
  );
```

| Property | Type | Required| Description | Default |
| -- | -- |  - | ------ | - |
| items | [`List<DashboardItem>`](#DashboardItem) | ✓ | List of [`DashboardItem`](#DashboardItem) to be added to the dashboard | |
| initialIndex | `int?` |  | The first page to be displayed | 0 |
| drawerOptions | [`DrawerOptions`](#DrawerOptions) |  | options to configure the drawer of dashboard | [`DrawerOptions()`](#DrawerOptions) |
| appBarOptions | [`AppBarOptions`](#AppBarOptions) |  | options to configure the appBar of dashboard | [`AppBarOptions()`](#AppBarOptions) |


# DashboardItem
- Describe the pages of the dashboard 
- Can be single or item group

[x] Single

```dart
DashboardItem(
  builder: () {
    // return const YourPage();
  },
  icon: const Icon(Icons.animation),
  id: 'item_id',
  label: 'Item label',
)
```
[x] Group

```dart
DashboardItem.items(
  icon: const Icon(Icons.category),
  label: 'Grid',
  subItems: [
    /// Group items
  ],
)
```


| Property | Type | Required| Description | Default |
| -- | -- |  - | ------ | - |
| icon | `Widget` | ✓ | The first page to be displayed |  |
| id | `String` | ✓ | the id of the item , must be uniq |  |
| label | `String` | ✓ | the Label to be displayed in the app bar of the dashboard |  |
| search | `Function` |  | if added a search input will be added at the app bar and label will not be displayed | |
| -- | -- |  - | ------ | - |
| subItems | [`List<DashboardItem>`](#DashboardItem) | ✓ | List of [`DashboardItem`](#DashboardItem) to be added to the group | |



# DrawerOptions






# AppBarOptions




