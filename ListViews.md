#Working With ListViews

DashMVVM since version 0.0.8 has had support for ListViews. This support includes capabilities to add column headers based on appropriately marked properties in the source object. Additionally, DashMVVM will populate a ListView with items from a bound list.

This page details how to take advantage of DashMVVM's ListView support.

##1. Column Headers Support
DashMVVM's ListView support requires that a ListView be bound to an object of type ```List<T>```. In our example ```T``` will be the class ```Todo``` which is available in the example project [https://github.com/nyingi/FeatherTodo](https://github.com/nyingi/FeatherTodo).

### 1.1 Preparing Class Todo
Our class starts out as below.

```C#
internal class Todo : ModelBase
{
	public Todo()
	{
	}
		
	public string Description { get; set; }
		
	public DateTime Date { get; set; }
		
}
```
From the class above, we wish to have the properties ```Description``` and ```Date``` as columns in our ListView. To do that, we simply add the attribute [ListViewColumn](https://github.com/nyingi/DashMVVM/wiki/ListViewColumnAttribute#listviewcolumnattribute) to each of the properties so that it looks as below.

```C#
internal class Todo
{
	public Todo()
	{
	}
	
	[ListViewColumnAttribute("Description",2)]
	public string Description { get; set; }
	
	[ListViewColumnAttribute("Todo Date",1)]
	public DateTime Date { get; set; }
		
}
```

### 1.2 Triggering creation of column headers

In our ViewModel, we'll have a list of type Todo.
```C#
List<Todo> _listOfTodos;
public List<Todo> ListOfTodos
{
	get
	{
		return _listOfTodos;
	}
	set
	{
		SetField(ref _listOfTodos, value);
	}
}
```

In our View, we bind to the above list as show below
```C#
Binder.Bind(lvTodos, obj => obj.Columns, vm => vm.ListOfTodos);
Binder.Apply();
```
Where ```lvTodos``` is the name of our ListView.

That's it, once apply is called, our list will have the column's displayed with widths in the ratio's specified by the weights. Additionally, DashMVVM is smart enough to resize the columns when the size of the ListView changes.

##2. Populating The ListView

With our ViewModel setup as above, we simply adjust our binding to look as below.
```C#
Binder.Bind(lvTodos, obj => obj.Columns, vm => vm.ListOfTodos);
**Binder.Bind(lvTodos, obj => obj.Items, vm => vm.ListOfTodos)**
Binder.Apply();
```

Our list gets populated and whenever the ListOfTodos changes in the ViewModel, the change is reflected in our ListView.

##3. See Also
### 3.1 ListViewColumn(https://github.com/nyingi/DashMVVM/wiki/ListViewColumnAttribute#listviewcolumnattribute) Attribute

