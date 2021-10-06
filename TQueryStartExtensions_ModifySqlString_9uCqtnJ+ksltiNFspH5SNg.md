#### [Dapper.TQuery](index.md 'index')
### [Dapper.TQuery](index.md#Dapper_TQuery 'Dapper.TQuery').[TQueryStartExtensions](TQueryStartExtensions.md 'Dapper.TQuery.TQueryStartExtensions')
## TQueryStartExtensions.ModifySqlString&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, string) Method
Modifies manually the TQuery SQL command with any given string.<br/>
```csharp
public static Dapper.TQuery.TQueryableExtended<Table> ModifySqlString<Table>(this Dapper.TQuery.TQueryableExtended<Table> tQuery, string sql);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string)_tQuery'></a>
`tQuery` [Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryStartExtensions_ModifySqlString_9uCqtnJ+ksltiNFspH5SNg.md#Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string)_Table 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryable&lt;T&gt;](TQueryable_T_.md 'Dapper.TQuery.TQueryable&lt;T&gt;') that contains the queryable table to apply the predicate to.  
  
<a name='Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string)_sql'></a>
`sql` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A given string for SQL command.  
           
  
#### Returns
[Dapper.TQuery.TQueryableExtended&lt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')[Table](TQueryStartExtensions_ModifySqlString_9uCqtnJ+ksltiNFspH5SNg.md#Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_TQueryableExtended_Table__string)_Table 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, string).Table')[&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;')  
An [TQueryableExtended&lt;T&gt;](TQueryableExtended_T_.md 'Dapper.TQuery.TQueryableExtended&lt;T&gt;') instanse with the updated SQL command.  
