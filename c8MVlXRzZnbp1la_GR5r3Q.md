#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](fZ7uhO0WoqwdKuNygBA5Og.md 'Dapper.TQuery.TQueryCrudExtensions')
## TQueryCrudExtensions.Delete&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Deletes all records of the TQuery recordset on the database table.    
```csharp
public static int Delete<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](c8MVlXRzZnbp1la_GR5r3Q.md#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the update command.  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of records deleted successfully.  
