#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryLinqExtensions](TQueryLinqExtensions.md 'Dapper.TQuery.TQueryLinqExtensions')
## TQueryLinqExtensions.Any&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Determines whether any record of a TQuery recordset satisfy a condition.  
```csharp
public static Dapper.TQuery.TQueryableBool<Table> Any<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.  
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions_Any_BYOpoBV9TOaKOsVDYLQKOw.md#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions_Any_BYOpoBV9TOaKOsVDYLQKOw.md#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[Dapper.TQuery.TQueryableBool&lt;](TQueryableBool_T_.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;')[Table](TQueryLinqExtensions_Any_BYOpoBV9TOaKOsVDYLQKOw.md#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryableBool_T_.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;')  
An [TQueryableBool&lt;T&gt;](TQueryableBool_T_.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;') instance, which the SQL command will return true if the TQuery recordset is not empty and at least one of its records passes  
the test in the specified predicate; otherwise, false.  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
TQuery or predicate is null.  
