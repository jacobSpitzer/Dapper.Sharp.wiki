#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryCrudExtensions](TQueryCrudExtensions 'DbEasyConnect.TQueryCrudExtensions')
## TQueryCrudExtensions.Delete&lt;Table&gt;(DbEcExtended&lt;Table&gt;) Method
Deletes all records of the TQuery recordset on the database table.  
```csharp
public static DbEasyConnect.DbEcDelete<Table> Delete<Table>(this DbEasyConnect.DbEcExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_DbEcExtended_Table_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEcExtended&lt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')[Table](TQueryCrudExtensions_Delete_tOGos8mchZKUAXyi9lN85Q#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table 'DbEasyConnect.TQueryCrudExtensions.Delete&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;).Table')[&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')  
An [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;') to perform the update command.
  
#### Returns
[DbEasyConnect.DbEcDelete&lt;](DbEcDelete_T_ 'DbEasyConnect.DbEcDelete&lt;T&gt;')[Table](TQueryCrudExtensions_Delete_tOGos8mchZKUAXyi9lN85Q#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table 'DbEasyConnect.TQueryCrudExtensions.Delete&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;).Table')[&gt;](DbEcDelete_T_ 'DbEasyConnect.DbEcDelete&lt;T&gt;')  
An [DbEcDelete&lt;T&gt;](DbEcDelete_T_ 'DbEasyConnect.DbEcDelete&lt;T&gt;') instance, which the SQL command will delete records in the database, and [Execute()](TQueryExecute_T__Execute() 'DbEasyConnect.TQueryExecute&lt;T&gt;.Execute()') will return the number of records deleted successfully.
