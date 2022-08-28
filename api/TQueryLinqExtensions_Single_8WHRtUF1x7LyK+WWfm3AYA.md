#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryLinqExtensions](TQueryLinqExtensions 'DbEasyConnect.TQueryLinqExtensions')
## TQueryLinqExtensions.Single&lt;Table&gt;(DbEc&lt;Table&gt;) Method
Returning the only record of the TQuery recordset, and throws an exception if there is not exactly one record. 
```csharp
public static Table Single<Table>(this DbEasyConnect.DbEc<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_DbEc_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_DbEc_Table_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryLinqExtensions_Single_8WHRtUF1x7LyK+WWfm3AYA#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_DbEc_Table_)_Table 'DbEasyConnect.TQueryLinqExtensions.Single&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') to apply the predicate to.
  
#### Returns
[Table](TQueryLinqExtensions_Single_8WHRtUF1x7LyK+WWfm3AYA#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_DbEc_Table_)_Table 'DbEasyConnect.TQueryLinqExtensions.Single&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;).Table')  
The single record in the TQuery recordset.
