# Responsive widget that show datatable in large devices and list or grid in medium and small devices
# usage


## First create controller same as [ReadyList controller](https://github.com/mo-ah-dawood/ready/wiki/ReadyList#first-create-controller)


## Then

```dart
return ResponsiveDataTable(
  controller: controller,
  dataTable: DataTableOptions(
    buildItem: (int index, FakeItem item) {
      return [
        Text(item.id),
        Text(item.name),
        Text(item.rate.toString()),
      ];
    },
    headers: ['#', "Name", "Rate"].toDataColumns(),
  ),
  list: ListOptions(title: (FakeItem item) => Text(item.name)),
);
```



Property | Description  | Nullable
-- | ------ | -
dataTable |  object of [`DataTableOptions`](#DataTableOptions) to configure how DataTable work | 
list |  object of [`ListOptions `](#ListOptions) to configure how ReadyList work | 
controller |  The list state controller | 
keepAlive |  Whether to keep a live or not | 
type |  whether to show list or datatable , leave empty for automatic | ✓
actions |  actions to display at the top of datatable or list | 
rowActions |  list of [`Action`](#Action) to display in each row | 
filters |  List of widgets to display in [filters](#Filters) sheet like search or date | 
selectionButton | Widget builder for the button to be visible when there is selection, leave empty to disable selections | ✓


# DataTableOptions

Property | Description  | Nullable
-- | ------ | -
headers | list of `DataColumn` to be displayed in the header | 
buildItem |  function that return `List<Widget>` for each row | 
padding |  Padding to applied for datatable | 
refreshButton |  Custom refresh button to be displayed at the top of datatable ,leave empty for default | 
availableRowsCount |  list of `int` that will be displayed to user to choose one of them, must contain `initialRowsPerPage` | 
initialRowsPerPage |  the initial rows per page , its must be one of  `availableRowsCount` | 
