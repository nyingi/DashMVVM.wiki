#Working With ListViews

DashMVVM since version 0.0.8 has had support for ListViews. This support includes capabilities to add column headers based on appropriately marked properties in the source object. Additionally, DashMVVM will populate a ListView with items from a bound list.

This page details how to take advantage of DashMVVM's ListView support.

##1. Column Headers Support
DashMVVM's ListView support requires that a ListView be bound to an object of type ```List<T>```. In our example ```T``` will be the class ```Todo``` which is available in the example project [https://github.com/nyingi/FeatherTodo](https://github.com/nyingi/FeatherTodo).