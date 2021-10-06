#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryLinqExtensions](TQueryLinqExtensions.md 'Dapper.TQuery.TQueryLinqExtensions')
## TQueryLinqExtensions.Single&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Returning the only record of the TQuery recordset, and throws an exception if there is not exactly one record.   
```csharp
public static Table Single<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions_Single_Pw5oZVeV0x3NNMKRO8e_dA.md#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to apply the predicate to.  
  
#### Returns
[Table](TQueryLinqExtensions_Single_Pw5oZVeV0x3NNMKRO8e_dA.md#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')  
The single record in the TQuery recordset.  
