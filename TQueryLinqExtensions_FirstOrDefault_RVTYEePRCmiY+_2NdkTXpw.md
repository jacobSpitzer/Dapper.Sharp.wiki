#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryLinqExtensions](TQueryLinqExtensions.md 'Dapper.TQuery.TQueryLinqExtensions')
## TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset, or NULL if no record is found.   
```csharp
public static Table FirstOrDefault<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions_FirstOrDefault_RVTYEePRCmiY+_2NdkTXpw.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;').  
  
#### Returns
[Table](TQueryLinqExtensions_FirstOrDefault_RVTYEePRCmiY+_2NdkTXpw.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')  
NULL if TQuery recordset is empty or if no record is found; otherwise, the first record in TQuery recordset.  
