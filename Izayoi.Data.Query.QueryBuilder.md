# QueryBuilder

[Home](Home)

## Definition

|||
|--|--|
|Namespace|Izayoi.Data.Query|
|Assembly|Izayoi.Data.Query.dll|

Represents a query builder.

~~~csharp
public class QueryBuilder : QueryBuilderBase, IQueryBuilder
~~~

### Inheritance
Object -> QueryBuilderBase -> QueryBuilder

### Implements

IQueryBuilder,
IDeleteQueryBuilder,
IInsertQueryBuilder,
ISelectQueryBuilder,
IUpdateQueryBuilder

## Constructors

|Name|Summary|
|--|--|
|QueryBuilder()|Initializes an instance of the QueryBuilder class.|
|QueryBuilder(QueryOption queryOption)|Initializes a new instance of the QueryBuilder class the specified queryOption.|

## Properties

#### `QueryOption` [QueryOption](Izayoi.Data.Query.QueryOption)

Gets the query option.

#### `Parameters` [BindParameterCollection](Izayoi.Data.Query.BindParameterCollection)


Gets the bind parameters.

## Methods

|Name|Returns|Summary|
|--|--|--|
|Build(in Delete delete)|bool|Builds the specified [delete](Izayoi.Data.Query.Delete) source.|
|Build(in Insert insert)|bool|Builds the specified [insert](Izayoi.Data.Query.Insert) source.|
|Build(in Select select)|bool|Builds the specified [select](Izayoi.Data.Query.Select) source.|
|Build(in Update update)|bool|Builds the specified [update](Izayoi.Data.Query.Update) source.|
|Clean()|bool|Clear the query and parameters.|
|GetQuery()|string|Get the query.|
|GetParameters()|[BindParameterCollection](Izayoi.Data.Query.BindParameterCollection)|Get the parameters.|

## Examples

- [[Example.QueryBuilder.Select]]
- [[Example.QueryBuilder.Insert]]
- [[Example.QueryBuilder.Update]]
- [[Example.QueryBuilder.Delete]]

## Applies to

|Product|Versions|
|--|--|
|.NET|8, 9, 10|
|.NET Standard|2.1|

