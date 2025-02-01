## Examples

~~~csharp
using Izayoi.Data.Comparable;
using Izayoi.Data.TimestampedObjects;
using System;

public class Example()
{
    public enum SampleEnum
    {
        None = 0,
        Num1 = 1,
        Num2 = 2,
    }

    public void Method1()
    {
        ComparableTimestampedClass<ComparableSample2Class> ctc0 = new();

        // ctc0.Timestamp: 0
        // ctc0.Value: null

        ComparableTimestampedClass<ComparableSample2Class> ctc1 = new(new(1, 2));

        // ctc1.Timestamp: (1234567890)
        // ctc1.Value.Value1: 1
        // ctc1.Value.Value2: 2

        long utcNow = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

        ComparableTimestampedClass<ComparableSample2Class> ctc2 = new(utcNow, new(1, 2));

        // ctc2.Timestamp: (utcNow)
        // ctc2.Value.Value1: 1
        // ctc2.Value.Value2: 2
    }

    public void Method2()
    {
        long utcNow = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

        ComparableTimestampedClass<ComparableSample2Class> ctc1 = new(utcNow, new(1, 2));
        ComparableTimestampedClass<ComparableSample2Class> ctc2 = new(utcNow, new(1, 2));

        if (ctc1 == ctc2)
        {
            // true
        }
    }

    public void Method3()
    {
        long utcNow1 = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

        ComparableTimestampedClass<ComparableSample2Class> ctc1 = new(utcNow1, new(1, 2));

        long utcNow2 = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

        ComparableTimestampedClass<ComparableSample2Class> ctc2 = new(utcNow2, new(1, 2));

        if (ctc1 < ctc2)
        {
            // true
        }
    }

    public void Method4()
    {
        long utcNow = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

        ComparableTimestampedClass<ComparableSample2Class> ctcNull = new(utcNow, null);
        ComparableTimestampedClass<ComparableSample2Class> ctc00 = new(utcNow, new(0, 0));
        ComparableTimestampedClass<ComparableSample2Class> ctc01 = new(utcNow, new(0, 1));

        if (ctcNull < ctc00)
        {
            // true
        }

        if (ctc00 < ctc01)
        {
            // true
        }

        // ctcNull < ctc00 < ctc01
    }

    // Izayoi.Data.Comparable.ComparableEnum<TEnum>
    public void Method5()
    {
        ComparableTimestampedClass<ComparableEnum<SampleEnum>> ctc0 = new();

        // ctc0.Timestamp: 0
        // ctc0.Value: null

        ComparableTimestampedClass<ComparableEnum<SampleEnum>> ctc1 = new(SampleEnum.Num1);

        // ctc1.Timestamp: (1234567890)
        // ctc1.Value.Value: Num1

        long utcNow = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

        ComparableTimestampedClass<ComparableEnum<SampleEnum>> ctc2 = new(utcNow, SampleEnum.Num1);

        // ctc2.Timestamp: (utcNow)
        // ctc2.Value.Value: Num1
    }

    public void Method6()
    {
        long utcNow = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

        ComparableTimestampedClass<ComparableEnum<SampleEnum>> ctc1 = new(utcNow, SampleEnum.Num1);
        ComparableTimestampedClass<ComparableEnum<SampleEnum>> ctc2 = new(utcNow, SampleEnum.Num1);

        if (ctc1 == ctc2)
        {
            // true
        }
    }

    public void Method7()
    {
        long utcNow = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

        ComparableTimestampedClass<ComparableEnum<SampleEnum>> ctcNull = new(utcNow, new());
        ComparableTimestampedClass<ComparableEnum<SampleEnum>> ctc0 = new(utcNow, SampleEnum.None);
        ComparableTimestampedClass<ComparableEnum<SampleEnum>> ctc1 = new(utcNow, SampleEnum.Num1);
        ComparableTimestampedClass<ComparableEnum<SampleEnum>> ctc2 = new(utcNow, SampleEnum.Num2);

        if (ctcNull < ctc0)
        {
            // true (null < SampleEnum.None)
        }

        // ctcNull < ctc0 < ctc1 < ctc2
    }
}

public readonly struct ComparableSample2Class :
    IComparable<ComparableSample2Struct>,
    IEquatable<ComparableSample2Struct>
{
    public ComparableSample2Class(int value1, int value2)
    {
        Value1 = value1;
        Value2 = value2;
    }

    public int Value1 { get; set; }
    public int Value2 { get; set; }

    public int CompareTo(ComparableSample2Class? other)
    {
        if (other is null)
        {
            return 1;
        }

        int compared1 = Value1.CompareTo(other.Value1);

        if (compared1 != 0)
        {
            return compared1;
        }

        int compared2 = Value2.CompareTo(other.Value2);

        if (compared2 != 0)
        {
            return compared2;
        }

        return 0;
    }

    public bool Equals(ComparableSample2Class? other)
    {
        if (other is null)
        {
            return false;
        }

        return
            Value1.Equals(other.Value1) &&
            Value2.Equals(other.Value2);
    }
}
~~~