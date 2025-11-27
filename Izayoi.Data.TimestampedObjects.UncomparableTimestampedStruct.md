# UncomparableTimestampedStruct&lt;TValue&gt;

## Definition

|||
|--|--|
|Namespace|Izayoi.Data.TimestampedObjects|
|Assembly|Izayoi.Data.TimestampedObjects.dll|

Represents a uncomparable timestamped structure that can be assigned uncomparable structure.

~~~csharp
public readonly struct UncomparableTimestampedStruct<TValue> :
    IUncomparableTimestampedStruct<TValue>,
    where TValue : struct
~~~

## Type Parameters
`TValue`  
The underlying value type of the UncomparableTimestampedStruct&lt;TValue&gt; generic type.

### Inheritance
Object -> [ValueType](https://learn.microsoft.com/en-us/dotnet/api/system.valuetype) -> UncomparableTimestampedStruct&lt;TValue&gt;

## Constructors

|Name|Summary|
|--|--|
|UncomparableTimestampedStruct&lt;TValue&gt;(in long timestamp, in TValue value)|Initializes an instance of the UncomparableTimestampedStruct&lt;TValue&gt; structure to the specified timestamp and value.|
|UncomparableTimestampedStruct&lt;TValue&gt;(in TValue value)|Initializes an instance of the UncomparableTimestampedStruct&lt;TValue&gt; structure to the specified value.|

## Properties

|Name|Type|Summary|
|--|--|--|
|Timestamp|long|Gets Unix timestamp milliseconds.|
|Value|TValue|Gets the value of the current object if it has been assigned a valid underlying value.|

## Methods

|Name|Returns|Summary|
|--|--|--|
|Deconstruct(out long timestamp, out TValue value)|void|Deconstructs this UncomparableTimestampedStruct&lt;TValue&gt; instance by timestamp and value.|
|Equals(UncomparableTimestampedStruct&lt;TValue&gt; other)|bool|Indicates whether the current UncomparableTimestampedStruct&lt;TValue&gt; object is equal to a specified UncomparableTimestampedStruct&lt;TValue&gt;.|
|Equals(IUncomparableTimestampedStruct&lt;TValue&gt;? other)|bool|Indicates whether the current UncomparableTimestampedStruct&lt;TValue&gt; object is equal to a specified IUncomparableTimestampedStruct&lt;TValue&gt;.|
|Equals(object? other)|bool|Indicates whether the current UncomparableTimestampedStruct&lt;TValue&gt; object is equal to a specified object.|
|GetHashCode()|string|Returns the hash code for this instance.|
|ToString()|string?|Returns the text representation of the value of the current UncomparableTimestampedStruct&lt;TValue&gt; object.|

## Operators

|Operator|Returns|Left|Right|
|--|--|--|--|
|==|bool|UncomparableTimestampedStruct&lt;TValue&gt;|UncomparableTimestampedStruct&lt;TValue&gt;|
|!=|bool|UncomparableTimestampedStruct&lt;TValue&gt;|UncomparableTimestampedStruct&lt;TValue&gt;|

## Examples

[[Example.UncomparableTimestampedStruct]]

## Applies to

|Product|Versions|
|--|--|
|.NET|8, 9, 10|
|.NET Standard|2.0, 2.1|
