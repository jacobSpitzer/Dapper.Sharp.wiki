#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryLinqExtensions](kJCAWyK18vS6AbJYP2iqew.md 'Dapper.TQuery.TQueryLinqExtensions')
## TQueryLinqExtensions.Any&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Determines whether a TQuery recordset contains any records.  
```csharp
public static Dapper.TQuery.TQueryableBool<Table> Any<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.  
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](nodrQ5mkZ54NC1ZHkE3VFQ.md#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
The [TQueryableExtended&lt;T&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to check for emptiness.  
  
#### Returns
[Dapper.TQuery.TQueryableBool&lt;](KLhYIS5HT4ubX17diYvOig.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;')[Table](nodrQ5mkZ54NC1ZHkE3VFQ.md#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](KLhYIS5HT4ubX17diYvOig.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;')  
An [TQueryableBool&lt;T&gt;](KLhYIS5HT4ubX17diYvOig.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;') instance, which the SQL command will return  
true if the TQuery recordset contains any records; otherwise, false.  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
TQuery is null.  
