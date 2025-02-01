## Examples

~~~csharp
using Izayoi.Data.Comparable;
using Izayoi.Data.Packs;
using System;

public class Example()
{
    public void Method1()
    {
        ComparableStructPack<int, int> pack1 = new(1, 2);

        ComparableStructPack<bool, byte> pack2 = new(true, 2);
    }

    public void Method2()
    {
        // NG
        //ComparableStructPack<int, int?> pack = new(1, null);

        // NG
        //ComparableStructPack<int, System.Nullable<int>> pack = new(1, null);

        // OK
        ComparableStructPack<int, ComparableNullable<int>> pack = new(1, null);
    }

    public void Method3()
    {
        ComparableStructPack<int, ComparableNullable<int>> pack1 = new(1, null);

        ComparableStructPack<int, ComparableNullable<int>> pack2 = new(1, 0);

        ComparableStructPack<int, ComparableNullable<int>> pack3 = new(1, 1);

        // pack1.Value2.HasValue: false

        // pack2.Value2.HasValue: true
        // pack2.Value2.Value: 0

        // pack3.Value2.HasValue: true
        // pack3.Value2.Value: 1

        if (pack1 < pack2)
        {
            // true
        }

        if (pack2 < pack3)
        {
            // true
        }
    }
}
~~~
