# UncomparableTimestampedClass&lt;TValue&gt;

## Definition

|||
|--|--|
|Namespace|Izayoi.Data.TimestampedObjects|
|Assembly|Izayoi.Data.TimestampedObjects.dll|

Represents a uncomparable timestamped class that can be assigned uncomparable class.

~~~csharp
public class UncomparableTimestampedClass<TValue> :
    IUncomparableTimestampedClass<TValue>,
    where TValue : class
~~~

## Type Parameters
`TValue`  
The underlying value type of the UncomparableTimestampedClass&lt;TValue&gt; generic type.

### Inheritance
Object -> [ValueType](https://learn.microsoft.com/en-us/dotnet/api/system.valuetype) -> UncomparableTimestampedClass&lt;TValue&gt;

## Constructors

|Name|Summary|
|--|--|
|UncomparableTimestampedClass&lt;TValue&gt;()|Initializes an instance of the UncomparableTimestampedClass&lt;TValue&gt; class.|
|UncomparableTimestampedClass&lt;TValue&gt;(in long timestamp, in TValue? value)|Initializes an instance of the UncomparableTimestampedClass&lt;TValue&gt; class to the specified timestamp and value.|
|UncomparableTimestampedClass&lt;TValue&gt;(in TValue? value)|Initializes an instance of the UncomparableTimestampedClass&lt;TValue&gt; class to the specified value.|

## Properties

|Name|Type|Summary|
|--|--|--|
|Timestamp|long|Gets Unix timestamp milliseconds.|
|Value|TValue?|Gets the value of the current object if it has been assigned a valid underlying value.|

## Methods

|Name|Returns|Summary|
|--|--|--|
|Deconstruct(out long timestamp, out TValue value)|void|Deconstructs this UncomparableTimestampedClass&lt;TValue&gt; instance by timestamp and value.|
|Equals(UncomparableTimestampedClass&lt;TValue&gt;? other)|bool|Indicates whether the current UncomparableTimestampedClass&lt;TValue&gt; object is equal to a specified UncomparableTimestampedClass&lt;TValue&gt;.|
|Equals(IUncomparableTimestampedClass&lt;TValue&gt;? other)|bool|Indicates whether the current UncomparableTimestampedClass&lt;TValue&gt; object is equal to a specified IUncomparableTimestampedClass&lt;TValue&gt;.|
|Equals(object? other)|bool|Indicates whether the current UncomparableTimestampedClass&lt;TValue&gt; object is equal to a specified object.|
|GetHashCode()|string|Returns the hash code for this instance.|
|ToString()|string?|Returns the text representation of the value of the current UncomparableTimestampedClass&lt;TValue&gt; object.|

## Operators

|Operator|Returns|Left|Right|
|--|--|--|--|
|==|bool|UncomparableTimestampedClass&lt;TValue&gt;|UncomparableTimestampedClass&lt;TValue&gt;|
|!=|bool|UncomparableTimestampedClass&lt;TValue&gt;|UncomparableTimestampedClass&lt;TValue&gt;|

## Examples

[[Example.UncomparableTimestampedClass]]

## Applies to

|Product|Versions|
|--|--|
|.NET|8, 9, 10|
|.NET Standard|2.0, 2.1|
