#### [Dapper.TQuery](Home 'Home')
### [Dapper.TQuery](Home#Dapper_TQuery 'Dapper.TQuery')
## TQueryCrudExtensions Class
Use the fastest easiest way for CRUD (Create, Read, Update, and Delete) operations, Find by ID, bulk insert/update/delete even with Entity List.
```csharp
public static class TQueryCrudExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TQueryCrudExtensions  

| Methods | |
| :--- | :--- |
| [GetAll&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryCrudExtensions_GetAll_Hx+Gc0xpuAzx0WU+2D1pgg 'Dapper.TQuery.TQueryCrudExtensions.GetAll&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Returns a list of all entities from table.  |
| [Find&lt;Table&gt;(TQueryable&lt;Table&gt;, long, string)](TQueryCrudExtensions_Find_VtWpRU4u9f4BU4FQdsMGSQ 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long, string)') | Returns a single entity by a single id from table. Id must be marked with [Key] attribute.  |
| [Find&lt;Table&gt;(TQueryable&lt;Table&gt;, long[], string)](TQueryCrudExtensions_Find_E+jZAnYohMBLaRnVAeMysQ 'Dapper.TQuery.TQueryCrudExtensions.Find&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, long[], string)') | Returns a list of entities from table by a list of given ids. Id must be marked with [Key] attribute.  |
| [Insert&lt;Table&gt;(TQueryable&lt;Table&gt;, Table)](TQueryCrudExtensions_Insert_CoABZHF4CXN0_O39_8TZBw 'Dapper.TQuery.TQueryCrudExtensions.Insert&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table)') | Inserts an entity into table.  |
| [InsertAndReturnId&lt;Table&gt;(TQueryable&lt;Table&gt;, Table)](TQueryCrudExtensions_InsertAndReturnId_HpxaDhNHaBk56m7UNlnRVA 'Dapper.TQuery.TQueryCrudExtensions.InsertAndReturnId&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table)') | Inserts an entity into table and returns identity id.  |
| [InsertList&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;)](TQueryCrudExtensions_InsertList_0hNKJ8HLyHXYXWRJblCD1Q 'Dapper.TQuery.TQueryCrudExtensions.InsertList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;)') | Inserts a list of entities into table.  |
| [InsertListAndReturnIds&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;, string)](TQueryCrudExtensions_InsertListAndReturnIds_q_tRbiB9s8+xcMpSip9UxQ 'Dapper.TQuery.TQueryCrudExtensions.InsertListAndReturnIds&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string)') | Inserts a list of entities into table and returns a list of identity ids.  |
| [Update&lt;Table&gt;(TQueryable&lt;Table&gt;, Expression&lt;Func&lt;Table,Table&gt;&gt;)](TQueryCrudExtensions_Update_MMlny54ZnKx8yi2uhWw_iw 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;)') | Updates one or more columns on all records of the TQuery recordset to the database table by the predicate assignment(s).    |
| [Update&lt;Table&gt;(TQueryable&lt;Table&gt;, Table, string)](TQueryCrudExtensions_Update_SIykhQKQpb7CtXSLtcz+Dw 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table, string)') | Updates an entity in table.  |
| [Update&lt;Table&gt;(TQueryableExtended&lt;Table&gt;, Expression&lt;Func&lt;Table,Table&gt;&gt;)](TQueryCrudExtensions_Update_8ptvJeu7jTSFfxPme7rmVA 'Dapper.TQuery.TQueryCrudExtensions.Update&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;Table,Table&gt;&gt;)') | Updates one or more columns on all records of the TQuery recordset to the database table by the predicate assignment(s).    |
| [UpdateList&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;, string)](TQueryCrudExtensions_UpdateList_zEcO5exNzgtu2yAybII8ig 'Dapper.TQuery.TQueryCrudExtensions.UpdateList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string)') | Updates a list of entities in table.  |
| [Delete&lt;Table&gt;(TQueryable&lt;Table&gt;)](TQueryCrudExtensions_Delete_c8MVlXRzZnbp1la_GR5r3Q 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;)') | Deletes all records of the TQuery recordset on the database table.    |
| [Delete&lt;Table&gt;(TQueryable&lt;Table&gt;, Table, string)](TQueryCrudExtensions_Delete_f1KYhsuWvInzF7QfWTSa_g 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, Table, string)') | Deletes an entity from table.  |
| [Delete&lt;Table&gt;(TQueryableExtended&lt;Table&gt;)](TQueryCrudExtensions_Delete_tOGos8mchZKUAXyi9lN85Q 'Dapper.TQuery.TQueryCrudExtensions.Delete&lt;Table&gt;(Dapper.TQuery.TQueryableExtended&lt;Table&gt;)') | Deletes all records of the TQuery recordset on the database table.    |
| [DeleteList&lt;Table&gt;(TQueryable&lt;Table&gt;, List&lt;Table&gt;, string)](TQueryCrudExtensions_DeleteList_JYPBZEU+fJiKbsmgsa+55g 'Dapper.TQuery.TQueryCrudExtensions.DeleteList&lt;Table&gt;(Dapper.TQuery.TQueryable&lt;Table&gt;, System.Collections.Generic.List&lt;Table&gt;, string)') | Deletes a list of entities from table.  |
