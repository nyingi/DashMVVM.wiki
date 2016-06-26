#ListViewColumnAttribute
The ListViewColumnAttribute allows us to mark which properties of an object will be displayed in a list. It also allows us to specify the column name that the property will be displayed under in a list as well as the relative width of the column.

##Example
```C#
[ListViewColumnAttribute("Description",2)]
```
###Parameters
* The first parameter 'Description' is the title of the column in the ListView. It does not have to match the property name and can be whatever you wish
* The second parameter '2' is the width of the column specified as a weight. The bigger this value relative to weights given to other columns the wider the column will be.

##Usage
You can get more information on how to use this attribute at [https://github.com/nyingi/DashMVVM/wiki/ListViews#1-column-headers-support](https://github.com/nyingi/DashMVVM/wiki/ListViews#1-column-headers-support)


