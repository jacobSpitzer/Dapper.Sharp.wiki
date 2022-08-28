#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryLinqExtensions](TQueryLinqExtensions 'DbEasyConnect.TQueryLinqExtensions')
## TQueryLinqExtensions.Any&lt;Table&gt;(DbEcExtended&lt;Table&gt;) Method
Determines whether a TQuery recordset contains any records.
```csharp
public static DbEasyConnect.DbEcBool<Table> Any<Table>(this DbEasyConnect.DbEcExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_DbEcExtended_Table_)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEcExtended&lt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')[Table](TQueryLinqExtensions_Any_nodrQ5mkZ54NC1ZHkE3VFQ#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table 'DbEasyConnect.TQueryLinqExtensions.Any&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;).Table')[&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')  
The [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;') to check for emptiness.
  
#### Returns
[DbEasyConnect.DbEcBool&lt;](DbEcBool_T_ 'DbEasyConnect.DbEcBool&lt;T&gt;')[Table](TQueryLinqExtensions_Any_nodrQ5mkZ54NC1ZHkE3VFQ#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_DbEcExtended_Table_)_Table 'DbEasyConnect.TQueryLinqExtensions.Any&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;).Table')[&gt;](DbEcBool_T_ 'DbEasyConnect.DbEcBool&lt;T&gt;')  
An [DbEcBool&lt;T&gt;](DbEcBool_T_ 'DbEasyConnect.DbEcBool&lt;T&gt;') instance, which the SQL command will return
true if the TQuery recordset contains any records; otherwise, false.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
TQuery is null.
