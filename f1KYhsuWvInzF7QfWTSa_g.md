#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](fZ7uhO0WoqwdKuNygBA5Og.md 'Dapper.TQuery.TQueryCrudExtensions')
## TQueryCrudExtensions.Delete&lt;Table&gt;(TQueryable&lt;Table&gt;, Table, string) Method
Deletes an entity from table.  
```csharp
public static void Delete<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, Table entity, string keyColumnName="Id");
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](f1KYhsuWvInzF7QfWTSa_g.md#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table, string).Table')[&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the delete command.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_entity'></a>
`entity` [Table](f1KYhsuWvInzF7QfWTSa_g.md#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_Table 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table, string).Table')  
An single entity to delete.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table__Table_string)_keyColumnName'></a>
`keyColumnName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The column name of the primary key. 
  
