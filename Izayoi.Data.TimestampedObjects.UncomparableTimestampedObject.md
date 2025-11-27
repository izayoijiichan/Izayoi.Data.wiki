# UncomparableTimestampedObject&lt;TValue&gt;

## Definition

|||
|--|--|
|Namespace|Izayoi.Data.TimestampedObjects|
|Assembly|Izayoi.Data.TimestampedObjects.dll|

Represents a uncomparable timestamped class that can be assigned uncomparable object.

~~~csharp
public class UncomparableTimestampedObject<TValue> :
    IUncomparableTimestampedObject<TValue>
~~~

## Type Parameters
`TValue`  
The underlying value type of the UncomparableTimestampedObject&lt;TValue&gt; generic type.

### Inheritance
Object -> [ValueType](https://learn.microsoft.com/en-us/dotnet/api/system.valuetype) -> UncomparableTimestampedObject&lt;TValue&gt;

## Constructors

|Name|Summary|
|--|--|
|UncomparableTimestampedObject&lt;TValue&gt;()|Initializes an instance of the UncomparableTimestampedObject&lt;TValue&gt; class.|
|UncomparableTimestampedObject&lt;TValue&gt;(in long timestamp, in TValue? value)|Initializes an instance of the UncomparableTimestampedObject&lt;TValue&gt; class to the specified timestamp and value.|
|UncomparableTimestampedObject&lt;TValue&gt;(in TValue? value)|Initializes an instance of the UncomparableTimestampedObject&lt;TValue&gt; class to the specified value.|

## Properties

|Name|Type|Summary|
|--|--|--|
|Timestamp|long|Gets Unix timestamp milliseconds.|
|Value|TValue?|Gets the value of the current object if it has been assigned a valid underlying value.|

## Methods

|Name|Returns|Summary|
|--|--|--|
|Deconstruct(out long timestamp, out TValue value)|void|Deconstructs this UncomparableTimestampedObject&lt;TValue&gt; instance by timestamp and value.|
|Equals(UncomparableTimestampedObject&lt;TValue&gt;? other)|bool|Indicates whether the current UncomparableTimestampedObject&lt;TValue&gt; object is equal to a specified UncomparableTimestampedObject&lt;TValue&gt;.|
|Equals(IUncomparableTimestampedObject&lt;TValue&gt;? other)|bool|Indicates whether the current UncomparableTimestampedObject&lt;TValue&gt; object is equal to a specified IUncomparableTimestampedObject&lt;TValue&gt;.|
|Equals(object? other)|bool|Indicates whether the current UncomparableTimestampedObject&lt;TValue&gt; object is equal to a specified object.|
|GetHashCode()|string|Returns the hash code for this instance.|
|ToString()|string?|Returns the text representation of the value of the current UncomparableTimestampedObject&lt;TValue&gt; object.|

## Operators

|Operator|Returns|Left|Right|
|--|--|--|--|
|==|bool|UncomparableTimestampedObject&lt;TValue&gt;|UncomparableTimestampedObject&lt;TValue&gt;|
|!=|bool|UncomparableTimestampedObject&lt;TValue&gt;|UncomparableTimestampedObject&lt;TValue&gt;|

## Examples

[[Example.UncomparableTimestampedObject]]

## Applies to

|Product|Versions|
|--|--|
|.NET|8, 9, 10|
|.NET Standard|2.0, 2.1|
