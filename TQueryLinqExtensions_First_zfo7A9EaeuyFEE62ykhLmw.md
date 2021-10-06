#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryLinqExtensions](TQueryLinqExtensions.md 'Dapper.TQuery.TQueryLinqExtensions')
## TQueryLinqExtensions.First&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset that satisfies a specified condition.  
```csharp
public static Table First<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions_First_zfo7A9EaeuyFEE62ykhLmw.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions_First_zfo7A9EaeuyFEE62ykhLmw.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[Table](TQueryLinqExtensions_First_zfo7A9EaeuyFEE62ykhLmw.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')  
The first record in the TQuery recordset that passes the test in the specified predicate function.  
