#### [Dapper.TQuery](Home.md 'Home')
### [Dapper.TQuery](Home.md#Dapper_TQuery 'Dapper.TQuery')
## TQueryLinqExtensions Class
Use [Dapper](https://www.nuget.org/packages/Dapper/ 'https://www.nuget.org/packages/Dapper/') with most of [Linq](https://docs.microsoft.com/en-us/dotnet/api/system.linq 'https://docs.microsoft.com/en-us/dotnet/api/system.linq') methods as an  
[System.Linq.IQueryable](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable 'System.Linq.IQueryable') object without downloading the records. [Dapper.NET and IQueryable
            issue](https://stackoverflow.com/q/27563096/6509536 'https://stackoverflow.com/q/27563096/6509536').  
```csharp
public static class TQueryLinqExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryLinqExtensions  
### Methods
<a name='Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)'></a>
## TQueryLinqExtensions.All&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Determines whether all records of a TQuery recordset satisfy a condition.  
```csharp
public static bool All<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.  
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.All&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.All&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if every record of the TQuery recordset passes the test in the specified  
predicate, or if the recordset is empty; otherwise, false.  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
TQuery or predicate is null.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)'></a>
## TQueryLinqExtensions.All&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Determines whether all records of a TQuery recordset satisfy a condition.  
```csharp
public static Dapper.TQuery.TQueryableBool<Table> All<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.  
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.All&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.All&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[Dapper.TQuery.TQueryableBool&lt;](TQueryableBool_T_.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_All_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.All&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryableBool_T_.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;')  
An [TQueryableBool&lt;T&gt;](TQueryableBool_T_.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;') instance, which the SQL command will return true if every record of the TQuery recordset passes the test in the specified  
predicate, or if the recordset is empty; otherwise, false.  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
TQuery or predicate is null.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryLinqExtensions.Any&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Determines whether a TQuery recordset contains any records.  
```csharp
public static bool Any<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.  
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
The [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to check for emptiness.  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the TQuery recordset contains any records; otherwise, false.  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
TQuery is null.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)'></a>
## TQueryLinqExtensions.Any&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Determines whether any record of a TQuery recordset satisfy a condition.  
```csharp
public static bool Any<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.  
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the TQuery recordset is not empty and at least one of its records passes  
the test in the specified predicate; otherwise, false.  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
TQuery or predicate is null.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table_)'></a>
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
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
The [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to check for emptiness.  
  
#### Returns
[Dapper.TQuery.TQueryableBool&lt;](TQueryableBool_T_.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableBool_T_.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;')  
An [TQueryableBool&lt;T&gt;](TQueryableBool_T_.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;') instance, which the SQL command will return  
true if the TQuery recordset contains any records; otherwise, false.  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
TQuery is null.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)'></a>
## TQueryLinqExtensions.Any&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Determines whether any record of a TQuery recordset satisfy a condition.  
```csharp
public static Dapper.TQuery.TQueryableBool<Table> Any<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.  
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[Dapper.TQuery.TQueryableBool&lt;](TQueryableBool_T_.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Any_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Any&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryableBool_T_.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;')  
An [TQueryableBool&lt;T&gt;](TQueryableBool_T_.md 'Dapper.TQuery.TQueryableBool&lt;T&gt;') instance, which the SQL command will return true if the TQuery recordset is not empty and at least one of its records passes  
the test in the specified predicate; otherwise, false.  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
TQuery or predicate is null.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Bottom_Table_(Dapper_TQuery_TQueryable_Table__int)'></a>
## TQueryLinqExtensions.Bottom&lt;Table&gt;(TQueryable&lt;Table&gt;, int) Method
Returns a specified number of contiguous records from the end of a TQuery recordset.  
```csharp
public static Dapper.TQuery.TQueryable<Table> Bottom<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, int count);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Bottom_Table_(Dapper_TQuery_TQueryable_Table__int)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Bottom_Table_(Dapper_TQuery_TQueryable_Table__int)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Bottom_Table_(Dapper_TQuery_TQueryable_Table__int)_Table 'Dapper.TQuery.TQueryLinqExtensions.Bottom&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the queryable table to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Bottom_Table_(Dapper_TQuery_TQueryable_Table__int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of records to return.
  
#### Returns
[Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Bottom_Table_(Dapper_TQuery_TQueryable_Table__int)_Table 'Dapper.TQuery.TQueryLinqExtensions.Bottom&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the specified number of records from  
            the end of TQuery recordset.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryLinqExtensions.First&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset.  
```csharp
public static Table First<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;').  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')  
The first record in the TQuery recordset.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)'></a>
## TQueryLinqExtensions.First&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset that satisfies a specified condition.  
```csharp
public static Table First<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')  
The first record in the TQuery recordset that passes the test in the specified predicate function.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table_)'></a>
## TQueryLinqExtensions.First&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset.  
```csharp
public static Table First<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;').  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')  
The first record in the TQuery recordset.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)'></a>
## TQueryLinqExtensions.First&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset that satisfies a specified condition.  
```csharp
public static Table First<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_First_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.First&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')  
The first record in the TQuery recordset that passes the test in the specified predicate function.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset, or NULL if no record is found.   
```csharp
public static Table FirstOrDefault<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;').  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')  
NULL if TQuery recordset is empty or if no record is found; otherwise, the first record in TQuery recordset.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)'></a>
## TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset that satisfies a specified condition, or NULL if no such record is found.   
```csharp
public static Table FirstOrDefault<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')  
NULL if TQuery recordset is empty or if no record passes the test specified  
by predicate; otherwise, the first record in TQuery recordset that passes the test specified  
by predicate.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)'></a>
## TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset, or NULL if no record is found.   
```csharp
public static Table FirstOrDefault<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;').  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')  
NULL if TQuery recordset is empty or if no record is found; otherwise, the first record in TQuery recordset.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)'></a>
## TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Executes a single-row query, returning the first record of the TQuery recordset that satisfies a specified condition, or NULL if no such record is found.   
```csharp
public static Table FirstOrDefault<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_FirstOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')  
NULL if TQuery recordset is empty or if no record passes the test specified  
by predicate; otherwise, the first record in TQuery recordset that passes the test specified  
by predicate.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)'></a>
## TQueryLinqExtensions.Join&lt;TOuter,TInner,TKey,TResult&gt;(TQueryable&lt;TOuter&gt;, TQueryable&lt;TInner&gt;, Expression&lt;Func&lt;TOuter,TKey&gt;&gt;, Expression&lt;Func&lt;TInner,TKey&gt;&gt;, Expression&lt;Func&lt;TOuter,TInner,TResult&gt;&gt;, JoinType) Method
Correlates the records of two TQuery recordsets based on matching keys.  
```csharp
public static Dapper.TQuery.TQueryable<TResult> Join<TOuter,TInner,TKey,TResult>(this Dapper.TQuery.TQueryable<TOuter> outer, Dapper.TQuery.TQueryable<TInner> inner, System.Linq.Expressions.Expression<System.Func<TOuter,TKey>> outerKeySelector, System.Linq.Expressions.Expression<System.Func<TInner,TKey>> innerKeySelector, System.Linq.Expressions.Expression<System.Func<TOuter,TInner,TResult>> resultSelector, Dapper.TQuery.JoinType joinType=Dapper.TQuery.JoinType.InnerJoin);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TOuter'></a>
`TOuter`  
The table type of the records of the first table.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TInner'></a>
`TInner`  
The table type of the records of the second/joined table.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TKey'></a>
`TKey`  
The type of the keys returned by the key selector functions.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TResult'></a>
`TResult`  
The type of the result records.  
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_outer'></a>
`outer` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[TOuter](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TOuter 'Dapper.TQuery.TQueryLinqExtensions.Join&lt;TOuter,TInner,TKey,TResult&gt;(Dapper.TQuery.TQueryable&lt;TOuter&gt;, Dapper.TQuery.TQueryable&lt;TInner&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TInner,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TInner,TResult&gt;&gt;, Dapper.TQuery.JoinType).TOuter')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
The first [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') TQuery recordset to join.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_inner'></a>
`inner` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[TInner](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TInner 'Dapper.TQuery.TQueryLinqExtensions.Join&lt;TOuter,TInner,TKey,TResult&gt;(Dapper.TQuery.TQueryable&lt;TOuter&gt;, Dapper.TQuery.TQueryable&lt;TInner&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TInner,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TInner,TResult&gt;&gt;, Dapper.TQuery.JoinType).TInner')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
The second [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') TQuery recordset to join to the first TQuery recordset.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_outerKeySelector'></a>
`outerKeySelector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TOuter](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TOuter 'Dapper.TQuery.TQueryLinqExtensions.Join&lt;TOuter,TInner,TKey,TResult&gt;(Dapper.TQuery.TQueryable&lt;TOuter&gt;, Dapper.TQuery.TQueryable&lt;TInner&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TInner,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TInner,TResult&gt;&gt;, Dapper.TQuery.JoinType).TOuter')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TKey](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TKey 'Dapper.TQuery.TQueryLinqExtensions.Join&lt;TOuter,TInner,TKey,TResult&gt;(Dapper.TQuery.TQueryable&lt;TOuter&gt;, Dapper.TQuery.TQueryable&lt;TInner&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TInner,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TInner,TResult&gt;&gt;, Dapper.TQuery.JoinType).TKey')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to extract the join key from each record of the first recordset.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_innerKeySelector'></a>
`innerKeySelector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TInner](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TInner 'Dapper.TQuery.TQueryLinqExtensions.Join&lt;TOuter,TInner,TKey,TResult&gt;(Dapper.TQuery.TQueryable&lt;TOuter&gt;, Dapper.TQuery.TQueryable&lt;TInner&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TInner,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TInner,TResult&gt;&gt;, Dapper.TQuery.JoinType).TInner')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TKey](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TKey 'Dapper.TQuery.TQueryLinqExtensions.Join&lt;TOuter,TInner,TKey,TResult&gt;(Dapper.TQuery.TQueryable&lt;TOuter&gt;, Dapper.TQuery.TQueryable&lt;TInner&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TInner,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TInner,TResult&gt;&gt;, Dapper.TQuery.JoinType).TKey')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to extract the join key from each record of the second recordset.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_resultSelector'></a>
`resultSelector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[TOuter](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TOuter 'Dapper.TQuery.TQueryLinqExtensions.Join&lt;TOuter,TInner,TKey,TResult&gt;(Dapper.TQuery.TQueryable&lt;TOuter&gt;, Dapper.TQuery.TQueryable&lt;TInner&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TInner,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TInner,TResult&gt;&gt;, Dapper.TQuery.JoinType).TOuter')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[TInner](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TInner 'Dapper.TQuery.TQueryLinqExtensions.Join&lt;TOuter,TInner,TKey,TResult&gt;(Dapper.TQuery.TQueryable&lt;TOuter&gt;, Dapper.TQuery.TQueryable&lt;TInner&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TInner,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TInner,TResult&gt;&gt;, Dapper.TQuery.JoinType).TInner')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[TResult](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TResult 'Dapper.TQuery.TQueryLinqExtensions.Join&lt;TOuter,TInner,TKey,TResult&gt;(Dapper.TQuery.TQueryable&lt;TOuter&gt;, Dapper.TQuery.TQueryable&lt;TInner&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TInner,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TInner,TResult&gt;&gt;, Dapper.TQuery.JoinType).TResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to create a result record from two joined table records.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_joinType'></a>
`joinType` [JoinType](Home.md#Dapper_TQuery_JoinType 'Dapper.TQuery.JoinType')  
A join type selected by the Dapper.TQuery.JoinType enum. Available options: InnerJoin, LeftJoin, RightJoin, FullJoin. If no option is selected, The default will be InnerJoin.  
  
#### Returns
[Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[TResult](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Join_TOuter_TInner_TKey_TResult_(Dapper_TQuery_TQueryable_TOuter__Dapper_TQuery_TQueryable_TInner__System_Linq_Expressions_Expression_System_Func_TOuter_TKey___System_Linq_Expressions_Expression_System_Func_TInner_TKey___System_Linq_Expressions_Expression_System_Func_TOuter_TInner_TResult___Dapper_TQuery_JoinType)_TResult 'Dapper.TQuery.TQueryLinqExtensions.Join&lt;TOuter,TInner,TKey,TResult&gt;(Dapper.TQuery.TQueryable&lt;TOuter&gt;, Dapper.TQuery.TQueryable&lt;TInner&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TInner,TKey&gt;&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;TOuter,TInner,TResult&gt;&gt;, Dapper.TQuery.JoinType).TResult')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that has records of type TResult obtained by performing  
an inner join on two TQuery recordsets.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)'></a>
## TQueryLinqExtensions.OrderBy&lt;Table,TKey&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,TKey&gt;&gt;) Method
Sorts the records of a TQuery recordset in ascending order according to a key.  
```csharp
public static Dapper.TQuery.TQueryableOrder<Table> OrderBy<Table,TKey>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,TKey>> keySelector);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_TKey'></a>
`TKey`  
The type of the key returned by the function that is represented by keySelector.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'Dapper.TQuery.TQueryLinqExtensions.OrderBy&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the queryable table to apply the order predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_keySelector'></a>
`keySelector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'Dapper.TQuery.TQueryLinqExtensions.OrderBy&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TKey](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_TKey 'Dapper.TQuery.TQueryLinqExtensions.OrderBy&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).TKey')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to extract a field from an TQuery recordset
  
#### Returns
[Dapper.TQuery.TQueryableOrder&lt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_OrderBy_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'Dapper.TQuery.TQueryLinqExtensions.OrderBy&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
An [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') whose records are sorted according to a key.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)'></a>
## TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(TQueryable&lt;Table&gt;, Func&lt;Table,TKey&gt;) Method
Sorts the records of a TQuery recordset in descending order according to a key.  
```csharp
public static Dapper.TQuery.TQueryableOrder<Table> OrderByDescending<Table,TKey>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Func<Table,TKey> keySelector);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_TKey'></a>
`TKey`  
The type of the key returned by the function that is represented by keySelector.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_Table 'Dapper.TQuery.TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Func&lt;Table,TKey&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the queryable table to apply the order predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_keySelector'></a>
`keySelector` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_Table 'Dapper.TQuery.TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Func&lt;Table,TKey&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TKey](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_TKey 'Dapper.TQuery.TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Func&lt;Table,TKey&gt;).TKey')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
A function to extract a field from an TQuery recordset
  
