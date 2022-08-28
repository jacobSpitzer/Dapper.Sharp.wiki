#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryLinqExtensions](TQueryLinqExtensions 'DbEasyConnect.TQueryLinqExtensions')
## TQueryLinqExtensions.Select&lt;Table,TResult&gt;(DbEcOrder&lt;Table&gt;, Expression&lt;Func&lt;Table,TResult&gt;&gt;) Method
Projects the TQuery recordset into a new form of a result table by selecting specific columns or calculations to retrieve from the table.
```csharp
public static DbEasyConnect.DbEcSelect<Table> Select<Table,TResult>(this DbEasyConnect.DbEcOrder<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,TResult>> selector);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_DbEcOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_DbEcOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_TResult'></a>
`TResult`  
The new form type of the fields and calculations returned by selector.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_DbEcOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEcOrder&lt;](DbEcOrder_T_ 'DbEasyConnect.DbEcOrder&lt;T&gt;')[Table](TQueryLinqExtensions_Select_0OM3HOS2TRCE1DWi0ZTbnA#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_DbEcOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table 'DbEasyConnect.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(DbEasyConnect.DbEcOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).Table')[&gt;](DbEcOrder_T_ 'DbEasyConnect.DbEcOrder&lt;T&gt;')  
An [DbEcOrder&lt;T&gt;](DbEcOrder_T_ 'DbEasyConnect.DbEcOrder&lt;T&gt;') that contains an ordered queryable table to retrieve the new result type.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_DbEcOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_selector'></a>
`selector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions_Select_0OM3HOS2TRCE1DWi0ZTbnA#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_DbEcOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table 'DbEasyConnect.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(DbEasyConnect.DbEcOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TResult](TQueryLinqExtensions_Select_0OM3HOS2TRCE1DWi0ZTbnA#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_DbEcOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_TResult 'DbEasyConnect.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(DbEasyConnect.DbEcOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).TResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
An selection of the columns or calculations to be retrieved from the TQuery recordset.
Example: tQuery.(x=> new { FullName = x.FirstName + x.LastName, Id = x.Id, AfterTax = x.Total * 1.15 });
  
#### Returns
[DbEasyConnect.DbEcSelect&lt;](DbEcSelect_T_ 'DbEasyConnect.DbEcSelect&lt;T&gt;')[Table](TQueryLinqExtensions_Select_0OM3HOS2TRCE1DWi0ZTbnA#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_DbEcOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table 'DbEasyConnect.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(DbEasyConnect.DbEcOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).Table')[&gt;](DbEcSelect_T_ 'DbEasyConnect.DbEcSelect&lt;T&gt;')  
An [DbEcSelect&lt;T&gt;](DbEcSelect_T_ 'DbEasyConnect.DbEcSelect&lt;T&gt;') whose records are projected into a new form of a record result.
