#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryLinqExtensions](TQueryLinqExtensions 'DbEasyConnect.TQueryLinqExtensions')
## TQueryLinqExtensions.Where&lt;Table&gt;(DbEc&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Filters a TQuery recordset based on a predicate.
```csharp
public static DbEasyConnect.DbEc<Table> Where<Table>(this DbEasyConnect.DbEc<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Where_Table_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Where_Table_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryLinqExtensions_Where_FnaznADf1DajZqmPeCp_YA#Dapper_TQuery_TQueryLinqExtensions_Where_Table_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'DbEasyConnect.TQueryLinqExtensions.Where&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') that contains the queryable table to apply the predicate to.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Where_Table_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions_Where_FnaznADf1DajZqmPeCp_YA#Dapper_TQuery_TQueryLinqExtensions_Where_Table_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'DbEasyConnect.TQueryLinqExtensions.Where&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each element for a condition.
  
#### Returns
[DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryLinqExtensions_Where_FnaznADf1DajZqmPeCp_YA#Dapper_TQuery_TQueryLinqExtensions_Where_Table_(Dapper_TQuery_DbEc_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'DbEasyConnect.TQueryLinqExtensions.Where&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') that contains records from the input sequence that
satisfy the condition specified by predicate.
