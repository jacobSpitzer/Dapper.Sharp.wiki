#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryStartExtensions](Rj0uTKfYQFT4JLsDt94CoQ.md 'Dapper.TQuery.TQueryStartExtensions')
## TQueryStartExtensions.ReplaceInSqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string, string) Method
Replaces parts of the TQuery SQL command.<br/>  
Use this method to replace any part of the SQL string according to the Database language.  
```csharp
public static Dapper.TQuery.TQueryableExtended<Table> ReplaceInSqlString<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, string oldValue, string newValue);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string_string)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string_string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](CVTApwTP6ReCwA5UH99rFQ.md#Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string_string)_Table 'Dapper.TQuery.TQueryStartExtensions.ReplaceInSqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string, string).Table')[&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryable&lt;T&gt;](AJnOO3zXYYeE8vVmyVQlYA.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the queryable table to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string_string)_oldValue'></a>
`oldValue` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Old value
  
<a name='Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string_string)_newValue'></a>
`newValue` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
New value
  
#### Returns
[Dapper.TQuery.TQueryableExtended&lt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](CVTApwTP6ReCwA5UH99rFQ.md#Dapper_TQuery_TQueryStartExtensions_ReplaceInSqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string_string)_Table 'Dapper.TQuery.TQueryStartExtensions.ReplaceInSqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string, string).Table')[&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](2Q5vx0RdU6Gff+9jT2wizQ.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') instanse with the updated SQL command.  
