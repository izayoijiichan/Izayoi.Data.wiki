## Query Builder

- What should I do about SQL differences due to differences in RDB?

Please specify `RdbKind` in `QueryOption`.

- The DbType of the value is not what is expected.

If the method you are adding values ​​to has a `dbType` argument, specify the correct DbType there.  
This is especially necessary if you want to set the value to `null`.


- I want to prevent a specified value from being bound to the parameter.

If the method you are adding a value to has `isExpression` argument, set it to true.

## DbDataMapper

- Mapping fails.

  - Do the table name (`[Table]` attribute or class name) match?
  - If the database has a schema, do the schema names match?
  - Do the column name (`[Column]` attribute or property name) match?
  - Is the property `public`?
  - Does the property have both `getter` and `setter`?
  - Make sure that the data type of the database column matches the data type of the mapping class property.
  - Does the data size match?
  - Does `unsigned` match?
  - In case of enum, also check the data type of the enum.
  - Do you assign the `[KEY]` attribute to the primary key?
  - Has the `[NotMapped]` attribute been assigned? (If it is attached, it will be excluded from mapping.)

- I want to improve processing speed.

Reuse the `DbDataMapper` object.

## DbCommandAdapter

- I want to investigate what is wrong and why.

Check the `CommandText` and `DbParameterCollection` properties of the `DbCommand`.  
In this case, setting the `QueryOption`'s `EnableFormat` property to `true` will make the query easier to read.

- I can't get the id when I insert.

The `InsertReturnAsync` method can only be used if id is `auto increment`.

To insert a `Guid`, use the `InsertAsync` method.

## DbRepository

- I want to use it easily.

Define a class that inherits from `DbRepositoryBase` and use it.

See [example](https://github.com/izayoijiichan/Izayoi.Data.DbCommandAdapter/wiki/Example.DbRepository)

- Can it be used with other libraries?

Can be used together.  
It does not extend or override the original `DbConnection`, `DbCommand` or `DbDataReader` classes, so it is clean and can be used in conjunction with other libraries.

## TimestampedObjects

- I want to know which object to use.

Value type (TValue)
- Struct -> Go to S
- Class  -> Go to C
- Enum   -> Go to E

S:
1. Whether the Value to be handled is a primitive struct type (int, long, float, bool, etc..) or not.  
- Yes -> `ComparableTimestampedStruct<TValue>`
- No  -> Next

2. Whether the Value to be handled is a nullable primitive struct type (int?, long?, float?, bool?, etc..) or not.  
- Yes -> `ComparableTimestampedStruct<ComparableNullable<TValue>>`
- No  -> Next

3. Whether the Value to be handled is of multiple primitive struct types or not.
- Yes -> `ComparableTimestampedStruct<ComparableStructPack<T1, T2, ..>>`
- No  -> Next

4. Whether the Value to be handled is a comparable structure or not.
- Yes -> `ComparableTimestampedStruct<YourComparableStruct>`
- No  -> Next

5. Whether the Value to be handled is of multiple (uncomparable) struct types or not.
- Yes -> `UncomparableTimestampedStruct<UncomparableStructPack<T1, T2, ..>>`
- No  -> Next

6. Whether the Value to be handled is a (uncomparable) structure or not.
- Yes -> `UncomparableTimestampedStruct<YourStruct>`
- No  -> Next

7.
-> `UncomparableTimestampedObject<TValue>`

C:
1. Whether the Value to be handled is string or not.
- Yes -> `TimestampedString`
- No  -> Next

2. Whether the Value to be handled is a comparable class or not.
- Yes -> `ComparableTimestampedClass<TValue>`
- No  -> `UncomparableTimestampedClass<TValue>`

E:
1. Whether you want to compare Value.
- Yes -> `ComparableTimestampedClass<ComparableEnum<TEnum>>`
- No  -> `UncomparableTimestampedObject<TEnum>`
