#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryGet&lt;T&gt;](5dbkz4Z967udyOcbRXZbBA.md 'Dapper.TQuery.TQueryGet&lt;T&gt;')
## TQueryGet&lt;T&gt;.AsEnumerable() Method
Executes a query, returning an IEnumerable object with the data typed as T.  
```csharp
public System.Collections.Generic.IEnumerable<T> AsEnumerable();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](5dbkz4Z967udyOcbRXZbBA.md#Dapper_TQuery_TQueryGet_T__T 'Dapper.TQuery.TQueryGet&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A sequence of data of the supplied table type; an instance  
is created per row, and a direct column-name===member-name mapping is assumed  
(case insensitive).  
