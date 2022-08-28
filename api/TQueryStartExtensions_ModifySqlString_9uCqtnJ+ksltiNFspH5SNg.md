#### [DbEasyConnect](Home 'Home')
### [DbEasyConnect](Home#Dapper_TQuery 'DbEasyConnect').[TQueryStartExtensions](TQueryStartExtensions 'DbEasyConnect.TQueryStartExtensions')
## TQueryStartExtensions.ModifySqlString&lt;Table&gt;(DbEcExtended&lt;Table&gt;, string) Method
Modifies manually the TQuery SQL command with any given string.<br/>
```csharp
public static DbEasyConnect.DbEcExtended<Table> ModifySqlString<Table>(this DbEasyConnect.DbEcExtended<Table> tQuery, string sql);
```
#### Type parameters
<a name='Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_DbEcExtended_Table__string)_Table'></a>
`Table`  
  
#### Parameters
<a name='Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_DbEcExtended_Table__string)_tQuery'></a>
`tQuery` [DbEasyConnect.DbEcExtended&lt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')[Table](TQueryStartExtensions_ModifySqlString_9uCqtnJ+ksltiNFspH5SNg#Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_DbEcExtended_Table__string)_Table 'DbEasyConnect.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;, string).Table')[&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')  
An [DbEc&lt;T&gt;](DbEc_T_ 'DbEasyConnect.DbEc&lt;T&gt;') that contains the queryable table to apply the predicate to.
  
<a name='Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_DbEcExtended_Table__string)_sql'></a>
`sql` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A given string for SQL command.
           
  
#### Returns
[DbEasyConnect.DbEcExtended&lt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')[Table](TQueryStartExtensions_ModifySqlString_9uCqtnJ+ksltiNFspH5SNg#Dapper_TQuery_TQueryStartExtensions_ModifySqlString_Table_(Dapper_TQuery_DbEcExtended_Table__string)_Table 'DbEasyConnect.TQueryStartExtensions.ModifySqlString&lt;Table&gt;(DbEasyConnect.DbEcExtended&lt;Table&gt;, string).Table')[&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;')  
An [DbEcExtended&lt;T&gt;](DbEcExtended_T_ 'DbEasyConnect.DbEcExtended&lt;T&gt;') instanse with the updated SQL command.
