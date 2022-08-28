#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryLinqExtensions](TQueryLinqExtensions 'DbEasyConnect.TQueryLinqExtensions')
## TQueryLinqExtensions.First&lt;Table&gt;(DbEcExtended&lt;Table&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset.
```csharp
public static Table First<Table>(this DbEasyConnect.DbEcExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_DbEcExtended_Table_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEcExtended&lt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')[Table](TQueryLinqExtensions_First_0PCIzNFqNqx60qSwBiAw0Q#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table 'DbEasyConnect.TQueryLinqExtensions.First&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;).Table')[&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')  
An [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;').
  
#### Returns
[Table](TQueryLinqExtensions_First_0PCIzNFqNqx60qSwBiAw0Q#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table 'DbEasyConnect.TQueryLinqExtensions.First&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;).Table')  
The first record in the TQuery recordset.
