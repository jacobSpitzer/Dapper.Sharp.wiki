#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryLinqExtensions](TQueryLinqExtensions.md 'Dapper.TQuery.TQueryLinqExtensions')
## TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Returning the only record of the TQuery recordset, or NULL if no such record is found, and throws an exception if there is not exactly one record.   
```csharp
public static Table SingleOrDefault<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions_SingleOrDefault_7_4U+m7e5t9h6tWnoAGUJQ.md#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to apply the predicate to.  
  
#### Returns
[Table](TQueryLinqExtensions_SingleOrDefault_7_4U+m7e5t9h6tWnoAGUJQ.md#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')  
NULL if TQuery recordset is empty or if no record found; otherwise, the single record in TQuery recordset.  
