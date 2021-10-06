#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](TQueryTableExtensions.md 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.DropAllTables(TQueryDatabaseExtended) Method
Removes all Tables on the server database, based on the code classes with [Table] attribute.  
```csharp
public static Dapper.TQuery.TQueryDatabaseExtended DropAllTables(this Dapper.TQuery.TQueryDatabaseExtended tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropAllTables(Dapper_TQuery_TQueryDatabaseExtended)_tQuery'></a>
`tQuery` [TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended')  
An [TQueryDatabase](TQueryDatabase.md 'Dapper.TQuery.TQueryDatabase') to perform the Drop All Tables command.  
  
#### Returns
[TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended')  
An [TQueryDatabaseExtended](TQueryDatabaseExtended.md 'Dapper.TQuery.TQueryDatabaseExtended') instance, which the SQL command will remove all Tables on the database, and [Execute()](TQueryExecute_T__Execute().md 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Drop All Tables command.  
