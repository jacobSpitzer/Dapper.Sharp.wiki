#### [Dapper.TQuery](Home 'Home')
### [Dapper.TQuery](Home#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](Home#Dapper_TQuery_TQueryCrudExtensions 'Dapper.TQuery.TQueryCrudExtensions')
## TQueryCrudExtensions.Find&lt;Table&gt;(TQueryable&lt;Table&gt;, long[], string) Method
Returns a list of entities from table by a list of given ids.
Id must be marked with [Key] attribute.
```csharp
public static System.Collections.Generic.IEnumerable<Table> Find<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, long[] ids, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long___string)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long___string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions_Find_Table_(TQueryable_Table__long___string)#Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long___string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long[], string).Table')[&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](Home#Dapper_TQuery_TQueryable_T_ 'Dapper.TQuery.TQueryable&lt;T&gt;').
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long___string)_ids'></a>
`ids` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Id of the entity to get, must be marked with [Key] attribute
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long___string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column name of the primary key. 
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Table](TQueryCrudExtensions_Find_Table_(TQueryable_Table__long___string)#Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_TQueryable_Table__long___string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long[], string).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The records in TQuery recordset with the given ids, or NULL if no id was found.
