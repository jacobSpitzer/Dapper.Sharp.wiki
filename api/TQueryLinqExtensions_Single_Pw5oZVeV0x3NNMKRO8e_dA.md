#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryLinqExtensions](TQueryLinqExtensions 'DbEasyConnect.TQueryLinqExtensions')
## TQueryLinqExtensions.Single&lt;Table&gt;(DbEcExtended&lt;Table&gt;) Method
Returning the only record of the TQuery recordset, and throws an exception if there is not exactly one record. 
```csharp
public static Table Single<Table>(this DbEasyConnect.DbEcExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_DbEcExtended_Table_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEcExtended&lt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')[Table](TQueryLinqExtensions_Single_Pw5oZVeV0x3NNMKRO8e_dA#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table 'DbEasyConnect.TQueryLinqExtensions.Single&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;).Table')[&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')  
An [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;') to apply the predicate to.
  
#### Returns
[Table](TQueryLinqExtensions_Single_Pw5oZVeV0x3NNMKRO8e_dA#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table 'DbEasyConnect.TQueryLinqExtensions.Single&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;).Table')  
The single record in the TQuery recordset.
