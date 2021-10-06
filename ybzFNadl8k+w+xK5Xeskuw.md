#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryLinqExtensions](kJCAWyK18vS6AbJYP2iqew.md 'Dapper.TQuery.TQueryLinqExtensions')
## TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset, or NULL if no record is found.   
```csharp
public static Table FirstOrDefault<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](ybzFNadl8k+w+xK5Xeskuw.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;').  
  
#### Returns
[Table](ybzFNadl8k+w+xK5Xeskuw.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')  
NULL if TQuery recordset is empty or if no record is found; otherwise, the first record in TQuery recordset.  
