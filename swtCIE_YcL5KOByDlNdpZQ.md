#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](fZ8txw2z7H9ep7lKDHvHrg.md 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.CreateAllTablesIfNotExists(TQueryDatabaseExtended) Method
Checks each table if exists on the database, and creates the non-exists Tables on the server database, based on the code classes with [Table] attribute.  
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.  
```csharp
public static Dapper.TQuery.TQueryDatabaseExtended CreateAllTablesIfNotExists(this Dapper.TQuery.TQueryDatabaseExtended tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_CreateAllTablesIfNotExists(Dapper_TQuery_TQueryDatabaseExtended)_tQuery'></a>
`tQuery` [TQueryDatabaseExtended](J8prbywzdGvDstzl45FizQ.md 'Dapper.TQuery.TQueryDatabaseExtended')  
An [TQueryDatabaseExtended](J8prbywzdGvDstzl45FizQ.md 'Dapper.TQuery.TQueryDatabaseExtended') to perform the Create All Tables command.  
  
#### Returns
[TQueryDatabaseExtended](J8prbywzdGvDstzl45FizQ.md 'Dapper.TQuery.TQueryDatabaseExtended')  
An [TQueryDatabaseExtended](J8prbywzdGvDstzl45FizQ.md 'Dapper.TQuery.TQueryDatabaseExtended') instance, which the SQL command will create all non-exists Tables on the database, and [Execute()](PQ4i5OTZ4Nbao8vVoMtnPw.md 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Create All Tables command.  
