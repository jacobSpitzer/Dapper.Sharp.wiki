#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryCrudExtensions](TQueryCrudExtensions 'DbEasyConnect.TQueryCrudExtensions')
## TQueryCrudExtensions.Find&lt;Table&gt;(DbEc&lt;Table&gt;, long, string) Method
Returns a single entity by a single id from table.
Id must be marked with [Key] attribute.
```csharp
public static Table Find<Table>(this DbEasyConnect.DbEc<Table> tQuery, long id, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_DbEc_Table__long_string)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_DbEc_Table__long_string)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryCrudExtensions_Find_VtWpRU4u9f4BU4FQdsMGSQ#Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_DbEc_Table__long_string)_Table 'DbEasyConnect.TQueryCrudExtensions.Find&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, long, string).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;').
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_DbEc_Table__long_string)_id'></a>
`id` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
Id of the entity to get, must be marked with [Key] attribute
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_DbEc_Table__long_string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column name of the primary key. 
  
#### Returns
[Table](TQueryCrudExtensions_Find_VtWpRU4u9f4BU4FQdsMGSQ#Dapper_TQuery_TQueryCrudExtensions_Find_Table_(Dapper_TQuery_DbEc_Table__long_string)_Table 'DbEasyConnect.TQueryCrudExtensions.Find&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, long, string).Table')  
The record in TQuery recordset with the given id, or NULL if id not found.
