#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryCrudExtensions](TQueryCrudExtensions 'DbEasyConnect.TQueryCrudExtensions')
## TQueryCrudExtensions.Find&lt;Table&gt;(DbEc&lt;Table&gt;, long[], string) Method
Returns a list of entities from table by a list of given ids.
Id must be marked with [Key] attribute.
```csharp
public static System.Collections.Generic.IEnumerable<Table> Find<Table>(this DbEasyConnect.DbEc<Table> tQuery, long[] ids, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_DbEc_Table__long___string)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_DbEc_Table__long___string)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryCrudExtensions_Find_E+jZAnYohMBLaRnVAeMysQ#Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_DbEc_Table__long___string)_Table 'DbEasyConnect.TQueryCrudExtensions.Find&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, long[], string).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;').
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_DbEc_Table__long___string)_ids'></a>
`ids` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Id of the entity to get, must be marked with [Key] attribute
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_DbEc_Table__long___string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column name of the primary key. 
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Table](TQueryCrudExtensions_Find_E+jZAnYohMBLaRnVAeMysQ#Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_DbEc_Table__long___string)_Table 'DbEasyConnect.TQueryCrudExtensions.Find&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, long[], string).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The records in TQuery recordset with the given ids, or NULL if no id was found.
