#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryTableExtensions](TQueryTableExtensions 'DbEasyConnect.TQueryTableExtensions')
## TQueryTableExtensions.DropAllTables(TQueryDatabaseExtended) Method
Removes all Tables on the server database, based on the code classes with [Table] attribute.
```csharp
public static DbEasyConnect.TQueryDatabaseExtended DropAllTables(this DbEasyConnect.TQueryDatabaseExtended tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropAllTables(Dapper_TQuery_TQueryDatabaseExtended)_tQuery'></a>
`tQuery` [TQueryDatabaseExtended](TQueryDatabaseExtended 'DbEasyConnect.TQueryDatabaseExtended')  
An [TQueryDatabase](TQueryDatabase 'DbEasyConnect.TQueryDatabase') to perform the Drop All Tables command.
  
#### Returns
[TQueryDatabaseExtended](TQueryDatabaseExtended 'DbEasyConnect.TQueryDatabaseExtended')  
An [TQueryDatabaseExtended](TQueryDatabaseExtended 'DbEasyConnect.TQueryDatabaseExtended') instance, which the SQL command will remove all Tables on the database, and [Execute()](TQueryExecute_T__Execute() 'DbEasyConnect.TQueryExecute&lt;T&gt;.Execute()') will execute the Drop All Tables command.
