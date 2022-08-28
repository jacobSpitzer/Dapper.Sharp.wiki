#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryLinqExtensions](TQueryLinqExtensions 'DbEasyConnect.TQueryLinqExtensions')
## TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(DbEc&lt;Table&gt;) Method
Returning the only record of the TQuery recordset, or NULL if no such record is found, and throws an exception if there is not exactly one record. 
```csharp
public static Table SingleOrDefault<Table>(this DbEasyConnect.DbEc<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_DbEc_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_DbEc_Table_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryLinqExtensions_SingleOrDefault_7_4U+m7e5t9h6tWnoAGUJQ#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_DbEc_Table_)_Table 'DbEasyConnect.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') to apply the predicate to.
  
#### Returns
[Table](TQueryLinqExtensions_SingleOrDefault_7_4U+m7e5t9h6tWnoAGUJQ#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_DbEc_Table_)_Table 'DbEasyConnect.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;).Table')  
NULL if TQuery recordset is empty or if no record found; otherwise, the single record in TQuery recordset.