#### Returns
[Dapper.TQuery.TQueryableOrder&lt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_OrderByDescending_Table_TKey_(Dapper_TQuery_TQueryable_Table__System_Func_Table_TKey_)_Table 'Dapper.TQuery.TQueryLinqExtensions.OrderByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Func&lt;Table,TKey&gt;).Table')[&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
An [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') whose records are sorted according to a key.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)'></a>
## TQueryLinqExtensions.Select&lt;Table,TResult&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,TResult&gt;&gt;) Method
Projects the TQuery recordset into a new form of a result table by selecting specific columns or calculations to retrieve from the table.  
```csharp
public static Dapper.TQuery.TQueryableSelect<Table> Select<Table,TResult>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,TResult>> selector);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_TResult'></a>
`TResult`  
The new form type of the fields and calculations returned by selector.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains an queryable table to retrieve the new result type.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_selector'></a>
`selector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TResult](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_TResult 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).TResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
An selection of the columns or calculations to be retrieved from the TQuery recordset.  
Example: tQuery.(x=> new { FullName = x.FirstName + x.LastName, Id = x.Id, AfterTax = x.Total * 1.15 });  
  
#### Returns
[Dapper.TQuery.TQueryableSelect&lt;](TQueryableSelect_T_.md 'Dapper.TQuery.TQueryableSelect&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).Table')[&gt;](TQueryableSelect_T_.md 'Dapper.TQuery.TQueryableSelect&lt;T&gt;')  
An [TQueryableSelect&lt;T&gt;](TQueryableSelect_T_.md 'Dapper.TQuery.TQueryableSelect&lt;T&gt;') whose records are projected into a new form of a record result.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)'></a>
## TQueryLinqExtensions.Select&lt;Table,TResult&gt;(TQueryableOrder&lt;Table&gt;, Expression&lt;Func&lt;Table,TResult&gt;&gt;) Method
Projects the TQuery recordset into a new form of a result table by selecting specific columns or calculations to retrieve from the table.  
```csharp
public static Dapper.TQuery.TQueryableSelect<Table> Select<Table,TResult>(this Dapper.TQuery.TQueryableOrder<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,TResult>> selector);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_TResult'></a>
`TResult`  
The new form type of the fields and calculations returned by selector.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableOrder&lt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).Table')[&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
An [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') that contains an ordered queryable table to retrieve the new result type.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_selector'></a>
`selector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TResult](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_TResult 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).TResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
An selection of the columns or calculations to be retrieved from the TQuery recordset.  
Example: tQuery.(x=> new { FullName = x.FirstName + x.LastName, Id = x.Id, AfterTax = x.Total * 1.15 });  
  
