#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryTableExtensions](TQueryTableExtensions 'DbEasyConnect.TQueryTableExtensions')
## TQueryTableExtensions.DropTable&lt;Table&gt;(DbEc&lt;Table&gt;) Method
Removes a Table from the server database.
```csharp
public static void DropTable<Table>(this DbEasyConnect.DbEc<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTable_Table_(Dapper_TQuery_DbEc_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryTableExtensions_DropTable_Table_(Dapper_TQuery_DbEc_Table_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryTableExtensions_DropTable_Io1+2r1JLpResi1q_hUYxg#Dapper_TQuery_TQueryTableExtensions_DropTable_Table_(Dapper_TQuery_DbEc_Table_)_Table 'DbEasyConnect.TQueryTableExtensions.DropTable&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;') to perform the Drop Table command.
  
