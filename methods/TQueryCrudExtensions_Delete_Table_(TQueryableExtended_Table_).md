#### [Dapper.TQuery](Home 'Home')
### [Dapper.TQuery](Home#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](Home#Dapper_TQuery_TQueryCrudExtensions 'Dapper.TQuery.TQueryCrudExtensions')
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
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](Home#Dapper_TQuery_TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryCrudExtensions_Delete_Table_(TQueryableExtended_Table_)#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](Home#Dapper_TQuery_TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](Home#Dapper_TQuery_TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the update command.
  
#### Returns
[Dapper.TQuery.TQueryableDelete&lt;](Home#Dapper_TQuery_TQueryableDelete_T_ 'Dapper.TQuery.TQueryableDelete&lt;T&gt;')[Table](TQueryCrudExtensions_Delete_Table_(TQueryableExtended_Table_)#Dapper_TQuery_TQueryCrudExtensions_Delete_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](Home#Dapper_TQuery_TQueryableDelete_T_ 'Dapper.TQuery.TQueryableDelete&lt;T&gt;')  
An [TQueryableDelete&lt;T&gt;](Home#Dapper_TQuery_TQueryableDelete_T_ 'Dapper.TQuery.TQueryableDelete&lt;T&gt;') instance, which the SQL command will delete records in the database, and [Execute()](TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will return the number of records deleted successfully.
