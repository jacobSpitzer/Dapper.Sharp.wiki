#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryCrudExtensions](TQueryCrudExtensions 'DbEasyConnect.TQueryCrudExtensions')
## TQueryCrudExtensions.Update&lt;Table&gt;(DbEc&lt;Table&gt;, Table, string) Method
Updates an entity in table.
```csharp
public static void Update<Table>(this DbEasyConnect.DbEc<Table> tQuery, Table entity, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_DbEc_Table__Table_string)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_DbEc_Table__Table_string)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryCrudExtensions_Update_SIykhQKQpb7CtXSLtcz+Dw#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_DbEc_Table__Table_string)_Table 'DbEasyConnect.TQueryCrudExtensions.Update&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, Table, string).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') to perform the update command.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_DbEc_Table__Table_string)_entity'></a>
`entity` [Table](TQueryCrudExtensions_Update_SIykhQKQpb7CtXSLtcz+Dw#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_DbEc_Table__Table_string)_Table 'DbEasyConnect.TQueryCrudExtensions.Update&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, Table, string).Table')  
An single entity to update.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_DbEc_Table__Table_string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column name of the primary key. 
  