#### Returns
[Dapper.TQuery.TQueryableSelect&lt;](TQueryableSelect_T_.md 'Dapper.TQuery.TQueryableSelect&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Select_Table_TResult_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TResult__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Select&lt;Table,TResult&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TResult&gt;&gt;).Table')[&gt;](TQueryableSelect_T_.md 'Dapper.TQuery.TQueryableSelect&lt;T&gt;')  
An [TQueryableSelect&lt;T&gt;](TQueryableSelect_T_.md 'Dapper.TQuery.TQueryableSelect&lt;T&gt;') whose records are projected into a new form of a record result.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryLinqExtensions.Single&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Returning the only record of the TQuery recordset, and throws an exception if there is not exactly one record.   
```csharp
public static Table Single<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to apply the predicate to.  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')  
The single record in the TQuery recordset.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)'></a>
## TQueryLinqExtensions.Single&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Returning the only record of the TQuery recordset that satisfies a specified condition, and throws an exception if there is not exactly one record that satisfies the predicate function.   
```csharp
public static Table Single<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')  
The single record in the TQuery recordset that passes the test in the specified predicate function.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table_)'></a>
## TQueryLinqExtensions.Single&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Returning the only record of the TQuery recordset, and throws an exception if there is not exactly one record.   
```csharp
public static Table Single<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to apply the predicate to.  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')  
The single record in the TQuery recordset.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)'></a>
## TQueryLinqExtensions.Single&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Returning the only record of the TQuery recordset that satisfies a specified condition, and throws an exception if there is not exactly one record that satisfies the predicate function.   
```csharp
public static Table Single<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Single_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Single&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')  
The single record in the TQuery recordset that passes the test in the specified predicate function.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)'></a>
## TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(TQueryable&lt;Table&gt;) Method
Returning the only record of the TQuery recordset, or NULL if no such record is found, and throws an exception if there is not exactly one record.   
```csharp
public static Table SingleOrDefault<Table>(this Dapper.TQuery.TQueryable<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to apply the predicate to.  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;).Table')  
NULL if TQuery recordset is empty or if no record found; otherwise, the single record in TQuery recordset.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)'></a>
## TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Returning the only record of the TQuery recordset that satisfies a specified condition, or NULL if no such record is found, and throws an exception if there is not exactly one record that satisfies the predicate function.   
```csharp
public static Table SingleOrDefault<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')  
NULL if TQuery recordset is empty or if no record passes the test specified  
by predicate; otherwise, the single record in TQuery recordset that passes the test specified  
by predicate.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)'></a>
## TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(TQueryableExtended&lt;Table&gt;) Method
Returning the only record of the TQuery recordset, or NULL if no such record is found, and throws an exception if there is not exactly one record.   
```csharp
public static Table SingleOrDefault<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to apply the predicate to.  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table_)_Table 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;).Table')  
NULL if TQuery recordset is empty or if no record found; otherwise, the single record in TQuery recordset.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)'></a>
## TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Returning the only record of the TQuery recordset that satisfies a specified condition, or NULL if no such record is found, and throws an exception if there is not exactly one record that satisfies the predicate function.   
```csharp
public static Table SingleOrDefault<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each record for a condition.  
  
