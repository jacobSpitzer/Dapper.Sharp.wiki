#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryTableExtensions](TQueryTableExtensions 'DbEasyConnect.TQueryTableExtensions')
## TQueryTableExtensions.CreateAllTablesIfNotExists(TQueryDatabaseExtended) Method
Checks each table if exists on the database, and creates the non-exists Tables on the server database, based on the code classes with [Table] attribute.
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.
```csharp
public static DbEasyConnect.TQueryDatabaseExtended CreateAllTablesIfNotExists(this DbEasyConnect.TQueryDatabaseExtended tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateAllTablesIfNotExists(Dapper_TQuery_TQueryDatabaseExtended)_tQuery'></a>
`tQuery` [TQueryDatabaseExtended](TQueryDatabaseExtended 'DbEasyConnect.TQueryDatabaseExtended')  
An [TQueryDatabaseExtended](TQueryDatabaseExtended 'DbEasyConnect.TQueryDatabaseExtended') to perform the Create All Tables command.
  
#### Returns
[TQueryDatabaseExtended](TQueryDatabaseExtended 'DbEasyConnect.TQueryDatabaseExtended')  
An [TQueryDatabaseExtended](TQueryDatabaseExtended 'DbEasyConnect.TQueryDatabaseExtended') instance, which the SQL command will create all non-exists Tables on the database, and [Execute()](TQueryExecute_T__Execute() 'DbEasyConnect.TQueryExecute&lt;T&gt;.Execute()') will execute the Create All Tables command.
