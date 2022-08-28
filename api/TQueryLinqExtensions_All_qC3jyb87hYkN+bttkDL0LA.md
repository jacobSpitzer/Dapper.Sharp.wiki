#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryLinqExtensions](TQueryLinqExtensions 'DbEasyConnect.TQueryLinqExtensions')
## TQueryLinqExtensions.All&lt;Table&gt;(DbEcExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Determines whether all records of a TQuery recordset satisfy a condition.
```csharp
public static DbEasyConnect.DbEcBool<Table> All<Table>(this DbEasyConnect.DbEcExtended<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_DbEcExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_DbEcExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEcExtended&lt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')[Table](TQueryLinqExtensions_All_qC3jyb87hYkN+bttkDL0LA#Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_DbEcExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'DbEasyConnect.TQueryLinqExtensions.All&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')  
An [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;') to apply the predicate to.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_DbEcExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions_All_qC3jyb87hYkN+bttkDL0LA#Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_DbEcExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'DbEasyConnect.TQueryLinqExtensions.All&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.
  
#### Returns
[DbEasyConnect.DbEcBool&lt;](DbEcBool_T_ 'DbEasyConnect.DbEcBool&lt;T&gt;')[Table](TQueryLinqExtensions_All_qC3jyb87hYkN+bttkDL0LA#Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_DbEcExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'DbEasyConnect.TQueryLinqExtensions.All&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](DbEcBool_T_ 'DbEasyConnect.DbEcBool&lt;T&gt;')  
An [DbEcBool&lt;T&gt;](DbEcBool_T_ 'DbEasyConnect.DbEcBool&lt;T&gt;') instance, which the SQL command will return true if every record of the TQuery recordset passes the test in the specified
predicate, or if the recordset is empty; otherwise, false.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
TQuery or predicate is null.
