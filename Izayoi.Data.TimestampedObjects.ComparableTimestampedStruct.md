# ComparableTimestampedStruct&lt;TValue&gt;

## Definition

|||
|--|--|
|Namespace|Izayoi.Data.TimestampedObjects|
|Assembly|Izayoi.Data.TimestampedObjects.dll|

Represents a comparable timestamped structure that can be assigned comparable structure.

~~~csharp
public readonly struct ComparableTimestampedStruct<TValue> :
    IComparableTimestampedStruct<TValue>,
    IComparable<ComparableTimestampedStruct<TValue>>,
    IEquatable<ComparableTimestampedStruct<TValue>>
    where TValue : struct, IComparable<TValue>, IEquatable<TValue>
~~~

## Type Parameters
`TValue`  
The underlying value type of the ComparableTimestampedStruct&lt;TValue&gt; generic type.

[IComparable\<TVable>](https://learn.microsoft.com/en-us/dotnet/api/system.icomparable-1)  
[IEquatable\<TVable>](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1)

### Inheritance
Object -> [ValueType](https://learn.microsoft.com/en-us/dotnet/api/system.valuetype) -> ComparableTimestampedStruct&lt;TValue&gt;

## Constructors

|Name|Summary|
|--|--|
|ComparableTimestampedStruct&lt;TValue&gt;(in long timestamp, in TValue value)|Initializes an instance of the ComparableTimestampedStruct&lt;TValue&gt; structure to the specified timestamp and value.|
|ComparableTimestampedStruct&lt;TValue&gt;(in TValue value)|Initializes an instance of the ComparableTimestampedStruct&lt;TValue&gt; structure to the specified value.|

## Properties

|Name|Type|Summary|
|--|--|--|
|Timestamp|long|Gets Unix timestamp milliseconds.|
|Value|TValue|Gets the value of the current object if it has been assigned a valid underlying value.|

## Methods

|Name|Returns|Summary|
|--|--|--|
|CompareTo(ComparableTimestampedStruct&lt;TValue&gt; other)|int|Compares this instance to a specified ComparableTimestampedStruct&lt;TValue&gt; and returns an indication of their relative values.|
|CompareTo(IComparableTimestampedStruct&lt;TValue&gt;? other)|int|Compares this instance to a specified IComparableTimestampedStruct&lt;TValue&gt; and returns an indication of their relative values.|
|CompareTo(object? other)|int|Compares this instance to a specified object and returns an indication of their relative values.|
|Deconstruct(out long timestamp, out TValue value)|void|Deconstructs this ComparableTimestampedStruct&lt;TValue&gt; instance by timestamp and value.|
|Equals(ComparableTimestampedStruct&lt;TValue&gt; other)|bool|Indicates whether the current ComparableTimestampedStruct&lt;TValue&gt; object is equal to a specified ComparableTimestampedStruct&lt;TValue&gt;.|
|Equals(IComparableTimestampedStruct&lt;TValue&gt;? other)|bool|Indicates whether the current ComparableTimestampedStruct&lt;TValue&gt; object is equal to a specified IComparableTimestampedStruct&lt;TValue&gt;.|
|Equals(object? other)|bool|Indicates whether the current ComparableTimestampedStruct&lt;TValue&gt; object is equal to a specified object.|
|GetHashCode()|string|Returns the hash code for this instance.|
|ToString()|string?|Returns the text representation of the value of the current ComparableTimestampedStruct&lt;TValue&gt; object.|

## Operators

|Operator|Returns|Left|Right|
|--|--|--|--|
|==|bool|ComparableTimestampedStruct&lt;TValue&gt;|ComparableTimestampedStruct&lt;TValue&gt;|
|!=|bool|ComparableTimestampedStruct&lt;TValue&gt;|ComparableTimestampedStruct&lt;TValue&gt;|
|<|bool|ComparableTimestampedStruct&lt;TValue&gt;|ComparableTimestampedStruct&lt;TValue&gt;|
|<=|bool|ComparableTimestampedStruct&lt;TValue&gt;|ComparableTimestampedStruct&lt;TValue&gt;|
|>|bool|ComparableTimestampedStruct&lt;TValue&gt;|ComparableTimestampedStruct&lt;TValue&gt;|
|>=|bool|ComparableTimestampedStruct&lt;TValue&gt;|ComparableTimestampedStruct&lt;TValue&gt;|

## Examples

[[Example.ComparableTimestampedStruct]]

## Remarks

The order of comparison is `Timestamp` first, `Value` second.

## Applies to

|Product|Versions|
|--|--|
|.NET|8, 9, 10|
|.NET Standard|2.0, 2.1|
