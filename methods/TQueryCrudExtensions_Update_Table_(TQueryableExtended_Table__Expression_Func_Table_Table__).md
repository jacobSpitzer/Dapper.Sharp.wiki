#### [Dapper.TQuery](Home 'Home')
### [Dapper.TQuery](Home#Dapper_TQuery 'Dapper.TQuery').[TQueryCrudExtensions](Home#Dapper_TQuery_TQueryCrudExtensions 'Dapper.TQuery.TQueryCrudExtensions')
## TQueryCrudExtensions.Update&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,Table&gt;&gt;) Method
Updates one or more columns on all records of the TQuery recordset to the database table by the predicate assignment(s).  
```csharp
public static Dapper.TQuery.TQueryableUpdate<Table> Update<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,Table>> assignment);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](Home#Dapper_TQuery_TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryCrudExtensions_Update_Table_(TQueryableExtended_Table__Expression_Func_Table_Table__)#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[&gt;](Home#Dapper_TQuery_TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](Home#Dapper_TQuery_TQueryableExtended_T_ 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to perform the update command.
  
<a name='Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_assignment'></a>
`assignment` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryCrudExtensions_Update_Table_(TQueryableExtended_Table__Expression_Func_Table_Table__)#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryCrudExtensions_Update_Table_(TQueryableExtended_Table__Expression_Func_Table_Table__)#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
The columns to be updated with their new value assignment.
Example: TQuery<Sample>().Update(x => new Sample { MyProperty = x.MyInteger + 5, MyString = null, MyBool = true, MyOtherString = "something" })
  
#### Returns
[Dapper.TQuery.TQueryableUpdate&lt;](Home#Dapper_TQuery_TQueryableUpdate_T_ 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;')[Table](TQueryCrudExtensions_Update_Table_(TQueryableExtended_Table__Expression_Func_Table_Table__)#Dapper_TQuery_TQueryCrudExtensions_Update_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_Table__)_Table 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;).Table')[&gt;](Home#Dapper_TQuery_TQueryableUpdate_T_ 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;')  
An [TQueryableUpdate&lt;T&gt;](Home#Dapper_TQuery_TQueryableUpdate_T_ 'Dapper.TQuery.TQueryableUpdate&lt;T&gt;') instance, which the SQL command will update records in the database, and [Execute()](TQueryExecute_T__Execute() 'Dapper.TQuery.TQueryExecute&lt;T&gt;.Execute()') will return the number of records updated successfully.
