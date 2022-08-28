#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryLinqExtensions](TQueryLinqExtensions 'DbEasyConnect.TQueryLinqExtensions')
## TQueryLinqExtensions.Top&lt;Table&gt;(DbEc&lt;Table&gt;, int) Method
Returns a specified number of contiguous records from the start of a TQuery recordset.
```csharp
public static DbEasyConnect.DbEc<Table> Top<Table>(this DbEasyConnect.DbEc<Table> tQuery, int count);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Top_Table_(Dapper_TQuery_DbEc_Table__int)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Top_Table_(Dapper_TQuery_DbEc_Table__int)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryLinqExtensions_Top_57rHqzstXaL699Chbj0blw#Dapper_TQuery_TQueryLinqExtensions_Top_Table_(Dapper_TQuery_DbEc_Table__int)_Table 'DbEasyConnect.TQueryLinqExtensions.Top&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, int).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') that contains the queryable table to apply the predicate to.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Top_Table_(Dapper_TQuery_DbEc_Table__int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of records to return.
  
#### Returns
[DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryLinqExtensions_Top_57rHqzstXaL699Chbj0blw#Dapper_TQuery_TQueryLinqExtensions_Top_Table_(Dapper_TQuery_DbEc_Table__int)_Table 'DbEasyConnect.TQueryLinqExtensions.Top&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, int).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') that contains the specified number of records from
            the start of TQuery recordset.
