<a name='assembly'></a>
# Dapper.TQuery

Welcome to the Dapper.TQuery wiki!

##### Summary

Dapper.TQuery is a C# based code library, allows you to communicate with any database the fastest way with easiest configuration, and strongly typed written.\
This Library was created to replace complexity, Slow-performing, and diagnose issues. Learn more [Here from Tim Corey](https://www.iamtimcorey.com/blog/137806/entity-framework).\
It is based on the Dapper library, with the following advantages:\
Use Dapper with most of Linq methods as an [IQueryable](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.IQueryable 'System.Linq.IQueryable') object without downloading the records.\
Use Code First feature, or/and modify the database from the code, with just one or two lines of code.\
Use the fastest easiest way for CRUD (Create, Read, Update, and Delete) operations, Find by ID, bulk insert/update/delete even with Entity List.\
Gives a strong typed coding experience, to querying the database similar to entity framework, and avoid spelling mistakes on table and field names.


## Contents

- [AutoIncrementAttribute](#T-Dapper-TQuery-FieldAttributes-AutoIncrementAttribute 'Dapper.TQuery.FieldAttributes.AutoIncrementAttribute')
- [CompareDb](#T-Dapper-TQuery-TQueryTableExtensions-CompareDb 'Dapper.TQuery.TQueryTableExtensions.CompareDb')
  - [CodeField](#P-Dapper-TQuery-TQueryTableExtensions-CompareDb-CodeField 'Dapper.TQuery.TQueryTableExtensions.CompareDb.CodeField')
  - [CodeType](#P-Dapper-TQuery-TQueryTableExtensions-CompareDb-CodeType 'Dapper.TQuery.TQueryTableExtensions.CompareDb.CodeType')
  - [Description](#P-Dapper-TQuery-TQueryTableExtensions-CompareDb-Description 'Dapper.TQuery.TQueryTableExtensions.CompareDb.Description')
  - [ServerField](#P-Dapper-TQuery-TQueryTableExtensions-CompareDb-ServerField 'Dapper.TQuery.TQueryTableExtensions.CompareDb.ServerField')
  - [ServerType](#P-Dapper-TQuery-TQueryTableExtensions-CompareDb-ServerType 'Dapper.TQuery.TQueryTableExtensions.CompareDb.ServerType')
  - [TableName](#P-Dapper-TQuery-TQueryTableExtensions-CompareDb-TableName 'Dapper.TQuery.TQueryTableExtensions.CompareDb.TableName')
- [Evaluator](#T-Dapper-TQuery-Evaluator 'Dapper.TQuery.Evaluator')
  - [PartialEval(expression,fnCanBeEvaluated)](#M-Dapper-TQuery-Evaluator-PartialEval-System-Linq-Expressions-Expression,System-Func{System-Linq-Expressions-Expression,System-Boolean}- 'Dapper.TQuery.Evaluator.PartialEval(System.Linq.Expressions.Expression,System.Func{System.Linq.Expressions.Expression,System.Boolean})')
  - [PartialEval(expression)](#M-Dapper-TQuery-Evaluator-PartialEval-System-Linq-Expressions-Expression- 'Dapper.TQuery.Evaluator.PartialEval(System.Linq.Expressions.Expression)')
- [ExpressionToSQLExtensions](#T-Dapper-TQuery-ExpressionToSQLExtensions 'Dapper.TQuery.ExpressionToSQLExtensions')
  - [TypeList](#F-Dapper-TQuery-ExpressionToSQLExtensions-TypeList 'Dapper.TQuery.ExpressionToSQLExtensions.TypeList')
- [JoinType](#T-Dapper-TQuery-JoinType 'Dapper.TQuery.JoinType')
  - [FullJoin](#F-Dapper-TQuery-JoinType-FullJoin 'Dapper.TQuery.JoinType.FullJoin')
  - [InnerJoin](#F-Dapper-TQuery-JoinType-InnerJoin 'Dapper.TQuery.JoinType.InnerJoin')
  - [LeftJoin](#F-Dapper-TQuery-JoinType-LeftJoin 'Dapper.TQuery.JoinType.LeftJoin')
  - [RightJoin](#F-Dapper-TQuery-JoinType-RightJoin 'Dapper.TQuery.JoinType.RightJoin')
- [Nominator](#T-Dapper-TQuery-Evaluator-Nominator 'Dapper.TQuery.Evaluator.Nominator')
- [SqlDialect](#T-Dapper-TQuery-SqlDialect 'Dapper.TQuery.SqlDialect')
  - [MySql](#F-Dapper-TQuery-SqlDialect-MySql 'Dapper.TQuery.SqlDialect.MySql')
  - [Oracle](#F-Dapper-TQuery-SqlDialect-Oracle 'Dapper.TQuery.SqlDialect.Oracle')
  - [PostgreSql](#F-Dapper-TQuery-SqlDialect-PostgreSql 'Dapper.TQuery.SqlDialect.PostgreSql')
  - [SQLite](#F-Dapper-TQuery-SqlDialect-SQLite 'Dapper.TQuery.SqlDialect.SQLite')
  - [SqlServer](#F-Dapper-TQuery-SqlDialect-SqlServer 'Dapper.TQuery.SqlDialect.SqlServer')
- [SubtreeEvaluator](#T-Dapper-TQuery-Evaluator-SubtreeEvaluator 'Dapper.TQuery.Evaluator.SubtreeEvaluator')
- [TQueryCrudExtensions](#T-Dapper-TQuery-TQueryCrudExtensions 'Dapper.TQuery.TQueryCrudExtensions')
  - [DeleteList\`\`1(tQuery,entities,keyColumnName)](#M-Dapper-TQuery-TQueryCrudExtensions-DeleteList``1-Dapper-TQuery-TQueryable{``0},System-Collections-Generic-List{``0},System-String- 'Dapper.TQuery.TQueryCrudExtensions.DeleteList``1(Dapper.TQuery.TQueryable{``0},System.Collections.Generic.List{``0},System.String)')
  - [Delete\`\`1(tQuery)](#M-Dapper-TQuery-TQueryCrudExtensions-Delete``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryCrudExtensions.Delete``1(Dapper.TQuery.TQueryable{``0})')
  - [Delete\`\`1(tQuery)](#M-Dapper-TQuery-TQueryCrudExtensions-Delete``1-Dapper-TQuery-TQueryableExtended{``0}- 'Dapper.TQuery.TQueryCrudExtensions.Delete``1(Dapper.TQuery.TQueryableExtended{``0})')
  - [Delete\`\`1(tQuery,entity,keyColumnName)](#M-Dapper-TQuery-TQueryCrudExtensions-Delete``1-Dapper-TQuery-TQueryable{``0},``0,System-String- 'Dapper.TQuery.TQueryCrudExtensions.Delete``1(Dapper.TQuery.TQueryable{``0},``0,System.String)')
  - [Find\`\`1(tQuery,id,keyColumnName)](#M-Dapper-TQuery-TQueryCrudExtensions-Find``1-Dapper-TQuery-TQueryable{``0},System-Int64,System-String- 'Dapper.TQuery.TQueryCrudExtensions.Find``1(Dapper.TQuery.TQueryable{``0},System.Int64,System.String)')
  - [Find\`\`1(tQuery,ids,keyColumnName)](#M-Dapper-TQuery-TQueryCrudExtensions-Find``1-Dapper-TQuery-TQueryable{``0},System-Int64[],System-String- 'Dapper.TQuery.TQueryCrudExtensions.Find``1(Dapper.TQuery.TQueryable{``0},System.Int64[],System.String)')
  - [GetAll\`\`1(tQuery)](#M-Dapper-TQuery-TQueryCrudExtensions-GetAll``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryCrudExtensions.GetAll``1(Dapper.TQuery.TQueryable{``0})')
  - [InsertAndReturnId\`\`1(tQuery,entity)](#M-Dapper-TQuery-TQueryCrudExtensions-InsertAndReturnId``1-Dapper-TQuery-TQueryable{``0},``0- 'Dapper.TQuery.TQueryCrudExtensions.InsertAndReturnId``1(Dapper.TQuery.TQueryable{``0},``0)')
  - [InsertListAndReturnIds\`\`1(tQuery,entities,keyColumnName)](#M-Dapper-TQuery-TQueryCrudExtensions-InsertListAndReturnIds``1-Dapper-TQuery-TQueryable{``0},System-Collections-Generic-List{``0},System-String- 'Dapper.TQuery.TQueryCrudExtensions.InsertListAndReturnIds``1(Dapper.TQuery.TQueryable{``0},System.Collections.Generic.List{``0},System.String)')
  - [InsertList\`\`1(tQuery,entities)](#M-Dapper-TQuery-TQueryCrudExtensions-InsertList``1-Dapper-TQuery-TQueryable{``0},System-Collections-Generic-List{``0}- 'Dapper.TQuery.TQueryCrudExtensions.InsertList``1(Dapper.TQuery.TQueryable{``0},System.Collections.Generic.List{``0})')
  - [Insert\`\`1(tQuery,entity)](#M-Dapper-TQuery-TQueryCrudExtensions-Insert``1-Dapper-TQuery-TQueryable{``0},``0- 'Dapper.TQuery.TQueryCrudExtensions.Insert``1(Dapper.TQuery.TQueryable{``0},``0)')
  - [UpdateList\`\`1(tQuery,entities,keyColumnName)](#M-Dapper-TQuery-TQueryCrudExtensions-UpdateList``1-Dapper-TQuery-TQueryable{``0},System-Collections-Generic-List{``0},System-String- 'Dapper.TQuery.TQueryCrudExtensions.UpdateList``1(Dapper.TQuery.TQueryable{``0},System.Collections.Generic.List{``0},System.String)')
  - [Update\`\`1(tQuery,entity,keyColumnName)](#M-Dapper-TQuery-TQueryCrudExtensions-Update``1-Dapper-TQuery-TQueryable{``0},``0,System-String- 'Dapper.TQuery.TQueryCrudExtensions.Update``1(Dapper.TQuery.TQueryable{``0},``0,System.String)')
  - [Update\`\`1(tQuery,expression)](#M-Dapper-TQuery-TQueryCrudExtensions-Update``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,``0}}- 'Dapper.TQuery.TQueryCrudExtensions.Update``1(Dapper.TQuery.TQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``0}})')
  - [Update\`\`1(tQuery,assignment)](#M-Dapper-TQuery-TQueryCrudExtensions-Update``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,``0}}- 'Dapper.TQuery.TQueryCrudExtensions.Update``1(Dapper.TQuery.TQueryableExtended{``0},System.Linq.Expressions.Expression{System.Func{``0,``0}})')
- [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase')
  - [Execute()](#M-Dapper-TQuery-TQueryDatabase-Execute 'Dapper.TQuery.TQueryDatabase.Execute')
  - [ExecuteAsync()](#M-Dapper-TQuery-TQueryDatabase-ExecuteAsync 'Dapper.TQuery.TQueryDatabase.ExecuteAsync')
- [TQueryDatabaseExtended](#T-Dapper-TQuery-TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended')
  - [Execute()](#M-Dapper-TQuery-TQueryDatabaseExtended-Execute 'Dapper.TQuery.TQueryDatabaseExtended.Execute')
  - [ExecuteAsync()](#M-Dapper-TQuery-TQueryDatabaseExtended-ExecuteAsync 'Dapper.TQuery.TQueryDatabaseExtended.ExecuteAsync')
- [TQueryExecute\`1](#T-Dapper-TQuery-TQueryExecute`1 'Dapper.TQuery.TQueryExecute`1')
  - [Execute()](#M-Dapper-TQuery-TQueryExecute`1-Execute 'Dapper.TQuery.TQueryExecute`1.Execute')
  - [ExecuteAsync()](#M-Dapper-TQuery-TQueryExecute`1-ExecuteAsync 'Dapper.TQuery.TQueryExecute`1.ExecuteAsync')
  - [ToSqlString()](#M-Dapper-TQuery-TQueryExecute`1-ToSqlString 'Dapper.TQuery.TQueryExecute`1.ToSqlString')
- [TQueryGet\`1](#T-Dapper-TQuery-TQueryGet`1 'Dapper.TQuery.TQueryGet`1')
  - [AsEnumerable()](#M-Dapper-TQuery-TQueryGet`1-AsEnumerable 'Dapper.TQuery.TQueryGet`1.AsEnumerable')
  - [ToList()](#M-Dapper-TQuery-TQueryGet`1-ToList 'Dapper.TQuery.TQueryGet`1.ToList')
  - [ToListAsync()](#M-Dapper-TQuery-TQueryGet`1-ToListAsync 'Dapper.TQuery.TQueryGet`1.ToListAsync')
  - [ToSqlString()](#M-Dapper-TQuery-TQueryGet`1-ToSqlString 'Dapper.TQuery.TQueryGet`1.ToSqlString')
- [TQueryLinqExtensions](#T-Dapper-TQuery-TQueryLinqExtensions 'Dapper.TQuery.TQueryLinqExtensions')
  - [All\`\`1(tQuery,predicate)](#M-Dapper-TQuery-TQueryLinqExtensions-All``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}- 'Dapper.TQuery.TQueryLinqExtensions.All``1(Dapper.TQuery.TQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}})')
  - [All\`\`1(tQuery,predicate)](#M-Dapper-TQuery-TQueryLinqExtensions-All``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}- 'Dapper.TQuery.TQueryLinqExtensions.All``1(Dapper.TQuery.TQueryableExtended{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}})')
  - [Any\`\`1(tQuery,predicate)](#M-Dapper-TQuery-TQueryLinqExtensions-Any``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}- 'Dapper.TQuery.TQueryLinqExtensions.Any``1(Dapper.TQuery.TQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}})')
  - [Any\`\`1(tQuery)](#M-Dapper-TQuery-TQueryLinqExtensions-Any``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryLinqExtensions.Any``1(Dapper.TQuery.TQueryable{``0})')
  - [Any\`\`1(tQuery,predicate)](#M-Dapper-TQuery-TQueryLinqExtensions-Any``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}- 'Dapper.TQuery.TQueryLinqExtensions.Any``1(Dapper.TQuery.TQueryableExtended{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}})')
  - [Any\`\`1(tQuery)](#M-Dapper-TQuery-TQueryLinqExtensions-Any``1-Dapper-TQuery-TQueryableExtended{``0}- 'Dapper.TQuery.TQueryLinqExtensions.Any``1(Dapper.TQuery.TQueryableExtended{``0})')
  - [Bottom\`\`1(tQuery,count)](#M-Dapper-TQuery-TQueryLinqExtensions-Bottom``1-Dapper-TQuery-TQueryable{``0},System-Int32- 'Dapper.TQuery.TQueryLinqExtensions.Bottom``1(Dapper.TQuery.TQueryable{``0},System.Int32)')
  - [FirstOrDefault\`\`1(tQuery)](#M-Dapper-TQuery-TQueryLinqExtensions-FirstOrDefault``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault``1(Dapper.TQuery.TQueryable{``0})')
  - [FirstOrDefault\`\`1(tQuery)](#M-Dapper-TQuery-TQueryLinqExtensions-FirstOrDefault``1-Dapper-TQuery-TQueryableExtended{``0}- 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault``1(Dapper.TQuery.TQueryableExtended{``0})')
  - [FirstOrDefault\`\`1(tQuery,predicate)](#M-Dapper-TQuery-TQueryLinqExtensions-FirstOrDefault``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}- 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault``1(Dapper.TQuery.TQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}})')
  - [FirstOrDefault\`\`1(tQuery,predicate)](#M-Dapper-TQuery-TQueryLinqExtensions-FirstOrDefault``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}- 'Dapper.TQuery.TQueryLinqExtensions.FirstOrDefault``1(Dapper.TQuery.TQueryableExtended{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}})')
  - [First\`\`1(tQuery)](#M-Dapper-TQuery-TQueryLinqExtensions-First``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryLinqExtensions.First``1(Dapper.TQuery.TQueryable{``0})')
  - [First\`\`1(tQuery)](#M-Dapper-TQuery-TQueryLinqExtensions-First``1-Dapper-TQuery-TQueryableExtended{``0}- 'Dapper.TQuery.TQueryLinqExtensions.First``1(Dapper.TQuery.TQueryableExtended{``0})')
  - [First\`\`1(tQuery,predicate)](#M-Dapper-TQuery-TQueryLinqExtensions-First``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}- 'Dapper.TQuery.TQueryLinqExtensions.First``1(Dapper.TQuery.TQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}})')
  - [First\`\`1(tQuery,predicate)](#M-Dapper-TQuery-TQueryLinqExtensions-First``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}- 'Dapper.TQuery.TQueryLinqExtensions.First``1(Dapper.TQuery.TQueryableExtended{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}})')
  - [Join\`\`4(outer,inner,outerKeySelector,innerKeySelector,resultSelector,joinType)](#M-Dapper-TQuery-TQueryLinqExtensions-Join``4-Dapper-TQuery-TQueryable{``0},Dapper-TQuery-TQueryable{``1},System-Linq-Expressions-Expression{System-Func{``0,``2}},System-Linq-Expressions-Expression{System-Func{``1,``2}},System-Linq-Expressions-Expression{System-Func{``0,``1,``3}},Dapper-TQuery-JoinType- 'Dapper.TQuery.TQueryLinqExtensions.Join``4(Dapper.TQuery.TQueryable{``0},Dapper.TQuery.TQueryable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,``1,``3}},Dapper.TQuery.JoinType)')
  - [OrderByDescending\`\`2(tQuery,keySelector)](#M-Dapper-TQuery-TQueryLinqExtensions-OrderByDescending``2-Dapper-TQuery-TQueryable{``0},System-Func{``0,``1}- 'Dapper.TQuery.TQueryLinqExtensions.OrderByDescending``2(Dapper.TQuery.TQueryable{``0},System.Func{``0,``1})')
  - [OrderBy\`\`2(tQuery,keySelector)](#M-Dapper-TQuery-TQueryLinqExtensions-OrderBy``2-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,``1}}- 'Dapper.TQuery.TQueryLinqExtensions.OrderBy``2(Dapper.TQuery.TQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})')
  - [Select\`\`2(tQuery,selector)](#M-Dapper-TQuery-TQueryLinqExtensions-Select``2-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,``1}}- 'Dapper.TQuery.TQueryLinqExtensions.Select``2(Dapper.TQuery.TQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})')
  - [Select\`\`2(tQuery,selector)](#M-Dapper-TQuery-TQueryLinqExtensions-Select``2-Dapper-TQuery-TQueryableOrder{``0},System-Linq-Expressions-Expression{System-Func{``0,``1}}- 'Dapper.TQuery.TQueryLinqExtensions.Select``2(Dapper.TQuery.TQueryableOrder{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})')
  - [SingleOrDefault\`\`1(tQuery)](#M-Dapper-TQuery-TQueryLinqExtensions-SingleOrDefault``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault``1(Dapper.TQuery.TQueryable{``0})')
  - [SingleOrDefault\`\`1(tQuery)](#M-Dapper-TQuery-TQueryLinqExtensions-SingleOrDefault``1-Dapper-TQuery-TQueryableExtended{``0}- 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault``1(Dapper.TQuery.TQueryableExtended{``0})')
  - [SingleOrDefault\`\`1(tQuery,predicate)](#M-Dapper-TQuery-TQueryLinqExtensions-SingleOrDefault``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}- 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault``1(Dapper.TQuery.TQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}})')
  - [SingleOrDefault\`\`1(tQuery,predicate)](#M-Dapper-TQuery-TQueryLinqExtensions-SingleOrDefault``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}- 'Dapper.TQuery.TQueryLinqExtensions.SingleOrDefault``1(Dapper.TQuery.TQueryableExtended{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}})')
  - [Single\`\`1(tQuery)](#M-Dapper-TQuery-TQueryLinqExtensions-Single``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryLinqExtensions.Single``1(Dapper.TQuery.TQueryable{``0})')
  - [Single\`\`1(tQuery)](#M-Dapper-TQuery-TQueryLinqExtensions-Single``1-Dapper-TQuery-TQueryableExtended{``0}- 'Dapper.TQuery.TQueryLinqExtensions.Single``1(Dapper.TQuery.TQueryableExtended{``0})')
  - [Single\`\`1(tQuery,predicate)](#M-Dapper-TQuery-TQueryLinqExtensions-Single``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}- 'Dapper.TQuery.TQueryLinqExtensions.Single``1(Dapper.TQuery.TQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}})')
  - [Single\`\`1(tQuery,predicate)](#M-Dapper-TQuery-TQueryLinqExtensions-Single``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}- 'Dapper.TQuery.TQueryLinqExtensions.Single``1(Dapper.TQuery.TQueryableExtended{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}})')
  - [Skip\`\`1(tQuery,count)](#M-Dapper-TQuery-TQueryLinqExtensions-Skip``1-Dapper-TQuery-TQueryable{``0},System-Int32- 'Dapper.TQuery.TQueryLinqExtensions.Skip``1(Dapper.TQuery.TQueryable{``0},System.Int32)')
  - [Take\`\`1(tQuery,count)](#M-Dapper-TQuery-TQueryLinqExtensions-Take``1-Dapper-TQuery-TQueryable{``0},System-Int32- 'Dapper.TQuery.TQueryLinqExtensions.Take``1(Dapper.TQuery.TQueryable{``0},System.Int32)')
  - [ThenByDescending\`\`2(tQuery,keySelector)](#M-Dapper-TQuery-TQueryLinqExtensions-ThenByDescending``2-Dapper-TQuery-TQueryableOrder{``0},System-Linq-Expressions-Expression{System-Func{``0,``1}}- 'Dapper.TQuery.TQueryLinqExtensions.ThenByDescending``2(Dapper.TQuery.TQueryableOrder{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})')
  - [ThenBy\`\`2(tQuery,keySelector)](#M-Dapper-TQuery-TQueryLinqExtensions-ThenBy``2-Dapper-TQuery-TQueryableOrder{``0},System-Linq-Expressions-Expression{System-Func{``0,``1}}- 'Dapper.TQuery.TQueryLinqExtensions.ThenBy``2(Dapper.TQuery.TQueryableOrder{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})')
  - [Top\`\`1(tQuery,count)](#M-Dapper-TQuery-TQueryLinqExtensions-Top``1-Dapper-TQuery-TQueryable{``0},System-Int32- 'Dapper.TQuery.TQueryLinqExtensions.Top``1(Dapper.TQuery.TQueryable{``0},System.Int32)')
  - [Where\`\`1(tQuery,predicate)](#M-Dapper-TQuery-TQueryLinqExtensions-Where``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}- 'Dapper.TQuery.TQueryLinqExtensions.Where``1(Dapper.TQuery.TQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}})')
- [TQueryStartExtensions](#T-Dapper-TQuery-TQueryStartExtensions 'Dapper.TQuery.TQueryStartExtensions')
  - [ModifySqlString\`\`1(tQuery,sql)](#M-Dapper-TQuery-TQueryStartExtensions-ModifySqlString``1-Dapper-TQuery-TQueryableExtended{``0},System-String- 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString``1(Dapper.TQuery.TQueryableExtended{``0},System.String)')
  - [ReplaceInSqlString\`\`1(tQuery,oldValue,newValue)](#M-Dapper-TQuery-TQueryStartExtensions-ReplaceInSqlString``1-Dapper-TQuery-TQueryableExtended{``0},System-String,System-String- 'Dapper.TQuery.TQueryStartExtensions.ReplaceInSqlString``1(Dapper.TQuery.TQueryableExtended{``0},System.String,System.String)')
  - [TQueryDbExtended\`\`1(sqlConnection,sqlDialect)](#M-Dapper-TQuery-TQueryStartExtensions-TQueryDbExtended``1-System-Data-SqlClient-SqlConnection,Dapper-TQuery-SqlDialect- 'Dapper.TQuery.TQueryStartExtensions.TQueryDbExtended``1(System.Data.SqlClient.SqlConnection,Dapper.TQuery.SqlDialect)')
  - [TQueryDb\`\`1(sqlConnection,sqlDialect)](#M-Dapper-TQuery-TQueryStartExtensions-TQueryDb``1-System-Data-SqlClient-SqlConnection,Dapper-TQuery-SqlDialect- 'Dapper.TQuery.TQueryStartExtensions.TQueryDb``1(System.Data.SqlClient.SqlConnection,Dapper.TQuery.SqlDialect)')
  - [TQueryExtended\`\`1(sqlConnection,sqlDialect)](#M-Dapper-TQuery-TQueryStartExtensions-TQueryExtended``1-System-Data-SqlClient-SqlConnection,Dapper-TQuery-SqlDialect- 'Dapper.TQuery.TQueryStartExtensions.TQueryExtended``1(System.Data.SqlClient.SqlConnection,Dapper.TQuery.SqlDialect)')
  - [TQuery\`\`1(sqlConnection,sqlDialect)](#M-Dapper-TQuery-TQueryStartExtensions-TQuery``1-System-Data-SqlClient-SqlConnection,Dapper-TQuery-SqlDialect- 'Dapper.TQuery.TQueryStartExtensions.TQuery``1(System.Data.SqlClient.SqlConnection,Dapper.TQuery.SqlDialect)')
- [TQueryTableExtensions](#T-Dapper-TQuery-TQueryTableExtensions 'Dapper.TQuery.TQueryTableExtensions')
  - [CreateAllTables(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-CreateAllTables-Dapper-TQuery-TQueryDatabase- 'Dapper.TQuery.TQueryTableExtensions.CreateAllTables(Dapper.TQuery.TQueryDatabase)')
  - [CreateAllTables(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-CreateAllTables-Dapper-TQuery-TQueryDatabaseExtended- 'Dapper.TQuery.TQueryTableExtensions.CreateAllTables(Dapper.TQuery.TQueryDatabaseExtended)')
  - [CreateAllTablesIfNotExists(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-CreateAllTablesIfNotExists-Dapper-TQuery-TQueryDatabase- 'Dapper.TQuery.TQueryTableExtensions.CreateAllTablesIfNotExists(Dapper.TQuery.TQueryDatabase)')
  - [CreateAllTablesIfNotExists(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-CreateAllTablesIfNotExists-Dapper-TQuery-TQueryDatabaseExtended- 'Dapper.TQuery.TQueryTableExtensions.CreateAllTablesIfNotExists(Dapper.TQuery.TQueryDatabaseExtended)')
  - [CreateTableIfNotExists\`\`1(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-CreateTableIfNotExists``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryTableExtensions.CreateTableIfNotExists``1(Dapper.TQuery.TQueryable{``0})')
  - [CreateTableIfNotExists\`\`1(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-CreateTableIfNotExists``1-Dapper-TQuery-TQueryableExtended{``0}- 'Dapper.TQuery.TQueryTableExtensions.CreateTableIfNotExists``1(Dapper.TQuery.TQueryableExtended{``0})')
  - [CreateTable\`\`1(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-CreateTable``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryTableExtensions.CreateTable``1(Dapper.TQuery.TQueryable{``0})')
  - [CreateTable\`\`1(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-CreateTable``1-Dapper-TQuery-TQueryableExtended{``0}- 'Dapper.TQuery.TQueryTableExtensions.CreateTable``1(Dapper.TQuery.TQueryableExtended{``0})')
  - [DropAllTables(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-DropAllTables-Dapper-TQuery-TQueryDatabase- 'Dapper.TQuery.TQueryTableExtensions.DropAllTables(Dapper.TQuery.TQueryDatabase)')
  - [DropAllTables(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-DropAllTables-Dapper-TQuery-TQueryDatabaseExtended- 'Dapper.TQuery.TQueryTableExtensions.DropAllTables(Dapper.TQuery.TQueryDatabaseExtended)')
  - [DropTableIfExists\`\`1(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-DropTableIfExists``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryTableExtensions.DropTableIfExists``1(Dapper.TQuery.TQueryable{``0})')
  - [DropTableIfExists\`\`1(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-DropTableIfExists``1-Dapper-TQuery-TQueryableExtended{``0}- 'Dapper.TQuery.TQueryTableExtensions.DropTableIfExists``1(Dapper.TQuery.TQueryableExtended{``0})')
  - [DropTable\`\`1(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-DropTable``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryTableExtensions.DropTable``1(Dapper.TQuery.TQueryable{``0})')
  - [DropTable\`\`1(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-DropTable``1-Dapper-TQuery-TQueryableExtended{``0}- 'Dapper.TQuery.TQueryTableExtensions.DropTable``1(Dapper.TQuery.TQueryableExtended{``0})')
  - [GetAllServerDbTablesType(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-GetAllServerDbTablesType-Dapper-TQuery-TQueryDatabase- 'Dapper.TQuery.TQueryTableExtensions.GetAllServerDbTablesType(Dapper.TQuery.TQueryDatabase)')
  - [GetDiffServerDbToCodeDb(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-GetDiffServerDbToCodeDb-Dapper-TQuery-TQueryDatabase- 'Dapper.TQuery.TQueryTableExtensions.GetDiffServerDbToCodeDb(Dapper.TQuery.TQueryDatabase)')
  - [GetDiffServerTableToCodeTable\`\`1(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-GetDiffServerTableToCodeTable``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryTableExtensions.GetDiffServerTableToCodeTable``1(Dapper.TQuery.TQueryable{``0})')
  - [IsEqualServerDbToCodeDb(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-IsEqualServerDbToCodeDb-Dapper-TQuery-TQueryDatabase- 'Dapper.TQuery.TQueryTableExtensions.IsEqualServerDbToCodeDb(Dapper.TQuery.TQueryDatabase)')
  - [ModifyTable\`\`1(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-ModifyTable``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryTableExtensions.ModifyTable``1(Dapper.TQuery.TQueryable{``0})')
  - [ModifyTable\`\`1(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-ModifyTable``1-Dapper-TQuery-TQueryableExtended{``0}- 'Dapper.TQuery.TQueryTableExtensions.ModifyTable``1(Dapper.TQuery.TQueryableExtended{``0})')
  - [OverrideTable\`\`1(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-OverrideTable``1-Dapper-TQuery-TQueryable{``0}- 'Dapper.TQuery.TQueryTableExtensions.OverrideTable``1(Dapper.TQuery.TQueryable{``0})')
  - [OverrideTable\`\`1(tQuery)](#M-Dapper-TQuery-TQueryTableExtensions-OverrideTable``1-Dapper-TQuery-TQueryableExtended{``0}- 'Dapper.TQuery.TQueryTableExtensions.OverrideTable``1(Dapper.TQuery.TQueryableExtended{``0})')
- [TQueryableBool\`1](#T-Dapper-TQuery-TQueryableBool`1 'Dapper.TQuery.TQueryableBool`1')
  - [Execute()](#M-Dapper-TQuery-TQueryableBool`1-Execute 'Dapper.TQuery.TQueryableBool`1.Execute')
  - [ExecuteAsync()](#M-Dapper-TQuery-TQueryableBool`1-ExecuteAsync 'Dapper.TQuery.TQueryableBool`1.ExecuteAsync')
- [TQueryableCreate\`1](#T-Dapper-TQuery-TQueryableCreate`1 'Dapper.TQuery.TQueryableCreate`1')
- [TQueryableDelete\`1](#T-Dapper-TQuery-TQueryableDelete`1 'Dapper.TQuery.TQueryableDelete`1')
- [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1')
- [TQueryableOrder\`1](#T-Dapper-TQuery-TQueryableOrder`1 'Dapper.TQuery.TQueryableOrder`1')
- [TQueryableSelect\`1](#T-Dapper-TQuery-TQueryableSelect`1 'Dapper.TQuery.TQueryableSelect`1')
- [TQueryableUpdate\`1](#T-Dapper-TQuery-TQueryableUpdate`1 'Dapper.TQuery.TQueryableUpdate`1')
- [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1')
- [namespaceDoc](#T-Dapper-TQuery-namespaceDoc 'Dapper.TQuery.namespaceDoc')

<a name='T-Dapper-TQuery-FieldAttributes-AutoIncrementAttribute'></a>
## AutoIncrementAttribute `type`

##### Namespace

Dapper.TQuery.FieldAttributes

##### Summary

Auto Increment Attribute.
Auto-increment allows a unique number to be generated automatically when a new record is inserted into a table. 
Often this is the primary key field that we would like to be created automatically every time a new record is inserted.

<a name='T-Dapper-TQuery-TQueryTableExtensions-CompareDb'></a>
## CompareDb `type`

##### Namespace

Dapper.TQuery.TQueryTableExtensions

##### Summary

An object that contains comperasion information between code table fields, properties, and server database table defenitions.

<a name='P-Dapper-TQuery-TQueryTableExtensions-CompareDb-CodeField'></a>
### CodeField `property`

##### Summary

Field name on code class

<a name='P-Dapper-TQuery-TQueryTableExtensions-CompareDb-CodeType'></a>
### CodeType `property`

##### Summary

Field type on code class

<a name='P-Dapper-TQuery-TQueryTableExtensions-CompareDb-Description'></a>
### Description `property`

##### Summary

Description of difference if any.

<a name='P-Dapper-TQuery-TQueryTableExtensions-CompareDb-ServerField'></a>
### ServerField `property`

##### Summary

Field name on server

<a name='P-Dapper-TQuery-TQueryTableExtensions-CompareDb-ServerType'></a>
### ServerType `property`

##### Summary

Field type on server

<a name='P-Dapper-TQuery-TQueryTableExtensions-CompareDb-TableName'></a>
### TableName `property`

##### Summary

Table name

<a name='T-Dapper-TQuery-Evaluator'></a>
## Evaluator `type`

##### Namespace

Dapper.TQuery

<a name='M-Dapper-TQuery-Evaluator-PartialEval-System-Linq-Expressions-Expression,System-Func{System-Linq-Expressions-Expression,System-Boolean}-'></a>
### PartialEval(expression,fnCanBeEvaluated) `method`

##### Summary

Performs evaluation and replacement of independent sub-trees

##### Returns

A new tree with sub-trees evaluated and replaced.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| expression | [System.Linq.Expressions.Expression](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression') | The root of the expression tree. |
| fnCanBeEvaluated | [System.Func{System.Linq.Expressions.Expression,System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Linq.Expressions.Expression,System.Boolean}') | A function that decides whether a given expression node can be part of the local function. |

<a name='M-Dapper-TQuery-Evaluator-PartialEval-System-Linq-Expressions-Expression-'></a>
### PartialEval(expression) `method`

##### Summary

Performs evaluation and replacement of independent sub-trees

##### Returns

A new tree with sub-trees evaluated and replaced.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| expression | [System.Linq.Expressions.Expression](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression') | The root of the expression tree. |

<a name='T-Dapper-TQuery-ExpressionToSQLExtensions'></a>
## ExpressionToSQLExtensions `type`

##### Namespace

Dapper.TQuery

<a name='F-Dapper-TQuery-ExpressionToSQLExtensions-TypeList'></a>
### TypeList `constants`

##### Summary

The map of types. THis maps all the corresponding types between sql server types, .net sql types, and .net types

<a name='T-Dapper-TQuery-JoinType'></a>
## JoinType `type`

##### Namespace

Dapper.TQuery

##### Summary

SQL Join Type enumeration

<a name='F-Dapper-TQuery-JoinType-FullJoin'></a>
### FullJoin `constants`

##### Summary

FULL (OUTER) JOIN: Returns all records when there is a match in either left or right table

<a name='F-Dapper-TQuery-JoinType-InnerJoin'></a>
### InnerJoin `constants`

##### Summary

(INNER) JOIN: Returns records that have matching values in both tables

<a name='F-Dapper-TQuery-JoinType-LeftJoin'></a>
### LeftJoin `constants`

##### Summary

LEFT (OUTER) JOIN: Returns all records from the left table, and the matched records from the right table

<a name='F-Dapper-TQuery-JoinType-RightJoin'></a>
### RightJoin `constants`

##### Summary

RIGHT (OUTER) JOIN: Returns all records from the right table, and the matched records from the left table

<a name='T-Dapper-TQuery-Evaluator-Nominator'></a>
## Nominator `type`

##### Namespace

Dapper.TQuery.Evaluator

##### Summary

Performs bottom-up analysis to determine which nodes can possibly
be part of an evaluated sub-tree.

<a name='T-Dapper-TQuery-SqlDialect'></a>
## SqlDialect `type`

##### Namespace

Dapper.TQuery

##### Summary

SQL dialect enumeration

<a name='F-Dapper-TQuery-SqlDialect-MySql'></a>
### MySql `constants`

##### Summary

MySql

<a name='F-Dapper-TQuery-SqlDialect-Oracle'></a>
### Oracle `constants`

##### Summary

Oracle

<a name='F-Dapper-TQuery-SqlDialect-PostgreSql'></a>
### PostgreSql `constants`

##### Summary

PostgreSql

<a name='F-Dapper-TQuery-SqlDialect-SQLite'></a>
### SQLite `constants`

##### Summary

SQLite

<a name='F-Dapper-TQuery-SqlDialect-SqlServer'></a>
### SqlServer `constants`

##### Summary

MS SQL Server

<a name='T-Dapper-TQuery-Evaluator-SubtreeEvaluator'></a>
## SubtreeEvaluator `type`

##### Namespace

Dapper.TQuery.Evaluator

##### Summary

Evaluates and replaces sub-trees when first candidate is reached (top-down)

<a name='T-Dapper-TQuery-TQueryCrudExtensions'></a>
## TQueryCrudExtensions `type`

##### Namespace

Dapper.TQuery

##### Summary

Use the fastest easiest way for CRUD (Create, Read, Update, and Delete) operations, Find by ID, bulk insert/update/delete even with Entity List.

<a name='M-Dapper-TQuery-TQueryCrudExtensions-DeleteList``1-Dapper-TQuery-TQueryable{``0},System-Collections-Generic-List{``0},System-String-'></a>
### DeleteList\`\`1(tQuery,entities,keyColumnName) `method`

##### Summary

Deletes a list of entities from table.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the delete command. |
| entities | [System.Collections.Generic.List{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{``0}') | An list of entities to delete. |
| keyColumnName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The column that contains the Key/Id that will be used to recognize the record to delete |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-Delete``1-Dapper-TQuery-TQueryable{``0}-'></a>
### Delete\`\`1(tQuery) `method`

##### Summary

Deletes all records of the TQuery recordset on the database table.

##### Returns

The number of records deleted successfully.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the update command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-Delete``1-Dapper-TQuery-TQueryableExtended{``0}-'></a>
### Delete\`\`1(tQuery) `method`

##### Summary

Deletes all records of the TQuery recordset on the database table.

##### Returns

An [TQueryableDelete\`1](#T-Dapper-TQuery-TQueryableDelete`1 'Dapper.TQuery.TQueryableDelete`1') instance, which the SQL command will delete records in the database, and [Execute](#M-Dapper-TQuery-TQueryExecute`1-Execute 'Dapper.TQuery.TQueryExecute`1.Execute') will return the number of records deleted successfully.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to perform the update command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-Delete``1-Dapper-TQuery-TQueryable{``0},``0,System-String-'></a>
### Delete\`\`1(tQuery,entity,keyColumnName) `method`

##### Summary

Deletes an entity from table.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the delete command. |
| entity | [\`\`0](#T-``0 '``0') | An single entity to delete. |
| keyColumnName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The column name of the primary key. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-Find``1-Dapper-TQuery-TQueryable{``0},System-Int64,System-String-'></a>
### Find\`\`1(tQuery,id,keyColumnName) `method`

##### Summary

Returns a single entity by a single id from table.
Id must be marked with [Key] attribute.

##### Returns

The record in TQuery recordset with the given id, or NULL if id not found.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1'). |
| id | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Id of the entity to get, must be marked with [Key] attribute |
| keyColumnName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The column name of the primary key. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table |  |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-Find``1-Dapper-TQuery-TQueryable{``0},System-Int64[],System-String-'></a>
### Find\`\`1(tQuery,ids,keyColumnName) `method`

##### Summary

Returns a list of entities from table by a list of given ids.
Id must be marked with [Key] attribute.

##### Returns

The records in TQuery recordset with the given ids, or NULL if no id was found.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1'). |
| ids | [System.Int64[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64[] 'System.Int64[]') | Id of the entity to get, must be marked with [Key] attribute |
| keyColumnName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The column name of the primary key. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table |  |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-GetAll``1-Dapper-TQuery-TQueryable{``0}-'></a>
### GetAll\`\`1(tQuery) `method`

##### Summary

Returns a list of all entities from table.

##### Returns

All records in TQuery table.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1'). |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table |  |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-InsertAndReturnId``1-Dapper-TQuery-TQueryable{``0},``0-'></a>
### InsertAndReturnId\`\`1(tQuery,entity) `method`

##### Summary

Inserts an entity into table and returns identity id.

##### Returns

Identity id of the new inserted record.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the insert command. |
| entity | [\`\`0](#T-``0 '``0') | An single entity to insert. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-InsertListAndReturnIds``1-Dapper-TQuery-TQueryable{``0},System-Collections-Generic-List{``0},System-String-'></a>
### InsertListAndReturnIds\`\`1(tQuery,entities,keyColumnName) `method`

##### Summary

Inserts a list of entities into table and returns a list of identity ids.

##### Returns

List of identity ids of the new inserted records.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the insert command. |
| entities | [System.Collections.Generic.List{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{``0}') | An list of entities to insert. |
| keyColumnName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The column that contains the Key/Id that will be used to return |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-InsertList``1-Dapper-TQuery-TQueryable{``0},System-Collections-Generic-List{``0}-'></a>
### InsertList\`\`1(tQuery,entities) `method`

##### Summary

Inserts a list of entities into table.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the insert command. |
| entities | [System.Collections.Generic.List{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{``0}') | An list of entities to insert. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-Insert``1-Dapper-TQuery-TQueryable{``0},``0-'></a>
### Insert\`\`1(tQuery,entity) `method`

##### Summary

Inserts an entity into table.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the insert command. |
| entity | [\`\`0](#T-``0 '``0') | An single entity to insert. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-UpdateList``1-Dapper-TQuery-TQueryable{``0},System-Collections-Generic-List{``0},System-String-'></a>
### UpdateList\`\`1(tQuery,entities,keyColumnName) `method`

##### Summary

Updates a list of entities in table.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the update command. |
| entities | [System.Collections.Generic.List{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{``0}') | An list of entities to update. |
| keyColumnName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The column that contains the Key/Id that will be used to recognize the record to update |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-Update``1-Dapper-TQuery-TQueryable{``0},``0,System-String-'></a>
### Update\`\`1(tQuery,entity,keyColumnName) `method`

##### Summary

Updates an entity in table.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the update command. |
| entity | [\`\`0](#T-``0 '``0') | An single entity to update. |
| keyColumnName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The column name of the primary key. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-Update``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,``0}}-'></a>
### Update\`\`1(tQuery,expression) `method`

##### Summary

Updates one or more columns on all records of the TQuery recordset to the database table by the predicate assignment(s).

##### Returns

The number of records updated successfully.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the update command. |
| expression | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``0}}') | The columns to be updated with their new value assignment.
Example: TQuery<Sample>().Update(x => new Sample { MyProperty = x.MyInteger + 5, MyString = null, MyBool = true, MyOtherString = "something" }) |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryCrudExtensions-Update``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,``0}}-'></a>
### Update\`\`1(tQuery,assignment) `method`

##### Summary

Updates one or more columns on all records of the TQuery recordset to the database table by the predicate assignment(s).

##### Returns

An [TQueryableUpdate\`1](#T-Dapper-TQuery-TQueryableUpdate`1 'Dapper.TQuery.TQueryableUpdate`1') instance, which the SQL command will update records in the database, and [Execute](#M-Dapper-TQuery-TQueryExecute`1-Execute 'Dapper.TQuery.TQueryExecute`1.Execute') will return the number of records updated successfully.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to perform the update command. |
| assignment | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``0}}') | The columns to be updated with their new value assignment.
Example: TQuery<Sample>().Update(x => new Sample { MyProperty = x.MyInteger + 5, MyString = null, MyBool = true, MyOtherString = "something" }) |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='T-Dapper-TQuery-TQueryDatabase'></a>
## TQueryDatabase `type`

##### Namespace

Dapper.TQuery

##### Summary

An [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') instanse which will be used to handle with all tables at once on the Database with Dapper.TQuery method extensions.
Like create/drop all tables, get all table defenitions and compare with the code tables, and more.

<a name='M-Dapper-TQuery-TQueryDatabase-Execute'></a>
### Execute() `method`

##### Summary

Execute TQuery SQL command.

##### Parameters

This method has no parameters.

<a name='M-Dapper-TQuery-TQueryDatabase-ExecuteAsync'></a>
### ExecuteAsync() `method`

##### Summary

Execute TQuery SQL command asynchronously using Task.

##### Parameters

This method has no parameters.

<a name='T-Dapper-TQuery-TQueryDatabaseExtended'></a>
## TQueryDatabaseExtended `type`

##### Namespace

Dapper.TQuery

##### Summary

An [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') instanse which will be used to handle with all tables at once on the Database with Dapper.TQuery method extensions, with some advanced options of the TQuery library, to read/modify the generated SQL command, and more.

<a name='M-Dapper-TQuery-TQueryDatabaseExtended-Execute'></a>
### Execute() `method`

##### Summary

Execute TQuery SQL command.

##### Parameters

This method has no parameters.

<a name='M-Dapper-TQuery-TQueryDatabaseExtended-ExecuteAsync'></a>
### ExecuteAsync() `method`

##### Summary

Execute TQuery SQL command asynchronously using Task.

##### Parameters

This method has no parameters.

<a name='T-Dapper-TQuery-TQueryExecute`1'></a>
## TQueryExecute\`1 `type`

##### Namespace

Dapper.TQuery

<a name='M-Dapper-TQuery-TQueryExecute`1-Execute'></a>
### Execute() `method`

##### Summary

Execute TQuery SQL command.

##### Returns

The number of rows affected.

##### Parameters

This method has no parameters.

<a name='M-Dapper-TQuery-TQueryExecute`1-ExecuteAsync'></a>
### ExecuteAsync() `method`

##### Summary

Execute TQuery SQL command asynchronously using Task.

##### Returns

The number of rows affected.

##### Parameters

This method has no parameters.

<a name='M-Dapper-TQuery-TQueryExecute`1-ToSqlString'></a>
### ToSqlString() `method`

##### Summary

Returns the TQuery generated Sql command.
To modify the Sql command manually, use the TQueryExtended method,
and then use the ModifySqlString or ReplaceInSqlString method.

##### Returns

TQuery generated Sql command as a String.

##### Parameters

This method has no parameters.

<a name='T-Dapper-TQuery-TQueryGet`1'></a>
## TQueryGet\`1 `type`

##### Namespace

Dapper.TQuery

<a name='M-Dapper-TQuery-TQueryGet`1-AsEnumerable'></a>
### AsEnumerable() `method`

##### Summary

Executes a query, returning an IEnumerable object with the data typed as T.

##### Returns

A sequence of data of the supplied table type; an instance
is created per row, and a direct column-name===member-name mapping is assumed
(case insensitive).

##### Parameters

This method has no parameters.

<a name='M-Dapper-TQuery-TQueryGet`1-ToList'></a>
### ToList() `method`

##### Summary

Executes a query, returning an List object with the data typed as T.

##### Returns

A sequence of data of the supplied table type; an instance
is created per row, and a direct column-name===member-name mapping is assumed
(case insensitive).

##### Parameters

This method has no parameters.

<a name='M-Dapper-TQuery-TQueryGet`1-ToListAsync'></a>
### ToListAsync() `method`

##### Summary

Execute a query asynchronously using Task, returning an List object with the data typed as T.

##### Returns

A sequence of data of the supplied table type; an instance
is created per row, and a direct column-name===member-name mapping is assumed
(case insensitive).

##### Parameters

This method has no parameters.

<a name='M-Dapper-TQuery-TQueryGet`1-ToSqlString'></a>
### ToSqlString() `method`

##### Summary

Returns the TQuery generated Sql command.
To modify the Sql command manually, use the TQueryExtended method,
and then use the [ModifySqlString\`\`1](#M-Dapper-TQuery-TQueryStartExtensions-ModifySqlString``1-Dapper-TQuery-TQueryableExtended{``0},System-String- 'Dapper.TQuery.TQueryStartExtensions.ModifySqlString``1(Dapper.TQuery.TQueryableExtended{``0},System.String)') method.

##### Returns

TQuery generated Sql command as a String.

##### Parameters

This method has no parameters.

<a name='T-Dapper-TQuery-TQueryLinqExtensions'></a>
## TQueryLinqExtensions `type`

##### Namespace

Dapper.TQuery

##### Summary

Use  with most of  methods as an
[IQueryable](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.IQueryable 'System.Linq.IQueryable') object without downloading the records. .

<a name='M-Dapper-TQuery-TQueryLinqExtensions-All``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}-'></a>
### All\`\`1(tQuery,predicate) `method`

##### Summary

Determines whether all records of a TQuery recordset satisfy a condition.

##### Returns

true if every record of the TQuery recordset passes the test in the specified
predicate, or if the recordset is empty; otherwise, false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to apply the predicate to. |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}}') | A function to test each record for a condition. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | TQuery or predicate is null. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-All``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}-'></a>
### All\`\`1(tQuery,predicate) `method`

##### Summary

Determines whether all records of a TQuery recordset satisfy a condition.

##### Returns

An [TQueryableBool\`1](#T-Dapper-TQuery-TQueryableBool`1 'Dapper.TQuery.TQueryableBool`1') instance, which the SQL command will return true if every record of the TQuery recordset passes the test in the specified
predicate, or if the recordset is empty; otherwise, false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to apply the predicate to. |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}}') | A function to test each record for a condition. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | TQuery or predicate is null. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Any``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}-'></a>
### Any\`\`1(tQuery,predicate) `method`

##### Summary

Determines whether any record of a TQuery recordset satisfy a condition.

##### Returns

true if the TQuery recordset is not empty and at least one of its records passes
the test in the specified predicate; otherwise, false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to apply the predicate to. |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}}') | A function to test each record for a condition. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | TQuery or predicate is null. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Any``1-Dapper-TQuery-TQueryable{``0}-'></a>
### Any\`\`1(tQuery) `method`

##### Summary

Determines whether a TQuery recordset contains any records.

##### Returns

true if the TQuery recordset contains any records; otherwise, false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | The [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to check for emptiness. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | TQuery is null. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Any``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}-'></a>
### Any\`\`1(tQuery,predicate) `method`

##### Summary

Determines whether any record of a TQuery recordset satisfy a condition.

##### Returns

An [TQueryableBool\`1](#T-Dapper-TQuery-TQueryableBool`1 'Dapper.TQuery.TQueryableBool`1') instance, which the SQL command will return true if the TQuery recordset is not empty and at least one of its records passes
the test in the specified predicate; otherwise, false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to apply the predicate to. |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}}') | A function to test each record for a condition. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | TQuery or predicate is null. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Any``1-Dapper-TQuery-TQueryableExtended{``0}-'></a>
### Any\`\`1(tQuery) `method`

##### Summary

Determines whether a TQuery recordset contains any records.

##### Returns

An [TQueryableBool\`1](#T-Dapper-TQuery-TQueryableBool`1 'Dapper.TQuery.TQueryableBool`1') instance, which the SQL command will return
true if the TQuery recordset contains any records; otherwise, false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | The [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to check for emptiness. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | TQuery is null. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Bottom``1-Dapper-TQuery-TQueryable{``0},System-Int32-'></a>
### Bottom\`\`1(tQuery,count) `method`

##### Summary

Returns a specified number of contiguous records from the end of a TQuery recordset.

##### Returns

An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains the specified number of records from
the end of TQuery recordset.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains the queryable table to apply the predicate to. |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of records to return. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-FirstOrDefault``1-Dapper-TQuery-TQueryable{``0}-'></a>
### FirstOrDefault\`\`1(tQuery) `method`

##### Summary

Executes a single-row query, returning the first record of the TQuery recordset, or NULL if no record is found.

##### Returns

NULL if TQuery recordset is empty or if no record is found; otherwise, the first record in TQuery recordset.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1'). |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-FirstOrDefault``1-Dapper-TQuery-TQueryableExtended{``0}-'></a>
### FirstOrDefault\`\`1(tQuery) `method`

##### Summary

Executes a single-row query, returning the first record of the TQuery recordset, or NULL if no record is found.

##### Returns

NULL if TQuery recordset is empty or if no record is found; otherwise, the first record in TQuery recordset.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1'). |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-FirstOrDefault``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}-'></a>
### FirstOrDefault\`\`1(tQuery,predicate) `method`

##### Summary

Executes a single-row query, returning the first record of the TQuery recordset that satisfies a specified condition, or NULL if no such record is found.

##### Returns

NULL if TQuery recordset is empty or if no record passes the test specified
by predicate; otherwise, the first record in TQuery recordset that passes the test specified
by predicate.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to apply the predicate to. |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}}') | A function to test each record for a condition. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-FirstOrDefault``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}-'></a>
### FirstOrDefault\`\`1(tQuery,predicate) `method`

##### Summary

Executes a single-row query, returning the first record of the TQuery recordset that satisfies a specified condition, or NULL if no such record is found.

##### Returns

NULL if TQuery recordset is empty or if no record passes the test specified
by predicate; otherwise, the first record in TQuery recordset that passes the test specified
by predicate.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to apply the predicate to. |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}}') | A function to test each record for a condition. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-First``1-Dapper-TQuery-TQueryable{``0}-'></a>
### First\`\`1(tQuery) `method`

##### Summary

Executes a single-row query, returning the first record of the TQuery recordset.

##### Returns

The first record in the TQuery recordset.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1'). |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-First``1-Dapper-TQuery-TQueryableExtended{``0}-'></a>
### First\`\`1(tQuery) `method`

##### Summary

Executes a single-row query, returning the first record of the TQuery recordset.

##### Returns

The first record in the TQuery recordset.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1'). |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-First``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}-'></a>
### First\`\`1(tQuery,predicate) `method`

##### Summary

Executes a single-row query, returning the first record of the TQuery recordset that satisfies a specified condition.

##### Returns

The first record in the TQuery recordset that passes the test in the specified predicate function.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to apply the predicate to. |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}}') | A function to test each record for a condition. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-First``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}-'></a>
### First\`\`1(tQuery,predicate) `method`

##### Summary

Executes a single-row query, returning the first record of the TQuery recordset that satisfies a specified condition.

##### Returns

The first record in the TQuery recordset that passes the test in the specified predicate function.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to apply the predicate to. |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}}') | A function to test each record for a condition. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Join``4-Dapper-TQuery-TQueryable{``0},Dapper-TQuery-TQueryable{``1},System-Linq-Expressions-Expression{System-Func{``0,``2}},System-Linq-Expressions-Expression{System-Func{``1,``2}},System-Linq-Expressions-Expression{System-Func{``0,``1,``3}},Dapper-TQuery-JoinType-'></a>
### Join\`\`4(outer,inner,outerKeySelector,innerKeySelector,resultSelector,joinType) `method`

##### Summary

Correlates the records of two TQuery recordsets based on matching keys.

##### Returns

An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that has records of type TResult obtained by performing
an inner join on two TQuery recordsets.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outer | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | The first [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') TQuery recordset to join. |
| inner | [Dapper.TQuery.TQueryable{\`\`1}](#T-Dapper-TQuery-TQueryable{``1} 'Dapper.TQuery.TQueryable{``1}') | The second [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') TQuery recordset to join to the first TQuery recordset. |
| outerKeySelector | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`2}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``2}}') | A function to extract the join key from each record of the first recordset. |
| innerKeySelector | [System.Linq.Expressions.Expression{System.Func{\`\`1,\`\`2}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``1,``2}}') | A function to extract the join key from each record of the second recordset. |
| resultSelector | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`1,\`\`3}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``1,``3}}') | A function to create a result record from two joined table records. |
| joinType | [Dapper.TQuery.JoinType](#T-Dapper-TQuery-JoinType 'Dapper.TQuery.JoinType') | A join type selected by the Dapper.TQuery.JoinType enum. Available options: InnerJoin, LeftJoin, RightJoin, FullJoin. If no option is selected, The default will be InnerJoin. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TOuter | The table type of the records of the first table. |
| TInner | The table type of the records of the second/joined table. |
| TKey | The type of the keys returned by the key selector functions. |
| TResult | The type of the result records. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-OrderByDescending``2-Dapper-TQuery-TQueryable{``0},System-Func{``0,``1}-'></a>
### OrderByDescending\`\`2(tQuery,keySelector) `method`

##### Summary

Sorts the records of a TQuery recordset in descending order according to a key.

##### Returns

An [TQueryableOrder\`1](#T-Dapper-TQuery-TQueryableOrder`1 'Dapper.TQuery.TQueryableOrder`1') whose records are sorted according to a key.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains the queryable table to apply the order predicate to. |
| keySelector | [System.Func{\`\`0,\`\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0,``1}') | A function to extract a field from an TQuery recordset |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |
| TKey | The type of the key returned by the function that is represented by keySelector. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-OrderBy``2-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,``1}}-'></a>
### OrderBy\`\`2(tQuery,keySelector) `method`

##### Summary

Sorts the records of a TQuery recordset in ascending order according to a key.

##### Returns

An [TQueryableOrder\`1](#T-Dapper-TQuery-TQueryableOrder`1 'Dapper.TQuery.TQueryableOrder`1') whose records are sorted according to a key.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains the queryable table to apply the order predicate to. |
| keySelector | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``1}}') | A function to extract a field from an TQuery recordset |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |
| TKey | The type of the key returned by the function that is represented by keySelector. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Select``2-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,``1}}-'></a>
### Select\`\`2(tQuery,selector) `method`

##### Summary

Projects the TQuery recordset into a new form of a result table by selecting specific columns or calculations to retrieve from the table.

##### Returns

An [TQueryableSelect\`1](#T-Dapper-TQuery-TQueryableSelect`1 'Dapper.TQuery.TQueryableSelect`1') whose records are projected into a new form of a record result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains an queryable table to retrieve the new result type. |
| selector | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``1}}') | An selection of the columns or calculations to be retrieved from the TQuery recordset.
Example: tQuery.(x=> new { FullName = x.FirstName + x.LastName, Id = x.Id, AfterTax = x.Total * 1.15 }); |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |
| TResult | The new form type of the fields and calculations returned by selector. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Select``2-Dapper-TQuery-TQueryableOrder{``0},System-Linq-Expressions-Expression{System-Func{``0,``1}}-'></a>
### Select\`\`2(tQuery,selector) `method`

##### Summary

Projects the TQuery recordset into a new form of a result table by selecting specific columns or calculations to retrieve from the table.

##### Returns

An [TQueryableSelect\`1](#T-Dapper-TQuery-TQueryableSelect`1 'Dapper.TQuery.TQueryableSelect`1') whose records are projected into a new form of a record result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableOrder{\`\`0}](#T-Dapper-TQuery-TQueryableOrder{``0} 'Dapper.TQuery.TQueryableOrder{``0}') | An [TQueryableOrder\`1](#T-Dapper-TQuery-TQueryableOrder`1 'Dapper.TQuery.TQueryableOrder`1') that contains an ordered queryable table to retrieve the new result type. |
| selector | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``1}}') | An selection of the columns or calculations to be retrieved from the TQuery recordset.
Example: tQuery.(x=> new { FullName = x.FirstName + x.LastName, Id = x.Id, AfterTax = x.Total * 1.15 }); |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |
| TResult | The new form type of the fields and calculations returned by selector. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-SingleOrDefault``1-Dapper-TQuery-TQueryable{``0}-'></a>
### SingleOrDefault\`\`1(tQuery) `method`

##### Summary

Returning the only record of the TQuery recordset, or NULL if no such record is found, and throws an exception if there is not exactly one record.

##### Returns

NULL if TQuery recordset is empty or if no record found; otherwise, the single record in TQuery recordset.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to apply the predicate to. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-SingleOrDefault``1-Dapper-TQuery-TQueryableExtended{``0}-'></a>
### SingleOrDefault\`\`1(tQuery) `method`

##### Summary

Returning the only record of the TQuery recordset, or NULL if no such record is found, and throws an exception if there is not exactly one record.

##### Returns

NULL if TQuery recordset is empty or if no record found; otherwise, the single record in TQuery recordset.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to apply the predicate to. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-SingleOrDefault``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}-'></a>
### SingleOrDefault\`\`1(tQuery,predicate) `method`

##### Summary

Returning the only record of the TQuery recordset that satisfies a specified condition, or NULL if no such record is found, and throws an exception if there is not exactly one record that satisfies the predicate function.

##### Returns

NULL if TQuery recordset is empty or if no record passes the test specified
by predicate; otherwise, the single record in TQuery recordset that passes the test specified
by predicate.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to apply the predicate to. |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}}') | A function to test each record for a condition. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-SingleOrDefault``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}-'></a>
### SingleOrDefault\`\`1(tQuery,predicate) `method`

##### Summary

Returning the only record of the TQuery recordset that satisfies a specified condition, or NULL if no such record is found, and throws an exception if there is not exactly one record that satisfies the predicate function.

##### Returns

NULL if TQuery recordset is empty or if no record passes the test specified
by predicate; otherwise, the single record in TQuery recordset that passes the test specified
by predicate.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to apply the predicate to. |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}}') | A function to test each record for a condition. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Single``1-Dapper-TQuery-TQueryable{``0}-'></a>
### Single\`\`1(tQuery) `method`

##### Summary

Returning the only record of the TQuery recordset, and throws an exception if there is not exactly one record.

##### Returns

The single record in the TQuery recordset.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to apply the predicate to. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Single``1-Dapper-TQuery-TQueryableExtended{``0}-'></a>
### Single\`\`1(tQuery) `method`

##### Summary

Returning the only record of the TQuery recordset, and throws an exception if there is not exactly one record.

##### Returns

The single record in the TQuery recordset.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to apply the predicate to. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Single``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}-'></a>
### Single\`\`1(tQuery,predicate) `method`

##### Summary

Returning the only record of the TQuery recordset that satisfies a specified condition, and throws an exception if there is not exactly one record that satisfies the predicate function.

##### Returns

The single record in the TQuery recordset that passes the test in the specified predicate function.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to apply the predicate to. |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}}') | A function to test each record for a condition. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Single``1-Dapper-TQuery-TQueryableExtended{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}-'></a>
### Single\`\`1(tQuery,predicate) `method`

##### Summary

Returning the only record of the TQuery recordset that satisfies a specified condition, and throws an exception if there is not exactly one record that satisfies the predicate function.

##### Returns

The single record in the TQuery recordset that passes the test in the specified predicate function.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to apply the predicate to. |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}}') | A function to test each record for a condition. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Skip``1-Dapper-TQuery-TQueryable{``0},System-Int32-'></a>
### Skip\`\`1(tQuery,count) `method`

##### Summary

Bypasses a specified number of records in a TQuery recordset and then returns the remaining records.

##### Returns

An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains records that occur after the specified 
index in the TQuery recordset.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains the queryable table to apply the predicate to. |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of records to skip before returning the remaining records. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Take``1-Dapper-TQuery-TQueryable{``0},System-Int32-'></a>
### Take\`\`1(tQuery,count) `method`

##### Summary

Returns a specified number of contiguous records from the start of a TQuery recordset.

##### Returns

An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains the specified number of records from
the start of TQuery recordset.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains the queryable table to apply the predicate to. |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of records to return. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-ThenByDescending``2-Dapper-TQuery-TQueryableOrder{``0},System-Linq-Expressions-Expression{System-Func{``0,``1}}-'></a>
### ThenByDescending\`\`2(tQuery,keySelector) `method`

##### Summary

Performs a subsequent ordering of a TQuery recordset in descending order according to a key.

##### Returns

An [TQueryableOrder\`1](#T-Dapper-TQuery-TQueryableOrder`1 'Dapper.TQuery.TQueryableOrder`1') whose records are sorted according to a key.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableOrder{\`\`0}](#T-Dapper-TQuery-TQueryableOrder{``0} 'Dapper.TQuery.TQueryableOrder{``0}') | An [TQueryableOrder\`1](#T-Dapper-TQuery-TQueryableOrder`1 'Dapper.TQuery.TQueryableOrder`1') that contains the ordered queryable table to apply the subsequent order predicate to. |
| keySelector | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``1}}') | A function to extract a field from an TQuery recordset |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |
| TKey | The type of the key returned by the function that is represented by keySelector. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-ThenBy``2-Dapper-TQuery-TQueryableOrder{``0},System-Linq-Expressions-Expression{System-Func{``0,``1}}-'></a>
### ThenBy\`\`2(tQuery,keySelector) `method`

##### Summary

Performs a subsequent ordering of a TQuery recordset in ascending order according to a key.

##### Returns

An [TQueryableOrder\`1](#T-Dapper-TQuery-TQueryableOrder`1 'Dapper.TQuery.TQueryableOrder`1') whose records are sorted according to a key.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableOrder{\`\`0}](#T-Dapper-TQuery-TQueryableOrder{``0} 'Dapper.TQuery.TQueryableOrder{``0}') | An [TQueryableOrder\`1](#T-Dapper-TQuery-TQueryableOrder`1 'Dapper.TQuery.TQueryableOrder`1') that contains the ordered queryable table to apply the subsequent order predicate to. |
| keySelector | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``1}}') | A function to extract a field from an TQuery recordset |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |
| TKey | The type of the key returned by the function that is represented by keySelector. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Top``1-Dapper-TQuery-TQueryable{``0},System-Int32-'></a>
### Top\`\`1(tQuery,count) `method`

##### Summary

Returns a specified number of contiguous records from the start of a TQuery recordset.

##### Returns

An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains the specified number of records from
the start of TQuery recordset.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains the queryable table to apply the predicate to. |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of records to return. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryLinqExtensions-Where``1-Dapper-TQuery-TQueryable{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Boolean}}-'></a>
### Where\`\`1(tQuery,predicate) `method`

##### Summary

Filters a TQuery recordset based on a predicate.

##### Returns

An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains records from the input sequence that
satisfy the condition specified by predicate.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains the queryable table to apply the predicate to. |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}}') | A function to test each element for a condition. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='T-Dapper-TQuery-TQueryStartExtensions'></a>
## TQueryStartExtensions `type`

##### Namespace

Dapper.TQuery

##### Summary

The start point of using this library.

Initialize a new [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') instanse, to query and/or modify the table with TQuery method extensions.
Or [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') instanse, for more advanced options.

Initialize a new [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') instanse, to modify the Database table defenitions with TQuery method extensions.
Or [TQueryDatabaseExtended](#T-Dapper-TQuery-TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended') instanse, for more advanced options.

<a name='M-Dapper-TQuery-TQueryStartExtensions-ModifySqlString``1-Dapper-TQuery-TQueryableExtended{``0},System-String-'></a>
### ModifySqlString\`\`1(tQuery,sql) `method`

##### Summary

Modifies manually the TQuery SQL command with any given string.

##### Returns

An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') instanse with the updated SQL command.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains the queryable table to apply the predicate to. |
| sql | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A given string for SQL command. |

<a name='M-Dapper-TQuery-TQueryStartExtensions-ReplaceInSqlString``1-Dapper-TQuery-TQueryableExtended{``0},System-String,System-String-'></a>
### ReplaceInSqlString\`\`1(tQuery,oldValue,newValue) `method`

##### Summary

Replaces parts of the TQuery SQL command.
Use this method to replace any part of the SQL string according to the Database language.

##### Returns

An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') instanse with the updated SQL command.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') that contains the queryable table to apply the predicate to. |
| oldValue | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Old value |
| newValue | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | New value |

<a name='M-Dapper-TQuery-TQueryStartExtensions-TQueryDbExtended``1-System-Data-SqlClient-SqlConnection,Dapper-TQuery-SqlDialect-'></a>
### TQueryDbExtended\`\`1(sqlConnection,sqlDialect) `method`

##### Summary

Initializes a new instance of the [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') class.

##### Returns

An [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') instanse which will be used to modify the Database table defenitions with TQuery method extensions with advanced options of the TQuery library, to read/modify the generated SQL command, and more.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlConnection | [System.Data.SqlClient.SqlConnection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Data.SqlClient.SqlConnection 'System.Data.SqlClient.SqlConnection') | The SqlConnection to be used to connect to the Server Database. |
| sqlDialect | [Dapper.TQuery.SqlDialect](#T-Dapper-TQuery-SqlDialect 'Dapper.TQuery.SqlDialect') | The relevant [SqlDialect](#T-Dapper-TQuery-SqlDialect 'Dapper.TQuery.SqlDialect') for the current database. Available options: SQL Server, MySQL, Oracle, SQLite, and PostgreSQL.
these are all different databases that have their own slightly different SQL dialects. 
If no dialect was given, the default dialect [SqlServer](#F-Dapper-TQuery-SqlDialect-SqlServer 'Dapper.TQuery.SqlDialect.SqlServer') will be used. |

<a name='M-Dapper-TQuery-TQueryStartExtensions-TQueryDb``1-System-Data-SqlClient-SqlConnection,Dapper-TQuery-SqlDialect-'></a>
### TQueryDb\`\`1(sqlConnection,sqlDialect) `method`

##### Summary

Initializes a new instance of the [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') class.

##### Returns

An [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') instanse which will be used to modify the Database table defenitions with TQuery method extensions.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlConnection | [System.Data.SqlClient.SqlConnection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Data.SqlClient.SqlConnection 'System.Data.SqlClient.SqlConnection') | The SqlConnection to be used to connect to the Server Database. |
| sqlDialect | [Dapper.TQuery.SqlDialect](#T-Dapper-TQuery-SqlDialect 'Dapper.TQuery.SqlDialect') | The relevant [SqlDialect](#T-Dapper-TQuery-SqlDialect 'Dapper.TQuery.SqlDialect') for the current database. Available options: SQL Server, MySQL, Oracle, SQLite, and PostgreSQL.
these are all different databases that have their own slightly different SQL dialects. 
If no dialect was given, the default dialect [SqlServer](#F-Dapper-TQuery-SqlDialect-SqlServer 'Dapper.TQuery.SqlDialect.SqlServer') will be used. |

<a name='M-Dapper-TQuery-TQueryStartExtensions-TQueryExtended``1-System-Data-SqlClient-SqlConnection,Dapper-TQuery-SqlDialect-'></a>
### TQueryExtended\`\`1(sqlConnection,sqlDialect) `method`

##### Summary

Initializes a new instance of the [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') class when taken a class type that contains the [Table] attribute.

##### Returns

An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') instanse which will be used to query and/or modify the table with TQuery method extensions with advanced options of the TQuery library, to read/modify the generated SQL command, and more.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlConnection | [System.Data.SqlClient.SqlConnection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Data.SqlClient.SqlConnection 'System.Data.SqlClient.SqlConnection') | The SqlConnection to be used to connect to the Server Database. |
| sqlDialect | [Dapper.TQuery.SqlDialect](#T-Dapper-TQuery-SqlDialect 'Dapper.TQuery.SqlDialect') | The relevant [SqlDialect](#T-Dapper-TQuery-SqlDialect 'Dapper.TQuery.SqlDialect') for the current database. Available options: SQL Server, MySQL, Oracle, SQLite, and PostgreSQL.
these are all different databases that have their own slightly different SQL dialects. 
If no dialect was given, the default dialect [SqlServer](#F-Dapper-TQuery-SqlDialect-SqlServer 'Dapper.TQuery.SqlDialect.SqlServer') will be used. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryStartExtensions-TQuery``1-System-Data-SqlClient-SqlConnection,Dapper-TQuery-SqlDialect-'></a>
### TQuery\`\`1(sqlConnection,sqlDialect) `method`

##### Summary

Initializes a new instance of the [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') class when taken a class type that contains the [Table] attribute.

##### Returns

An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') instanse which will be used to query and/or modify the table with TQuery method extensions.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlConnection | [System.Data.SqlClient.SqlConnection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Data.SqlClient.SqlConnection 'System.Data.SqlClient.SqlConnection') | The SqlConnection to be used to connect to the Server Database. |
| sqlDialect | [Dapper.TQuery.SqlDialect](#T-Dapper-TQuery-SqlDialect 'Dapper.TQuery.SqlDialect') | The relevant [SqlDialect](#T-Dapper-TQuery-SqlDialect 'Dapper.TQuery.SqlDialect') for the current database. Available options: SQL Server, MySQL, Oracle, SQLite, and PostgreSQL.
these are all different databases that have their own slightly different SQL dialects. 
If no dialect was given, the default dialect [SqlServer](#F-Dapper-TQuery-SqlDialect-SqlServer 'Dapper.TQuery.SqlDialect.SqlServer') will be used. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='T-Dapper-TQuery-TQueryTableExtensions'></a>
## TQueryTableExtensions `type`

##### Namespace

Dapper.TQuery

##### Summary

Handle table defenitions, create/modify/delete tables based on the code table classes, and compare between server database and code tables, and more.
Use Code First feature, or/and modify the database from the code, with just one or two lines of code.

<a name='M-Dapper-TQuery-TQueryTableExtensions-CreateAllTables-Dapper-TQuery-TQueryDatabase-'></a>
### CreateAllTables(tQuery) `method`

##### Summary

Creates all Tables on the server database, based on the code classes with [Table] attribute.
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') | An [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') to perform the Create All Tables command. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-CreateAllTables-Dapper-TQuery-TQueryDatabaseExtended-'></a>
### CreateAllTables(tQuery) `method`

##### Summary

Creates all Tables on the server database, based on the code classes with [Table] attribute.
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.

##### Returns

An [TQueryDatabaseExtended](#T-Dapper-TQuery-TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended') instance, which the SQL command will create all Tables on the database, and [Execute](#M-Dapper-TQuery-TQueryExecute`1-Execute 'Dapper.TQuery.TQueryExecute`1.Execute') will execute the Create All Tables command.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryDatabaseExtended](#T-Dapper-TQuery-TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended') | An [TQueryDatabaseExtended](#T-Dapper-TQuery-TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended') to perform the Create All Tables command. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-CreateAllTablesIfNotExists-Dapper-TQuery-TQueryDatabase-'></a>
### CreateAllTablesIfNotExists(tQuery) `method`

##### Summary

Checks each table if exists on the database, and creates the non-exists Tables on the server database, based on the code classes with [Table] attribute.
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') | An [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') to perform the Create All Tables command. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-CreateAllTablesIfNotExists-Dapper-TQuery-TQueryDatabaseExtended-'></a>
### CreateAllTablesIfNotExists(tQuery) `method`

##### Summary

Checks each table if exists on the database, and creates the non-exists Tables on the server database, based on the code classes with [Table] attribute.
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.

##### Returns

An [TQueryDatabaseExtended](#T-Dapper-TQuery-TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended') instance, which the SQL command will create all non-exists Tables on the database, and [Execute](#M-Dapper-TQuery-TQueryExecute`1-Execute 'Dapper.TQuery.TQueryExecute`1.Execute') will execute the Create All Tables command.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryDatabaseExtended](#T-Dapper-TQuery-TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended') | An [TQueryDatabaseExtended](#T-Dapper-TQuery-TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended') to perform the Create All Tables command. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-CreateTableIfNotExists``1-Dapper-TQuery-TQueryable{``0}-'></a>
### CreateTableIfNotExists\`\`1(tQuery) `method`

##### Summary

Creates a Table on the server database if not exists, based on the code table properties.
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the Create Table command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-CreateTableIfNotExists``1-Dapper-TQuery-TQueryableExtended{``0}-'></a>
### CreateTableIfNotExists\`\`1(tQuery) `method`

##### Summary

Creates a Table on the server database if not exists, based on the code table properties.
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.

##### Returns

An [TQueryableCreate\`1](#T-Dapper-TQuery-TQueryableCreate`1 'Dapper.TQuery.TQueryableCreate`1') instance, which the SQL command will Create the Table in the database, and [Execute](#M-Dapper-TQuery-TQueryExecute`1-Execute 'Dapper.TQuery.TQueryExecute`1.Execute') will execute the Create Table command.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to perform the Create Table command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-CreateTable``1-Dapper-TQuery-TQueryable{``0}-'></a>
### CreateTable\`\`1(tQuery) `method`

##### Summary

Creates a Table on the server database, based on the code table properties.
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the Create Table command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-CreateTable``1-Dapper-TQuery-TQueryableExtended{``0}-'></a>
### CreateTable\`\`1(tQuery) `method`

##### Summary

Creates a Table on the server database, based on the code table properties.
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.

##### Returns

An [TQueryableCreate\`1](#T-Dapper-TQuery-TQueryableCreate`1 'Dapper.TQuery.TQueryableCreate`1') instance, which the SQL command will Create the Table in the database, and [Execute](#M-Dapper-TQuery-TQueryExecute`1-Execute 'Dapper.TQuery.TQueryExecute`1.Execute') will execute the Create Table command.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to perform the Create Table command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-DropAllTables-Dapper-TQuery-TQueryDatabase-'></a>
### DropAllTables(tQuery) `method`

##### Summary

Removes all Tables on the server database, based on the code classes with [Table] attribute.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') | An [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') to perform the Drop All Tables command. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-DropAllTables-Dapper-TQuery-TQueryDatabaseExtended-'></a>
### DropAllTables(tQuery) `method`

##### Summary

Removes all Tables on the server database, based on the code classes with [Table] attribute.

##### Returns

An [TQueryDatabaseExtended](#T-Dapper-TQuery-TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended') instance, which the SQL command will remove all Tables on the database, and [Execute](#M-Dapper-TQuery-TQueryExecute`1-Execute 'Dapper.TQuery.TQueryExecute`1.Execute') will execute the Drop All Tables command.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryDatabaseExtended](#T-Dapper-TQuery-TQueryDatabaseExtended 'Dapper.TQuery.TQueryDatabaseExtended') | An [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') to perform the Drop All Tables command. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-DropTableIfExists``1-Dapper-TQuery-TQueryable{``0}-'></a>
### DropTableIfExists\`\`1(tQuery) `method`

##### Summary

Removes a Table from the server database if exists.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to perform the Drop Table command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-DropTableIfExists``1-Dapper-TQuery-TQueryableExtended{``0}-'></a>
### DropTableIfExists\`\`1(tQuery) `method`

##### Summary

Removes a Table from the server database if exists.

##### Returns

An [TQueryableCreate\`1](#T-Dapper-TQuery-TQueryableCreate`1 'Dapper.TQuery.TQueryableCreate`1') instance, which the SQL command will remove the Table from the database, and [Execute](#M-Dapper-TQuery-TQueryExecute`1-Execute 'Dapper.TQuery.TQueryExecute`1.Execute') will execute the Drop Table command.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to perform the Drop Table command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-DropTable``1-Dapper-TQuery-TQueryable{``0}-'></a>
### DropTable\`\`1(tQuery) `method`

##### Summary

Removes a Table from the server database.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to perform the Drop Table command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-DropTable``1-Dapper-TQuery-TQueryableExtended{``0}-'></a>
### DropTable\`\`1(tQuery) `method`

##### Summary

Removes a Table from the server database.

##### Returns

An [TQueryableCreate\`1](#T-Dapper-TQuery-TQueryableCreate`1 'Dapper.TQuery.TQueryableCreate`1') instance, which the SQL command will remove the Table from the database, and [Execute](#M-Dapper-TQuery-TQueryExecute`1-Execute 'Dapper.TQuery.TQueryExecute`1.Execute') will execute the Drop Table command.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to perform the Drop Table command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-GetAllServerDbTablesType-Dapper-TQuery-TQueryDatabase-'></a>
### GetAllServerDbTablesType(tQuery) `method`

##### Summary

Returns a list of all table defenitions from the server database.

##### Returns

An [Dictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary`2 'System.Collections.Generic.Dictionary`2') which the Key is the table name, and the Value is an Dynamic Class as an [DynamicObject](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Dynamic.DynamicObject 'System.Dynamic.DynamicObject') including the table defenition, fields, and attributes.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') | An [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') to get all database tables and their fields. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-GetDiffServerDbToCodeDb-Dapper-TQuery-TQueryDatabase-'></a>
### GetDiffServerDbToCodeDb(tQuery) `method`

##### Summary

Compares the server database and the code classes with [Table] attribute, checks each table and their fields and properties.

##### Returns

An list of [CompareDb](#T-Dapper-TQuery-TQueryTableExtensions-CompareDb 'Dapper.TQuery.TQueryTableExtensions.CompareDb') objects, which includes all differences between the server database and the code classes with [Table] attribute.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') | An [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') to compare the server database with all tables on the code classes. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-GetDiffServerTableToCodeTable``1-Dapper-TQuery-TQueryable{``0}-'></a>
### GetDiffServerTableToCodeTable\`\`1(tQuery) `method`

##### Summary

Compares the server table and the code class with that table name, checks each field and their properties.

##### Returns

An list of [CompareDb](#T-Dapper-TQuery-TQueryTableExtensions-CompareDb 'Dapper.TQuery.TQueryTableExtensions.CompareDb') objects, which includes all differences between the server database and the code classes with [Table] attribute.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the Drop Table command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-IsEqualServerDbToCodeDb-Dapper-TQuery-TQueryDatabase-'></a>
### IsEqualServerDbToCodeDb(tQuery) `method`

##### Summary

Compares the server database and the code classes with [Table] attribute, checks each table and their fields and properties.

##### Returns

True if all tables, fields, and properties on the server database matches the code classes with [Table] attribute. Otherwise, returns false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') | An [TQueryDatabase](#T-Dapper-TQuery-TQueryDatabase 'Dapper.TQuery.TQueryDatabase') to compare the server database with all tables on the code classes. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-ModifyTable``1-Dapper-TQuery-TQueryable{``0}-'></a>
### ModifyTable\`\`1(tQuery) `method`

##### Summary

Modifies a table definition on the server database by altering, adding, or dropping columns and column datatypes, based on the code table properties. 
Available modifications: Add field, Remove field, Change field datatype.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the Modify Table command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-ModifyTable``1-Dapper-TQuery-TQueryableExtended{``0}-'></a>
### ModifyTable\`\`1(tQuery) `method`

##### Summary

Modifies a table definition on the server database by altering, adding, or dropping columns and column datatypes, based on the code table properties. 
 Available modifications: Add field, Remove field, Change field datatype.

##### Returns

An [TQueryableCreate\`1](#T-Dapper-TQuery-TQueryableCreate`1 'Dapper.TQuery.TQueryableCreate`1') instance, which the SQL command will Modify the Table in the database, and [Execute](#M-Dapper-TQuery-TQueryExecute`1-Execute 'Dapper.TQuery.TQueryExecute`1.Execute') will execute the Modify Table command.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the Modify Table command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-OverrideTable``1-Dapper-TQuery-TQueryable{``0}-'></a>
### OverrideTable\`\`1(tQuery) `method`

##### Summary

Overrides a Table on the server database, based on the code table properties. 
Caution! This action will DELETE the current table on the Server with all the records, and then create a new blank Table with the current code properties.
Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryable{\`\`0}](#T-Dapper-TQuery-TQueryable{``0} 'Dapper.TQuery.TQueryable{``0}') | An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') to perform the Create Table command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='M-Dapper-TQuery-TQueryTableExtensions-OverrideTable``1-Dapper-TQuery-TQueryableExtended{``0}-'></a>
### OverrideTable\`\`1(tQuery) `method`

##### Summary

Overrides a Table on the server database, based on the code table properties. 
 Caution! This action will DELETE the current table on the Server with all the records, and then create a new blank Table with the current code properties.
 Supported attributes are: [Key] for Primary Key, [AutoIncrement] for Auto Increment property, [Required] for Not Null property.

##### Returns

An [TQueryableCreate\`1](#T-Dapper-TQuery-TQueryableCreate`1 'Dapper.TQuery.TQueryableCreate`1') instance, which the SQL command will Override the Table in the database, and [Execute](#M-Dapper-TQuery-TQueryExecute`1-Execute 'Dapper.TQuery.TQueryExecute`1.Execute') will execute the Override Table command.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tQuery | [Dapper.TQuery.TQueryableExtended{\`\`0}](#T-Dapper-TQuery-TQueryableExtended{``0} 'Dapper.TQuery.TQueryableExtended{``0}') | An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') to perform the Override Table command. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| Table | The type of the records of table class. need to be a class with the [Table("")] attribute. |

<a name='T-Dapper-TQuery-TQueryableBool`1'></a>
## TQueryableBool\`1 `type`

##### Namespace

Dapper.TQuery

##### Summary

An [TQueryableBool\`1](#T-Dapper-TQuery-TQueryableBool`1 'Dapper.TQuery.TQueryableBool`1') instanse which will be used for the 'Boolean' method extensions.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Dapper-TQuery-TQueryableBool`1-Execute'></a>
### Execute() `method`

##### Summary

Execute TQuery SQL boolean command and returns true or false.

##### Returns

True if the command result is true, otherwise returns false.

##### Parameters

This method has no parameters.

<a name='M-Dapper-TQuery-TQueryableBool`1-ExecuteAsync'></a>
### ExecuteAsync() `method`

##### Summary

Execute TQuery SQL boolean command asynchronously using Task, and returns true or false.

##### Returns

True if the command result is true, otherwise returns false.

##### Parameters

This method has no parameters.

<a name='T-Dapper-TQuery-TQueryableCreate`1'></a>
## TQueryableCreate\`1 `type`

##### Namespace

Dapper.TQuery

##### Summary

An [TQueryableCreate\`1](#T-Dapper-TQuery-TQueryableCreate`1 'Dapper.TQuery.TQueryableCreate`1') instanse which will be used for all 'Create/Modify/Delete Table' method extensions.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Dapper-TQuery-TQueryableDelete`1'></a>
## TQueryableDelete\`1 `type`

##### Namespace

Dapper.TQuery

##### Summary

An [TQueryableDelete\`1](#T-Dapper-TQuery-TQueryableDelete`1 'Dapper.TQuery.TQueryableDelete`1') instanse which will be used for the 'Delete' method extensions.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Dapper-TQuery-TQueryableExtended`1'></a>
## TQueryableExtended\`1 `type`

##### Namespace

Dapper.TQuery

##### Summary

An [TQueryableExtended\`1](#T-Dapper-TQuery-TQueryableExtended`1 'Dapper.TQuery.TQueryableExtended`1') instanse which will be used to query and/or modify the Database with TQuery method extensions with advanced options of the TQuery library, to read/modify the generated SQL command, and more.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Dapper-TQuery-TQueryableOrder`1'></a>
## TQueryableOrder\`1 `type`

##### Namespace

Dapper.TQuery

##### Summary

An [TQueryableOrder\`1](#T-Dapper-TQuery-TQueryableOrder`1 'Dapper.TQuery.TQueryableOrder`1') instanse which will be used for the 'Order' method extensions.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Dapper-TQuery-TQueryableSelect`1'></a>
## TQueryableSelect\`1 `type`

##### Namespace

Dapper.TQuery

##### Summary

An [TQueryableSelect\`1](#T-Dapper-TQuery-TQueryableSelect`1 'Dapper.TQuery.TQueryableSelect`1') instanse which will be used for the 'Select' method extensions.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Dapper-TQuery-TQueryableUpdate`1'></a>
## TQueryableUpdate\`1 `type`

##### Namespace

Dapper.TQuery

##### Summary

An [TQueryableUpdate\`1](#T-Dapper-TQuery-TQueryableUpdate`1 'Dapper.TQuery.TQueryableUpdate`1') instanse which will be used for the 'Update' method extensions.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Dapper-TQuery-TQueryable`1'></a>
## TQueryable\`1 `type`

##### Namespace

Dapper.TQuery

##### Summary

An [TQueryable\`1](#T-Dapper-TQuery-TQueryable`1 'Dapper.TQuery.TQueryable`1') instanse which will be used to query and/or modify the Database with Dapper.TQuery method extensions.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |