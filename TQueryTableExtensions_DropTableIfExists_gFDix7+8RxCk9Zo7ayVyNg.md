#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](TQueryTableExtensions.md 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.DropTableIfExists&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Removes a Table from the server database if exists.  
```csharp
public static int DropTableIfExists<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryTableExtensions_DropTableIfExists_gFDix7+8RxCk9Zo7ayVyNg.md#Dapper_TQuery_TQueryTableExtensions_DropTableIfExists_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.DropTableIfExists&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the Drop Table command.  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
