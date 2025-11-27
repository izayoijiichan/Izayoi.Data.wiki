# ComparableTimestampedClass&lt;TValue&gt;

## Definition

|||
|--|--|
|Namespace|Izayoi.Data.TimestampedObjects|
|Assembly|Izayoi.Data.TimestampedObjects.dll|

Represents a comparable timestamped class that can be assigned comparable class.

~~~csharp
public class ComparableTimestampedClass<TValue> :
    IComparableTimestampedClass<TValue>,
    IComparable<ComparableTimestampedClass<TValue>>,
    IEquatable<ComparableTimestampedClass<TValue>>
    where TValue : class, IComparable<TValue>, IEquatable<TValue>
~~~

## Type Parameters
`TValue`  
The underlying value type of the ComparableTimestampedClass&lt;TValue&gt; generic type.

[IComparable\<TVable>](https://learn.microsoft.com/en-us/dotnet/api/system.icomparable-1)  
[IEquatable\<TVable>](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1)

### Inheritance
Object -> [ValueType](https://learn.microsoft.com/en-us/dotnet/api/system.valuetype) -> ComparableTimestampedClass&lt;TValue&gt;

## Constructors

|Name|Summary|
|--|--|
|ComparableTimestampedClass&lt;TValue&gt;()|Initializes an instance of the ComparableTimestampedClass&lt;TValue&gt; class.|
|ComparableTimestampedClass&lt;TValue&gt;(in long timestamp, in TValue? value)|Initializes an instance of the ComparableTimestampedClass&lt;TValue&gt; class to the specified timestamp and value.|
|ComparableTimestampedClass&lt;TValue&gt;(in TValue? value)|Initializes an instance of the ComparableTimestampedClass&lt;TValue&gt; class to the specified value.|

## Properties

|Name|Type|Summary|
|--|--|--|
|Timestamp|long|Gets Unix timestamp milliseconds.|
|Value|TValue?|Gets the value of the current object if it has been assigned a valid underlying value.|

## Methods

|Name|Returns|Summary|
|--|--|--|
|CompareTo(ComparableTimestampedClass&lt;TValue&gt;? other)|int|Compares this instance to a specified ComparableTimestampedClass&lt;TValue&gt; and returns an indication of their relative values.|
|CompareTo(IComparableTimestampedClass&lt;TValue&gt;? other)|int|Compares this instance to a specified IComparableTimestampedClass&lt;TValue&gt; and returns an indication of their relative values.|
|CompareTo(object? other)|int|Compares this instance to a specified object and returns an indication of their relative values.|
|Deconstruct(out long timestamp, out TValue value)|void|Deconstructs this ComparableTimestampedClass&lt;TValue&gt; instance by timestamp and value.|
|Equals(ComparableTimestampedClass&lt;TValue&gt;? other)|bool|Indicates whether the current ComparableTimestampedClass&lt;TValue&gt; object is equal to a specified ComparableTimestampedClass&lt;TValue&gt;.|
|Equals(IComparableTimestampedClass&lt;TValue&gt;? other)|bool|Indicates whether the current ComparableTimestampedClass&lt;TValue&gt; object is equal to a specified IComparableTimestampedClass&lt;TValue&gt;.|
|Equals(object? other)|bool|Indicates whether the current ComparableTimestampedClass&lt;TValue&gt; object is equal to a specified object.|
|GetHashCode()|string|Returns the hash code for this instance.|
|ToString()|string?|Returns the text representation of the value of the current ComparableTimestampedClass&lt;TValue&gt; object.|

## Operators

|Operator|Returns|Left|Right|
|--|--|--|--|
|==|bool|ComparableTimestampedClass&lt;TValue&gt;|ComparableTimestampedClass&lt;TValue&gt;|
|!=|bool|ComparableTimestampedClass&lt;TValue&gt;|ComparableTimestampedClass&lt;TValue&gt;|
|<|bool|ComparableTimestampedClass&lt;TValue&gt;|ComparableTimestampedClass&lt;TValue&gt;|
|<=|bool|ComparableTimestampedClass&lt;TValue&gt;|ComparableTimestampedClass&lt;TValue&gt;|
|>|bool|ComparableTimestampedClass&lt;TValue&gt;|ComparableTimestampedClass&lt;TValue&gt;|
|>=|bool|ComparableTimestampedClass&lt;TValue&gt;|ComparableTimestampedClass&lt;TValue&gt;|

## Remarks

The order of comparison is `Timestamp` first, `Value` second.

## Examples

[[Example.ComparableTimestampedClass]]

## Applies to

|Product|Versions|
|--|--|
|.NET|8, 9, 10|
|.NET Standard|2.0, 2.1|
