#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](fZ7uhO0WoqwdKuNygBA5Og.md 'Dapper.TQuery.TQueryCrudExtensions')
## TQueryCrudExtensions.Delete&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Deletes all records of the TQuery recordset on the database table.    
```csharp
public static Dapper.TQuery.TQueryableDelete<Table> Delete<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](tOGos8mchZKUAXyi9lN85Q.md#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the update command.  
  
#### Returns
[Dapper.TQuery.TQueryableDelete&lt;](kTO3WgA1BN6glNMAbTMv8w.md 'Dapper.TQuery.TQueryableDelete&lt;T&gt;')[Table](tOGos8mchZKUAXyi9lN85Q.md#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](kTO3WgA1BN6glNMAbTMv8w.md 'Dapper.TQuery.TQueryableDelete&lt;T&gt;')  
An [TQueryableDelete&lt;T&gt;](kTO3WgA1BN6glNMAbTMv8w.md 'Dapper.TQuery.TQueryableDelete&lt;T&gt;') instance, which the SQL command will delete records in the database, and [Execute()](PQ4i5OTZ4Nbao8vVoMtnPw.md 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will return the number of records deleted successfully.  