#### Returns
[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_SingleOrDefault_Table_(Dapper_TQuery_TQueryableExtended_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')  
NULL if TQuery recordset is empty or if no record passes the test specified  
by predicate; otherwise, the single record in TQuery recordset that passes the test specified  
by predicate.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_TQueryable_Table__int)'></a>
## TQueryLinqExtensions.Skip&lt;Table&gt;(TQueryable&lt;Table&gt;, int) Method
Bypasses a specified number of records in a TQuery recordset and then returns the remaining records.  
```csharp
public static Dapper.TQuery.TQueryable<Table> Skip<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, int count);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_TQueryable_Table__int)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_TQueryable_Table__int)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_TQueryable_Table__int)_Table 'Dapper.TQuery.TQueryLinqExtensions.Skip&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the queryable table to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_TQueryable_Table__int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of records to skip before returning the remaining records.
  
#### Returns
[Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Skip_Table_(Dapper_TQuery_TQueryable_Table__int)_Table 'Dapper.TQuery.TQueryLinqExtensions.Skip&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains records that occur after the specified   
            index in the TQuery recordset.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Take_Table_(Dapper_TQuery_TQueryable_Table__int)'></a>
## TQueryLinqExtensions.Take&lt;Table&gt;(TQueryable&lt;Table&gt;, int) Method
Returns a specified number of contiguous records from the start of a TQuery recordset.  
```csharp
public static Dapper.TQuery.TQueryable<Table> Take<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, int count);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Take_Table_(Dapper_TQuery_TQueryable_Table__int)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Take_Table_(Dapper_TQuery_TQueryable_Table__int)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Take_Table_(Dapper_TQuery_TQueryable_Table__int)_Table 'Dapper.TQuery.TQueryLinqExtensions.Take&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the queryable table to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Take_Table_(Dapper_TQuery_TQueryable_Table__int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of records to return.
  
