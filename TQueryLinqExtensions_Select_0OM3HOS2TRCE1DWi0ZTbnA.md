#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryLinqExtensions](TQueryLinqExtensions.md 'Dapper.TQuery.TQueryLinqExtensions')
## TQueryLinqExtensions.Select&lt;Table,TResult&gt;(TQueryableOrder&lt;Table&gt;, Expression&lt;Func&lt;Table,TResult&gt;&gt;) Method
Projects the TQuery recordset into a new form of a result table by selecting specific columns or calculations to retrieve from the table.  
```csharp
public static Dapper.TQuery.TQueryableSelect<Table> Select<Table,TResult>(this Dapper.TQuery.TQueryableOrder<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,TResult>> selector);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_TResult'></a>
`TResult`  
The new form type of the fields and calculations returned by selector.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableOrder&lt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')[Table](TQueryLinqExtensions_Select_0OM3HOS2TRCE1DWi0ZTbnA.md#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).Table')[&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
An [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') that contains an ordered queryable table to retrieve the new result type.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_selector'></a>
`selector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions_Select_0OM3HOS2TRCE1DWi0ZTbnA.md#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TResult](TQueryLinqExtensions_Select_0OM3HOS2TRCE1DWi0ZTbnA.md#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_TResult 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).TResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
An selection of the columns or calculations to be retrieved from the TQuery recordset.  
Example: tQuery.(x=> new { FullName = x.FirstName + x.LastName, Id = x.Id, AfterTax = x.Total * 1.15 });  
  
#### Returns
[Dapper.TQuery.TQueryableSelect&lt;](TQueryableSelect_T_.md 'Dapper.TQuery.TQueryableSelect&lt;T&gt;')[Table](TQueryLinqExtensions_Select_0OM3HOS2TRCE1DWi0ZTbnA.md#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).Table')[&gt;](TQueryableSelect_T_.md 'Dapper.TQuery.TQueryableSelect&lt;T&gt;')  
An [TQueryableSelect&lt;T&gt;](TQueryableSelect_T_.md 'Dapper.TQuery.TQueryableSelect&lt;T&gt;') whose records are projected into a new form of a record result.  
