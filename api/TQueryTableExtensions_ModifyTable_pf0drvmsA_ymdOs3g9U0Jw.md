#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryTableExtensions](TQueryTableExtensions 'DbEasyConnect.TQueryTableExtensions')
## TQueryTableExtensions.ModifyTable&lt;Table&gt;(DbEc&lt;Table&gt;) Method
Modifies a table definition on the server database by altering, adding, or dropping columns and column datatypes, based on the code table properties. 
Available modifications: Add field, Remove field, Change field datatype. 
```csharp
public static int ModifyTable<Table>(this DbEasyConnect.DbEc<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_DbEc_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_DbEc_Table_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryTableExtensions_ModifyTable_pf0drvmsA_ymdOs3g9U0Jw#Dapper_TQuery_TQueryTableExtensions_ModifyTable_Table_(Dapper_TQuery_DbEc_Table_)_Table 'DbEasyConnect.TQueryTableExtensions.ModifyTable&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') to perform the Modify Table command.
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
