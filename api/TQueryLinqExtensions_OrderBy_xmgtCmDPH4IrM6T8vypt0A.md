#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryLinqExtensions](TQueryLinqExtensions 'DbEasyConnect.TQueryLinqExtensions')
## TQueryLinqExtensions.OrderBy&lt;Table,TKey&gt;(DbEc&lt;Table&gt;, Expression&lt;Func&lt;Table,TKey&gt;&gt;) Method
Sorts the records of a TQuery recordset in ascending order according to a key.
```csharp
public static DbEasyConnect.DbEcOrder<Table> OrderBy<Table,TKey>(this DbEasyConnect.DbEc<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,TKey>> keySelector);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_TKey'></a>
`TKey`  
The type of the key returned by the function that is represented by keySelector.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryLinqExtensions_OrderBy_xmgtCmDPH4IrM6T8vypt0A#Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'DbEasyConnect.TQueryLinqExtensions.OrderBy&lt;Table,TKey&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') that contains the queryable table to apply the order predicate to.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_keySelector'></a>
`keySelector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions_OrderBy_xmgtCmDPH4IrM6T8vypt0A#Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'DbEasyConnect.TQueryLinqExtensions.OrderBy&lt;Table,TKey&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TKey](TQueryLinqExtensions_OrderBy_xmgtCmDPH4IrM6T8vypt0A#Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_TKey 'DbEasyConnect.TQueryLinqExtensions.OrderBy&lt;Table,TKey&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).TKey')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to extract a field from an TQuery recordset
  
#### Returns
[DbEasyConnect.DbEcOrder&lt;](DbEcOrder_T_ 'DbEasyConnect.DbEcOrder&lt;T&gt;')[Table](TQueryLinqExtensions_OrderBy_xmgtCmDPH4IrM6T8vypt0A#Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'DbEasyConnect.TQueryLinqExtensions.OrderBy&lt;Table,TKey&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[&gt;](DbEcOrder_T_ 'DbEasyConnect.DbEcOrder&lt;T&gt;')  
An [DbEcOrder&lt;T&gt;](DbEcOrder_T_ 'DbEasyConnect.DbEcOrder&lt;T&gt;') whose records are sorted according to a key.
