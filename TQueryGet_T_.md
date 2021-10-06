#### [Dapper.TQuery](Home.md 'Home')
### [Dapper.TQuery](Home.md#Dapper_TQuery 'Dapper.TQuery')
## TQueryGet&lt;T&gt; Class
```csharp
public abstract class TQueryGet<T> : Dapper.TQuery.TQuery<T>
```
#### Type parameters
<a name='Dapper_TQuery_TQueryGet_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Dapper.TQuery.TQuery&lt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1')[T](TQueryGet_T_.md#Dapper_TQuery_TQueryGet_T__T 'Dapper.TQuery.TQueryGet&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Dapper.TQuery.TQuery-1 'Dapper.TQuery.TQuery`1') &#129106; TQueryGet&lt;T&gt;  

Derived  
&#8627; [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;')  
&#8627; [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
&#8627; [TQueryableOrder&lt;T&gt;](TQueryableOrder_T_.md 'Dapper.TQuery.TQueryableOrder&lt;T&gt;')  
&#8627; [TQueryableSelect&lt;T&gt;](TQueryableSelect_T_.md 'Dapper.TQuery.TQueryableSelect&lt;T&gt;')  
### Methods
<a name='Dapper_TQuery_TQueryGet_T__AsEnumerable()'></a>
## TQueryGet&lt;T&gt;.AsEnumerable() Method
Executes a query, returning an IEnumerable object with the data typed as T.  
```csharp
public System.Collections.Generic.IEnumerable<T> AsEnumerable();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](TQueryGet_T_.md#Dapper_TQuery_TQueryGet_T__T 'Dapper.TQuery.TQueryGet&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A sequence of data of the supplied table type; an instance  
is created per row, and a direct column-name===member-name mapping is assumed  
(case insensitive).  
  
<a name='Dapper_TQuery_TQueryGet_T__ToList()'></a>
## TQueryGet&lt;T&gt;.ToList() Method
Executes a query, returning an List object with the data typed as T.  
```csharp
public System.Collections.Generic.IList<T> ToList();
```
#### Returns
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[T](TQueryGet_T_.md#Dapper_TQuery_TQueryGet_T__T 'Dapper.TQuery.TQueryGet&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
A sequence of data of the supplied table type; an instance  
is created per row, and a direct column-name===member-name mapping is assumed  
(case insensitive).  
  
<a name='Dapper_TQuery_TQueryGet_T__ToListAsync()'></a>
## TQueryGet&lt;T&gt;.ToListAsync() Method
Execute a query asynchronously using Task, returning an List object with the data typed as T.  
```csharp
public System.Threading.Tasks.Task<System.Collections.Generic.IEnumerable<T>> ToListAsync();
```
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](TQueryGet_T_.md#Dapper_TQuery_TQueryGet_T__T 'Dapper.TQuery.TQueryGet&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
A sequence of data of the supplied table type; an instance  
is created per row, and a direct column-name===member-name mapping is assumed  
(case insensitive).  
  
<a name='Dapper_TQuery_TQueryGet_T__ToSqlString()'></a>
## TQueryGet&lt;T&gt;.ToSqlString() Method
Returns the TQuery generated Sql command.<br/>  
To modify the Sql command manually, use the TQueryExtended method,  
and then use the [ModifySqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string)](TQueryStartExtensions.md#Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string) 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string)') method.  
```csharp
public string ToSqlString();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
TQuery generated Sql command as a String.
  
