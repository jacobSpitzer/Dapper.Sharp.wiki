#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryLinqExtensions](TQueryLinqExtensions.md 'Dapper.TQuery.TQueryLinqExtensions')
## TQueryLinqExtensions.First&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset.  
```csharp
public static Table First<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions_First_hoIFS7jvMY_BtFRlXek+SA.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;').  
  
#### Returns
[Table](TQueryLinqExtensions_First_hoIFS7jvMY_BtFRlXek+SA.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')  
The first record in the TQuery recordset.  
