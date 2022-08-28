#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryTableExtensions](TQueryTableExtensions 'DbEasyConnect.TQueryTableExtensions')
## TQueryTableExtensions.ModifyTable&lt;Table&gt;(DbEcExtended&lt;Table&gt;) Method
Modifies a table definition on the server database by altering, adding, or dropping columns and column datatypes, based on the code table properties. 
Available modifications: Add field, Remove field, Change field datatype. 
```csharp
public static DbEasyConnect.DbEcCreate<Table> ModifyTable<Table>(this DbEasyConnect.DbEcExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_DbEcExtended_Table_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEcExtended&lt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')[Table](TQueryTableExtensions_ModifyTable_WS6s6TEOCpCFyuvtfaE5HA#Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table 'DbEasyConnect.TQueryTableExtensions.ModifyTable&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;).Table')[&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') to perform the Modify Table command.
  
#### Returns
[DbEasyConnect.DbEcCreate&lt;](DbEcCreate_T_ 'DbEasyConnect.DbEcCreate&lt;T&gt;')[Table](TQueryTableExtensions_ModifyTable_WS6s6TEOCpCFyuvtfaE5HA#Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table 'DbEasyConnect.TQueryTableExtensions.ModifyTable&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;).Table')[&gt;](DbEcCreate_T_ 'DbEasyConnect.DbEcCreate&lt;T&gt;')  
An [DbEcCreate&lt;T&gt;](DbEcCreate_T_ 'DbEasyConnect.DbEcCreate&lt;T&gt;') instance, which the SQL command will Modify the Table in the database, and [Execute()](TQueryExecute_T__Execute() 'DbEasyConnect.TQueryExecute&lt;T&gt;.Execute()') will execute the Modify Table command.
