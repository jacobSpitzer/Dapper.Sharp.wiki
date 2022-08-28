#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryGet&lt;T&gt;](TQueryGet_T_ 'DbEasyConnect.TQueryGet&lt;T&gt;')
## TQueryGet&lt;T&gt;.ToList() Method
Executes a query, returning an List object with the data typed as T.
```csharp
public System.Collections.Generic.IList<T> ToList();
```
#### Returns
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[T](TQueryGet_T_#Dapper_TQuery_TQueryGet_T__T 'DbEasyConnect.TQueryGet&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
A sequence of data of the supplied table type; an instance
is created per row, and a direct column-name===member-name mapping is assumed
(case insensitive).
