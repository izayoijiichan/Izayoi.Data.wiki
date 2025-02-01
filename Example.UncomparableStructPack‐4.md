## Examples

~~~csharp
using Izayoi.Data.Packs;
using System;

public class Example()
{
    public void Method1()
    {
        UncomparableStructPack<int, int, int, int> pack1 = new(1, 2, 3, 4);

        UncomparableStructPack<bool, byte, short, int> pack2 = new(true, 2, 3, 4);
    }

    public void Method2()
    {
        // NG
        //UncomparableStructPack<int, int, int, int?> pack = new(1, 2, 3, null);

        // NG
        //UncomparableStructPack<int, int, int, System.Nullable<int>> pack = new(1, 2, 3, null);
    }

    public void Method3()
    {
        UncomparableStructPack<int, int, int, int> pack1 = new(1, 2, 3, 4);
        UncomparableStructPack<int, int, int, int> pack2 = new(1, 2, 3, 4);

        // deprecated
        if (pack1 == pack2)
        {
            // true
        }
    }
}
~~~
