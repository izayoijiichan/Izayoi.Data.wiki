# Izayoi.Data

## Classes

### Izayoi.Data

|Class|Cateogory|Remarks|
|--|--|--|
|[DbCommandAdapter](Izayoi.Data.DbCommandAdapter)|Command|A DB command adapter.|
|[DbDataMapper](Izayoi.Data.DbDataMapper)|Mapper|A DB data mapper.|

### Izayoi.Data.Query

|Class|Cateogory|Remarks|
|--|--|--|
|[QueryOption](Izayoi.Data.Query.QueryOption)|Option|A build option.|
|[QueryBuilder](Izayoi.Data.Query.QueryBuilder)|Builder|A query builder.|
|[Select](Izayoi.Data.Query.Select)|DML|A select source.|
|[Insert](Izayoi.Data.Query.Insert)|DML|An insert source.|
|[Update](Izayoi.Data.Query.Update)|DML|An update source.|
|[Delete](Izayoi.Data.Query.Delete)|DML|A delete source.|
|[BindParameter](Izayoi.Data.Query.BindParameter)|Parameter|A bind paremeter.|
|[BindParameterCollection](Izayoi.Data.Query.BindParameterCollection)|Parameter|List of the bind parameters.|

## Installation

|Package Name|Nuget|GitHub|
|--|--|--|
|Izayoi.Data.DbCommandAdapter|Izayoi.Data.DbCommandAdapter|Izayoi.Data|
|Izayoi.Data.DbDataMapper|Izayoi.Data.DbDataMapper|Izayoi.Data|
|Izayoi.Data.Query|Izayoi.Data.Query|Izayoi.Data|

## Assemblies

|Assembly|
|--|
|Izayoi.Data.DbCommandAdapter.dll|
|Izayoi.Data.DbDataMapper.dll|
|Izayoi.Data.Query.dll|

## Namespaces

|Namespace|
|--|
|Izayoi.Data|
|Izayoi.Data.Query|

## Available Databases

A Database with a package that implements classes that inherit from the `DbCommand` and `DbDataReader` classes.

|Database|Nuget|GitHub|Project|
|--|--|--|--|
|MySQL|[MySqlConnector](https://www.nuget.org/packages/MySqlConnector/)|[MySqlConnector](https://github.com/mysql-net/MySqlConnector)|[mysqlconnector.net](https://mysqlconnector.net/)|
|PostgreSQL|[Npgsql](https://www.nuget.org/packages/Npgsql/)|[Npgsql](https://github.com/npgsql/npgsql)|[Npgsql](https://www.npgsql.org/)|
|SQL Server|[Microsoft.Data.Sqlclient](https://www.nuget.org/packages/Microsoft.Data.Sqlclient/)|-|-|
|SQLite|[Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite)|-|-|
