#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryLinqExtensions](TQueryLinqExtensions 'DbEasyConnect.TQueryLinqExtensions')
## TQueryLinqExtensions.Skip&lt;Table&gt;(DbEc&lt;Table&gt;, int) Method
Bypasses a specified number of records in a TQuery recordset and then returns the remaining records.
```csharp
public static DbEasyConnect.DbEc<Table> Skip<Table>(this DbEasyConnect.DbEc<Table> tQuery, int count);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_DbEc_Table__int)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_DbEc_Table__int)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryLinqExtensions_Skip_VMBKlF1hswfWuNOSiEY+YQ#Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_DbEc_Table__int)_Table 'DbEasyConnect.TQueryLinqExtensions.Skip&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, int).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') that contains the queryable table to apply the predicate to.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_DbEc_Table__int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of records to skip before returning the remaining records.
  
#### Returns
[DbEasyConnect.DbEc&lt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')[Table](TQueryLinqExtensions_Skip_VMBKlF1hswfWuNOSiEY+YQ#Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_DbEc_Table__int)_Table 'DbEasyConnect.TQueryLinqExtensions.Skip&lt;Table&gt;(DbEasyConnect.DbEc&lt;Table&gt;, int).Table')[&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') that contains records that occur after the specified 
            index in the TQuery recordset.
