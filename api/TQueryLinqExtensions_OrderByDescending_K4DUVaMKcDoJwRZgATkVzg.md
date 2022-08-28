#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryLinqExtensions](TQueryLinqExtensions 'DbEasyConnect.TQueryLinqExtensions')
## TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(DbEc&lt;Table&gt;, Func&lt;Table,TKey&gt;) Method
Sorts the records of a TQuery recordset in descending order according to a key.
```csharp
public static DbEasyConnect.DbEcOrder<Table> OrderByDescending<Table,TKey>(this DbEasyConnect.DbEc<Table> tQuery, System.Func<Table,TKey> keySelector);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Func_Table_TKey_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Func_Table_TKey_)_TKey'></a>
`TKey`  
The type of the key returned by the function that is represented by keySelector.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Func_Table_TKey_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryLinqExtensions_OrderByDescending_K4DUVaMKcDoJwRZgATkVzg#Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Func_Table_TKey_)_Table 'DbEasyConnect.TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Func&lt;Table,TKey&gt;).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') that contains the queryable table to apply the order predicate to.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Func_Table_TKey_)_keySelector'></a>
`keySelector` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions_OrderByDescending_K4DUVaMKcDoJwRZgATkVzg#Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Func_Table_TKey_)_Table 'DbEasyConnect.TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Func&lt;Table,TKey&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TKey](TQueryLinqExtensions_OrderByDescending_K4DUVaMKcDoJwRZgATkVzg#Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Func_Table_TKey_)_TKey 'DbEasyConnect.TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Func&lt;Table,TKey&gt;).TKey')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
A function to extract a field from an TQuery recordset
  
#### Returns
[DbEasyConnect.DbEcOrder&lt;](DbEcOrder_T_ 'DbEasyConnect.DbEcOrder&lt;T&gt;')[Table](TQueryLinqExtensions_OrderByDescending_K4DUVaMKcDoJwRZgATkVzg#Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Func_Table_TKey_)_Table 'DbEasyConnect.TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Func&lt;Table,TKey&gt;).Table')[&gt;](DbEcOrder_T_ 'DbEasyConnect.DbEcOrder&lt;T&gt;')  
An [DbEcOrder&lt;T&gt;](DbEcOrder_T_ 'DbEasyConnect.DbEcOrder&lt;T&gt;') whose records are sorted according to a key.
