# Izayoi.Data

## Installation

|Package Name|NuGet|
|--|--|
|Izayoi.Data.Comparable|[Izayoi.Data.Comparable](https://www.nuget.org/packages/Izayoi.Data.Comparable)|
|Izayoi.Data.DbCommandAdapter|[Izayoi.Data.DbCommandAdapter](https://www.nuget.org/packages/Izayoi.Data.DbCommandAdapter)|
|Izayoi.Data.DbDataMapper|[Izayoi.Data.DbDataMapper](https://www.nuget.org/packages/Izayoi.Data.DbDataMapper)|
|Izayoi.Data.Packs|[Izayoi.Data.Packs](https://www.nuget.org/packages/Izayoi.Data.Packs)|
|Izayoi.Data.Query|[Izayoi.Data.Query](https://www.nuget.org/packages/Izayoi.Data.Query)|
|Izayoi.Data.Repository|[Izayoi.Data.Repository](https://www.nuget.org/packages/Izayoi.Data.Repository)|
|Izayoi.Data.TimestampedObjects|[Izayoi.Data.TimestampedObjects](https://www.nuget.org/packages/Izayoi.Data.TimestampedObjects)|
|Izayoi.Data.Validation|[Izayoi.Data.Validation](https://www.nuget.org/packages/Izayoi.Data.Validation)|

## Assemblies

|Assembly|
|--|
|Izayoi.Data.Comparable.dll|
|Izayoi.Data.DbCommandAdapter.dll|
|Izayoi.Data.DbDataMapper.dll|
|Izayoi.Data.Packs.dll|
|Izayoi.Data.Query.dll|
|Izayoi.Data.Repository.dll|
|Izayoi.Data.TimestampedObjects.dll|
|Izayoi.Data.Validation.dll|

## Namespaces

|Namespace|
|--|
|Izayoi.Data|
|Izayoi.Data.Comparable|
|Izayoi.Data.Query|
|Izayoi.Data.Packs|
|Izayoi.Data.Repository|
|Izayoi.Data.TimestampedObjects|
|Izayoi.Data.Validation|

## Classes

### Izayoi.Data

|Class|Cateogory|Remarks|
|--|--|--|
|[DbCommandAdapter](Izayoi.Data.DbCommandAdapter)|Command|A DB command adapter.|
|[DbDataMapper](Izayoi.Data.DbDataMapper)|Mapper|A DB data mapper.|
|[DbDataMapperOption](Izayoi.Data.DbDataMapperOption)|Mapper|A DB data mapper option.|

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

### Izayoi.Data.Repository

|Class|Cateogory|Remarks|
|--|--|--|
|[DbRepositoryBase](Izayoi.Data.Repository.DbRepositoryBase)|Repository|A DB repository base.|

### Izayoi.Data.Comparable

|Class / Structure|Cateogory|Remarks|
|--|--|--|
|[ComparableEnum&lt;TEnum&gt;](Izayoi.Data.Comparable.ComparableEnum)|Enum|A comparable enumulation.|
|[ComparableNullable&lt;TValue&gt;](Izayoi.Data.Comparable.ComparableNullable)|Nullable|A comparable nullable value.|

### Izayoi.Data.Packs

|Structure|Cateogory|Remarks|
|--|--|--|
|[ComparableStructPack&lt;TValue1, TValue2&gt;](Izayoi.Data.Packs.ComparableStructPack%E2%80%902)|comparable|A comparable struct pack.|
|[ComparableStructPack&lt;TValue1, TValue2, TValue3&gt;](Izayoi.Data.Packs.ComparableStructPack%E2%80%903)|comparable|A comparable struct pack.|
|[ComparableStructPack&lt;TValue1, TValue2, TValue3, TValue4&gt;](Izayoi.Data.Packs.ComparableStructPack%E2%80%904)|comparable|A comparable struct pack.|
|[ComparableStructPack&lt;TValue1, TValue2, TValue3, TValue4, TValue5&gt;](Izayoi.Data.Packs.ComparableStructPack%E2%80%905)|comparable|A comparable struct pack.|
|[UncomparableStructPack&lt;TValue1, TValue2&gt;](Izayoi.Data.Packs.UncomparableStructPack%E2%80%902)|uncomarable|A uncomparable struct pack.|
|[UncomparableStructPack&lt;TValue1, TValue2, TValue3&gt;](Izayoi.Data.Packs.UncomparableStructPack%E2%80%903)|uncomarable|A uncomparable struct pack.|
|[UncomparableStructPack&lt;TValue1, TValue2, TValue3, TValue4&gt;](Izayoi.Data.Packs.UncomparableStructPack%E2%80%904)|uncomarable|A uncomparable struct pack.|
|[UncomparableStructPack&lt;TValue1, TValue2, TValue3, TValue4, TValue5&gt;](Izayoi.Data.Packs.UncomparableStructPack%E2%80%905)|uncomarable|A uncomparable struct pack.|

### Izayoi.Data.TimestampedObjects

|Class / Structure|Cateogory|Remarks|
|--|--|--|
|[ComparableTimestampedStruct&lt;TValue&gt;](Izayoi.Data.TimestampedObjects.ComparableTimestampedStruct)|comparable|A comparable timestamped structure that can be assigned comparable structure.|
|[ComparableTimestampedClass&lt;TValue&gt;](Izayoi.Data.TimestampedObjects.ComparableTimestampedClass)|comparable|A comparable timestamped class that can be assigned comparable class.|
|[ComparableTimestampedObject&lt;TValue&gt;](Izayoi.Data.TimestampedObjects.ComparableTimestampedObject)|comparable|A comparable timestamped class that can be assigned comparable object.|
|[TimestampedString](Izayoi.Data.TimestampedObjects.TimestampedString)|comparable|A timestamped string.|
|[UncomparableTimestampedStruct&lt;TValue&gt;](Izayoi.Data.TimestampedObjects.UncomparableTimestampedStruct)|uncomparable|A uncomparable timestamped structure that can be assigned uncomparable structure.|
|[UncomparableTimestampedClass&lt;TValue&gt;](Izayoi.Data.TimestampedObjects.UncomparableTimestampedClass)|uncomparable|A uncomparable timestamped class that can be assigned uncomparable class.|
|[UncomparableTimestampedObject&lt;TValue&gt;](Izayoi.Data.TimestampedObjects.UncomparableTimestampedObject)|uncomparable|A uncomparable timestamped class that can be assigned uncomparable object.|

### Izayoi.Data.Validation

|Class|Cateogory|Remarks|
|--|--|--|
|[DataValidator](Izayoi.Data.Validation.DataValidator)|Validation|A data validator.|
|[ValidationError](Izayoi.Data.Validation.ValidationError)|Validation|A validation error.|

## Unity

`manifest.json`

~~~json
{
  "dependencies": {
    "com.izayoi.data.comparable": "https://github.com/izayoijiichan/Izayoi.Data.git?path=Izayoi.Data.Comparable",
    "com.izayoi.data.packs": "https://github.com/izayoijiichan/Izayoi.Data.git?path=Izayoi.Data.Packs",
    "com.izayoi.data.timestampedobjects": "https://github.com/izayoijiichan/Izayoi.Data.git?path=Izayoi.Data.TimestampedObjects",
    "com.izayoi.data.validation": "https://github.com/izayoijiichan/Izayoi.Data.git?path=Izayoi.Data.Validation",
    "org.nuget.microsoft.bcl.hashcode": "6.0.0",
    "org.nuget.system.componentmodel.annotations": "4.4.0"
  }
}
~~~

## Available Databases

for Izayoi.Data.Query

A Database with a package that implements classes that inherit from the `DbCommand` and `DbDataReader` classes.

|Database|NuGet|GitHub|Project|
|--|--|--|--|
|MySQL|[MySqlConnector](https://www.nuget.org/packages/MySqlConnector/)|[MySqlConnector](https://github.com/mysql-net/MySqlConnector)|[mysqlconnector.net](https://mysqlconnector.net/)|
|PostgreSQL|[Npgsql](https://www.nuget.org/packages/Npgsql/)|[Npgsql](https://github.com/npgsql/npgsql)|[Npgsql](https://www.npgsql.org/)|
|SQL Server|[Microsoft.Data.Sqlclient](https://www.nuget.org/packages/Microsoft.Data.Sqlclient/)|-|-|
|SQLite|[Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite)|-|-|

## DbCommandAdapter, DbDataMapper

![](wiki/images/configuration_diagram.png)

## FAQ

- [DB](FAQ.DB)
- [Timestamped Objects](FAQ.TimestampedObjects)
