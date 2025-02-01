## Examples

~~~csharp
using Izayoi.Data.Packs;
using System;

public class Example()
{
    public void Method1()
    {
        UncomparableStructPack<int, int> pack1 = new(1, 2);

        UncomparableStructPack<bool, byte> pack2 = new(true, 2);
    }

    public void Method2()
    {
        // NG
        //UncomparableStructPack<int, int?> pack = new(1, null);

        // NG
        //UncomparableStructPack<int, System.Nullable<int>> pack = new(1, null);
    }

    public void Method3()
    {
        UncomparableStructPack<int, int> pack1 = new(1, 2);
        UncomparableStructPack<int, int> pack2 = new(1, 2);

        // deprecated
        if (pack1 == pack2)
        {
            // true
        }
    }
}
~~~