#### Returns
[Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Take_Table_(Dapper_TQuery_TQueryable_Table__int)_Table 'Dapper.TQuery.TQueryLinqExtensions.Take&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the specified number of records from  
            the start of TQuery recordset.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenBy_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)'></a>
## TQueryLinqExtensions.ThenBy&lt;Table,TKey&gt;(TQueryableOrder&lt;Table&gt;, Expression&lt;Func&lt;Table,TKey&gt;&gt;) Method
Performs a subsequent ordering of a TQuery recordset in ascending order according to a key.  
```csharp
public static Dapper.TQuery.TQueryableOrder<Table> ThenBy<Table,TKey>(this Dapper.TQuery.TQueryableOrder<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,TKey>> keySelector);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenBy_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenBy_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_TKey'></a>
`TKey`  
The type of the key returned by the function that is represented by keySelector.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenBy_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableOrder&lt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_ThenBy_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'Dapper.TQuery.TQueryLinqExtensions.ThenBy&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
An [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') that contains the ordered queryable table to apply the subsequent order predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenBy_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_keySelector'></a>
`keySelector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_ThenBy_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'Dapper.TQuery.TQueryLinqExtensions.ThenBy&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TKey](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_ThenBy_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_TKey 'Dapper.TQuery.TQueryLinqExtensions.ThenBy&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).TKey')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to extract a field from an TQuery recordset
  
