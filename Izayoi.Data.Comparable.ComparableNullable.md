# ComparableNullable&lt;TValue&gt;

## Definition

|||
|--|--|
|Namespace|Izayoi.Data.Comparable|
|Assembly|Izayoi.Data.Comparable.dll|

Represents a comparable value type that can be assigned null.

~~~csharp
public readonly struct ComparableNullable<TValue> :
    IComparableNullable<TValue>
    where TValue : struct, IComparable<TValue>, IEquatable<TValue>
~~~

## Type Parameters
`TValue`  
The underlying value type of the ComparableNullable&lt;TValue&gt; generic type.

[IComparable\<TVable>](https://learn.microsoft.com/en-us/dotnet/api/system.icomparable-1)  
[IEquatable\<TVable>](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1)

### Inheritance
Object -> [ValueType](https://learn.microsoft.com/en-us/dotnet/api/system.valuetype) -> ComparableNullable&lt;TValue&gt;

## Constructors

|Name|Summary|
|--|--|
|ComparableNullable&lt;TValue&gt;(in TValue value)|Initializes an instance of the ComparableNullable&lt;TValue&gt; structure to the specified value.|

## Properties

|Name|Type|Summary|
|--|--|--|
|HasValue|bool|Gets a value indicating whether the current ComparableNullable&lt;TValue&gt; object has a valid value of its underlying type.|
|Value|TValue|Gets the value of the current ComparableNullable&lt;TValue&gt; object if it has been assigned a valid underlying value.|

## Methods

|Name|Returns|Summary|
|--|--|--|
|CompareTo(ComparableNullable&lt;TValue&gt; other)|int|Compares this instance to a specified ComparableNullable&lt;TValue&gt; and returns an indication of their relative values.|
|CompareTo(object? other)|int|Compares this instance to a specified object and returns an indication of their relative values.|
|Deconstruct(out bool hasValue, out TValue value)|void|Deconstructs this ComparableNullable&lt;TValue&gt; instance by hasValue and value.|
|Equals(ComparableNullable&lt;TValue&gt; other)|bool|Indicates whether the current ComparableNullable&lt;TValue&gt; object is equal to a specified ComparableNullable&lt;TValue&gt;.|
|Equals(object? other)|bool|Indicates whether the current ComparableNullable&lt;TValue&gt; object is equal to a specified object.|
|GetHashCode()|string|Returns the hash code for this instance.|
|GetValueOrDefault()|TValue|Retrieves the value of the current ComparableNullable&lt;TValue&gt; object, or the default value of the underlying type.|
|GetValueOrDefault(TValue defaultValue)|TValue|Retrieves the value of the current ComparableNullable&lt;TValue&gt; object, or the specified default value.|
|ToString()|string?|Returns the text representation of the value of the current ComparableNullable&lt;TValue&gt; object.|

## Operators

|Operator|Returns|Left|Right|
|--|--|--|--|
|==|bool|ComparableNullable&lt;TValue&gt;|ComparableNullable&lt;TValue&gt;|
|!=|bool|ComparableNullable&lt;TValue&gt;|ComparableNullable&lt;TValue&gt;|
|<|bool|ComparableNullable&lt;TValue&gt;|ComparableNullable&lt;TValue&gt;|
|<=|bool|ComparableNullable&lt;TValue&gt;|ComparableNullable&lt;TValue&gt;|
|>|bool|ComparableNullable&lt;TValue&gt;|ComparableNullable&lt;TValue&gt;|
|>=|bool|ComparableNullable&lt;TValue&gt;|ComparableNullable&lt;TValue&gt;|

|Type|From|To|
|--|--|--|
|implicit|ComparableNullable&lt;TValue&gt;|System.Nullable&lt;TValue&gt;|
|implicit|System.Nullable&lt;TValue&gt;|System.Nullable&lt;TValue&gt;|
|implicit|TValue|ComparableNullable&lt;TValue&gt;|
|explicit|ComparableNullable&lt;TValue&gt;|TValue|

## Examples

[[Example.ComparableNullable]]

## Applies to

|Product|Versions|
|--|--|
|.NET|8, 9, 10|
|.NET Standard|2.0, 2.1|
