#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](TQueryCrudExtensions.md 'Dapper.TQuery.TQueryCrudExtensions')
## TQueryCrudExtensions.Update&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,Table&gt;&gt;) Method
Updates one or more columns on all records of the TQuery recordset to the database table by the predicate assignment(s).    
```csharp
public static int Update<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,Table>> expression);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryCrudExtensions_Update_MMlny54ZnKx8yi2uhWw_iw.md#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to perform the update command.  
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_expression'></a>
`expression` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryCrudExtensions_Update_MMlny54ZnKx8yi2uhWw_iw.md#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryCrudExtensions_Update_MMlny54ZnKx8yi2uhWw_iw.md#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
The columns to be updated with their new value assignment.  
Example: TQuery<Sample>().Update(x => new Sample { MyProperty = x.MyInteger + 5, MyString = null, MyBool = true, MyOtherString = "something" })  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of records updated successfully.  
