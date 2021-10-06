#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryLinqExtensions](TQueryLinqExtensions.md 'Dapper.TQuery.TQueryLinqExtensions')
## TQueryLinqExtensions.ThenByDescending&lt;Table,TKey&gt;(TQueryableOrder&lt;Table&gt;, Expression&lt;Func&lt;Table,TKey&gt;&gt;) Method
Performs a subsequent ordering of a TQuery recordset in descending order according to a key.  
```csharp
public static Dapper.TQuery.TQueryableOrder<Table> ThenByDescending<Table,TKey>(this Dapper.TQuery.TQueryableOrder<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,TKey>> keySelector);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_TKey'></a>
`TKey`  
The type of the key returned by the function that is represented by keySelector.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableOrder&lt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')[Table](TQueryLinqExtensions_ThenByDescending_ndGrXYg0oLUYUcUOr+6bDw.md#Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'Dapper.TQuery.TQueryLinqExtensions.ThenByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
An [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') that contains the ordered queryable table to apply the subsequent order predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_keySelector'></a>
`keySelector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions_ThenByDescending_ndGrXYg0oLUYUcUOr+6bDw.md#Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'Dapper.TQuery.TQueryLinqExtensions.ThenByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TKey](TQueryLinqExtensions_ThenByDescending_ndGrXYg0oLUYUcUOr+6bDw.md#Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_TKey 'Dapper.TQuery.TQueryLinqExtensions.ThenByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).TKey')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to extract a field from an TQuery recordset
  
#### Returns
[Dapper.TQuery.TQueryableOrder&lt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')[Table](TQueryLinqExtensions_ThenByDescending_ndGrXYg0oLUYUcUOr+6bDw.md#Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'Dapper.TQuery.TQueryLinqExtensions.ThenByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
An [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') whose records are sorted according to a key.
