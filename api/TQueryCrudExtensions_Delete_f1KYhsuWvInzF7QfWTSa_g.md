#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryCrudExtensions](TQueryCrudExtensions 'DbEasyConnect.TQueryCrudExtensions')
## TQueryCrudExtensions.Delete&lt;Table&gt;(DbEc&lt;Table&gt;, Table, string) Method
Deletes an entity from table.
```csharp
public static void Delete<Table>(this DbEasyConnect.DbEc<Table> tQuery, Table entity, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_DbEc_Table__Table_string)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_DbEc_Table__Table_string)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryCrudExtensions_Delete_f1KYhsuWvInzF7QfWTSa_g#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_DbEc_Table__Table_string)_Table 'DbEasyConnect.TQueryCrudExtensions.Delete&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, Table, string).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') to perform the delete command.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_DbEc_Table__Table_string)_entity'></a>
`entity` [Table](TQueryCrudExtensions_Delete_f1KYhsuWvInzF7QfWTSa_g#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_DbEc_Table__Table_string)_Table 'DbEasyConnect.TQueryCrudExtensions.Delete&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, Table, string).Table')  
An single entity to delete.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_DbEc_Table__Table_string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column name of the primary key. 
  
