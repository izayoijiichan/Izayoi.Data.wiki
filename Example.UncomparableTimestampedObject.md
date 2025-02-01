## Examples

~~~csharp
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
        UncomparableTimestampedObject<SampleEnum> uto0 = new();

        // uto0.Timestamp: 0
        // uto0.Value: SampleEnum.None

        UncomparableTimestampedObject<SampleEnum> uto1 = new(SampleEnum.Num1);

        // uto1.Timestamp: (1234567890)
        // uto1.Value: SampleEnum.Num1

        long utcNow = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

        UncomparableTimestampedObject<SampleEnum> uto2 = new(utcNow, SampleEnum.Num2);

        // uto2.Timestamp: (utcNow)
        // uto2.Value: SampleEnum.Num2

        UncomparableTimestampedObject<SampleEnum> uto3 = new(utcNow, SampleEnum.Num2);

        // uto3.Timestamp: (utcNow)
        // uto3.Value: SampleEnum.Num2

        if (uto2 == uto3)
        {
            // true
        }
    }

    public void Method2()
    {
        UncomparableTimestampedObject<int?> uto0 = new();

        // uto0.Timestamp: 0
        // uto0.Value: SampleEnum.None

        UncomparableTimestampedObject<int?> uto1 = new(1);

        // uto1.Timestamp: (1234567890)
        // uto1.Value.HasValue: true
        // uto1.Value.Value: 1

        long utcNow = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

        UncomparableTimestampedObject<int?> uto2 = new(utcNow, 1);

        // uto2.Timestamp: (utcNow)
        // uto2.Value.HasValue: true
        // uto2.Value.Value: 1

        UncomparableTimestampedObject<int?> uto3 = new(utcNow, 1);

        // uto2.Timestamp: (utcNow)
        // uto2.Value.HasValue: true
        // uto2.Value.Value: 1

        UncomparableTimestampedObject<int?> uto4 = new(utcNow, null);

        // uto3.Timestamp: (utcNow)
        // uto3.Value.HasValue: false

        if (uto2 == uto3)
        {
            // true
        }
    }
}
~~~