#### Returns
[Dapper.TQuery.TQueryableOrder&lt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_ThenBy_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'Dapper.TQuery.TQueryLinqExtensions.ThenBy&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
An [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') whose records are sorted according to a key.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)'></a>
## TQueryLinqExtensions.ThenByDescending&lt;Table,TKey&gt;(TQueryableOrder&lt;Table&gt;, Expression&lt;Func&lt;Table,TKey&gt;&gt;) Method
Performs a subsequent ordering of a TQuery recordset in descending order according to a key.  
```csharp
public static Dapper.TQuery.TQueryableOrder<Table> ThenByDescending<Table,TKey>(this Dapper.TQuery.TQueryableOrder<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,TKey>> keySelector);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_TKey'></a>
`TKey`  
The type of the key returned by the function that is represented by keySelector.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableOrder&lt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'Dapper.TQuery.TQueryLinqExtensions.ThenByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
An [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') that contains the ordered queryable table to apply the subsequent order predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_keySelector'></a>
`keySelector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'Dapper.TQuery.TQueryLinqExtensions.ThenByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TKey](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_TKey 'Dapper.TQuery.TQueryLinqExtensions.ThenByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).TKey')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to extract a field from an TQuery recordset
  
#### Returns
[Dapper.TQuery.TQueryableOrder&lt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_ThenByDescending_Table_TKey_(Dapper_TQuery_TQueryableOrder_Table__System_Linq_Expressions_Expression_System_Func_Table_TKey__)_Table 'Dapper.TQuery.TQueryLinqExtensions.ThenByDescending&lt;Table,TKey&gt;(Dapper.TQuery.TQueryableOrder&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,TKey&gt;&gt;).Table')[&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
An [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;') whose records are sorted according to a key.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Top_Table_(Dapper_TQuery_TQueryable_Table__int)'></a>
## TQueryLinqExtensions.Top&lt;Table&gt;(TQueryable&lt;Table&gt;, int) Method
Returns a specified number of contiguous records from the start of a TQuery recordset.  
```csharp
public static Dapper.TQuery.TQueryable<Table> Top<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, int count);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Top_Table_(Dapper_TQuery_TQueryable_Table__int)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Top_Table_(Dapper_TQuery_TQueryable_Table__int)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Top_Table_(Dapper_TQuery_TQueryable_Table__int)_Table 'Dapper.TQuery.TQueryLinqExtensions.Top&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the queryable table to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Top_Table_(Dapper_TQuery_TQueryable_Table__int)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of records to return.
  
#### Returns
[Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Top_Table_(Dapper_TQuery_TQueryable_Table__int)_Table 'Dapper.TQuery.TQueryLinqExtensions.Top&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, int).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the specified number of records from  
            the start of TQuery recordset.
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Where_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)'></a>
## TQueryLinqExtensions.Where&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,bool&gt;&gt;) Method
Filters a TQuery recordset based on a predicate.  
```csharp
public static Dapper.TQuery.TQueryable<Table> Where<Table>(this Dapper.TQuery.TQueryable<Table> tQuery, System.Linq.Expressions.Expression<System.Func<Table,bool>> predicate);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Where_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table'></a>
`Table`  
The type of the records of table class. need to be a class with the [Table("")] attribute.  
  
#### Parameters
<a name='Dapper_TQuery_TQueryLinqExtensions_Where_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Where_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Where&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the queryable table to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryLinqExtensions_Where_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_predicate'></a>
`predicate` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Where_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Where&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A function to test each element for a condition.  
  
#### Returns
[Dapper.TQuery.TQueryable&lt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')[Table](TQueryLinqExtensions.md#Dapper_TQuery_TQueryLinqExtensions_Where_Table_(Dapper_TQuery_TQueryable_Table__System_Linq_Expressions_Expression_System_Func_Table_bool__)_Table 'Dapper.TQuery.TQueryLinqExtensions.Where&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,bool&gt;&gt;).Table')[&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains records from the input sequence that  
satisfy the condition specified by predicate.  
  
