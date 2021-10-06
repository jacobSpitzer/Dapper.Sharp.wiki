#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](fZ8txw2z7H9ep7lKDHvHrg.md 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.DropAllTables(TQueryDatabaseExtended) Method
Removes all Tables on the server database, based on the code classes with [Table] attribute.  
```csharp
public static Dapper.TQuery.TQueryDatabaseExtended DropAllTables(this Dapper.TQuery.TQueryDatabaseExtended tQuery);
```
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropAllTables(Dapper_TQuery_TQueryDatabaseExtended)_tQuery'></a>
`tQuery` [TQueryDatabaseExtended](J8prbywzdGvDstzl45FizQ.md 'Dapper.TQuery.TQueryDatabaseExtended')  
An [TQueryDatabase](AXTU_AGNYMREyXhF+1Tr0A.md 'Dapper.TQuery.TQueryDatabase') to perform the Drop All Tables command.  
  
#### Returns
[TQueryDatabaseExtended](J8prbywzdGvDstzl45FizQ.md 'Dapper.TQuery.TQueryDatabaseExtended')  
An [TQueryDatabaseExtended](J8prbywzdGvDstzl45FizQ.md 'Dapper.TQuery.TQueryDatabaseExtended') instance, which the SQL command will remove all Tables on the database, and [Execute()](PQ4i5OTZ4Nbao8vVoMtnPw.md 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Drop All Tables command.  
