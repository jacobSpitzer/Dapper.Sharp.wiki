#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryTableExtensions](TQueryTableExtensions.md 'Dapper.TQuery.TQueryTableExtensions')
## TQueryTableExtensions.ModifyTable&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Modifies a table definition on the server database by altering, adding, or dropping columns and column datatypes, based on the code table properties.   
Available modifications: Add field, Remove field, Change field datatype.   
```csharp
public static Dapper.TQuery.TQueryableCreate<Table> ModifyTable<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryTableExtensions_ModifyTable_WS6s6TEOCpCFyuvtfaE5HA.md#Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.ModifyTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the Modify Table command.  
  
#### Returns
[Dapper.TQuery.TQueryableCreate&lt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')[Table](TQueryTableExtensions_ModifyTable_WS6s6TEOCpCFyuvtfaE5HA.md#Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryTableExtensions.ModifyTable&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;')  
An [TQueryableCreate&lt;T&gt;](TQueryableCreate_T_.md 'Dapper.TQuery.TQueryableCreate&lt;T&gt;') instance, which the SQL command will Modify the Table in the database, and [Execute()](TQueryExecute_T__Execute().md 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will execute the Modify Table command.  
