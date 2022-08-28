#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryLinqExtensions](TQueryLinqExtensions 'DbEasyConnect.TQueryLinqExtensions')
## TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(DbEc&lt;Table&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset, or NULL if no record is found. 
```csharp
public static Table FirstOrDefault<Table>(this DbEasyConnect.DbEc<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_DbEc_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_DbEc_Table_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryLinqExtensions_FirstOrDefault_ybzFNadl8k+w+xK5Xeskuw#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_DbEc_Table_)_Table 'DbEasyConnect.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;').
  
#### Returns
[Table](TQueryLinqExtensions_FirstOrDefault_ybzFNadl8k+w+xK5Xeskuw#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_DbEc_Table_)_Table 'DbEasyConnect.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;).Table')  
NULL if TQuery recordset is empty or if no record is found; otherwise, the first record in TQuery recordset.
