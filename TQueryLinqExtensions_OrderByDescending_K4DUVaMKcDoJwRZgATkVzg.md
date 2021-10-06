#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryLinqExtensions](TQueryLinqExtensions.md 'Dapper.TQuery.TQueryLinqExtensions')
## TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(TQueryable&lt;Table&gt;, Func&lt;Table,TKey&gt;) Method
Sorts the records of a TQuery recordset in descending order according to a key.  
```csharp
public static Dapper.TQuery.TQueryableOrder<Table> OrderByDescending<Table,TKey>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Func<Table,TKey> keySelector);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_TKey'></a>
`TKey`  
The type of the key returned by the function that is represented by keySelector.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions_OrderByDescending_K4DUVaMKcDoJwRZgATkVzg.md#Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_Table 'Dapper.TQuery.TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Func&lt;Table,TKey&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the queryable table to apply the order predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_keySelector'></a>
`keySelector` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions_OrderByDescending_K4DUVaMKcDoJwRZgATkVzg.md#Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_Table 'Dapper.TQuery.TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Func&lt;Table,TKey&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TKey](TQueryLinqExtensions_OrderByDescending_K4DUVaMKcDoJwRZgATkVzg.md#Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_TKey 'Dapper.TQuery.TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Func&lt;Table,TKey&gt;).TKey')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
A function to extract a field from an TQuery recordset
  
#### Returns
[Dapper.TQuery.TQueryableOrder&lt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')[Table](TQueryLinqExtensions_OrderByDescending_K4DUVaMKcDoJwRZgATkVzg.md#Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_Table 'Dapper.TQuery.TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Func&lt;Table,TKey&gt;).Table')[&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
An [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') whose records are sorted according to a key.
