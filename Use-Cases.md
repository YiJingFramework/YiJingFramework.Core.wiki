在项目 `UseCases` 中可以找到所有的代码。

You can find all the codes in the solution directory `UseCases`.

# 阴阳 yin-yang

## using 的命名空间 used namespaces
```csharp
using System;

using YiJingFramework.Core;
```

## 获取或转换阴阳到其他类型 to get or convert yin-yangs
```csharp
YinYang yin = YinYang.Yin;
YinYang yang = new YinYang(isYang: true);
Console.WriteLine($"{yin.ToString()}-{yang}!");
Console.WriteLine();
// Output: Yin-Yang!

_ = YinYang.TryParse(" yang \t\n", out yang);
// case-insensitive and allows white spaces preceding and trailing.

yin = (YinYang)false;

Console.WriteLine($"-1 0 1 2: {(YinYang)(-1)} {(YinYang)0} {(YinYang)1} {(YinYang)2}");
Console.WriteLine();
// Output: -1 0 1 2: Yang Yin Yang Yang

Console.WriteLine($"2 -> {(int)((YinYang)2)}");
Console.WriteLine();
// Output: 2 -> 1
```

## 阴阳运算 to do calculation on yin-yangs
```csharp
// Calculations on yin-yangs works as booleans (yang: true, yin: false).
Console.WriteLine($"yin&yang: {yin & yang} yin|yang: {yin | yang} yin^yang: {yin ^ yang} !yin: {!yin}");
// Output: yin&yang: Yin yin|yang: Yang yin^yang: Yang !yin: Yang
```

# 卦画 painting

## using 的命名空间 used namespaces
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;

using YiJingFramework.Core;
```

## 创建卦画 to create paintings
```csharp
var dui = new Painting(YinYang.Yang, YinYang.Yang, YinYang.Yin); // 兑

var lineArray = new YinYang[] { YinYang.Yin, YinYang.Yang };
var shaoYang = new Painting(lineArray); // 少阳

IEnumerable<YinYang> GetRandomLines()
{
    Random random = new Random();
    for (; ; )
        yield return (YinYang)random.Next(0, 2);
}
var random = new Painting(GetRandomLines().Take(5)); // A painting with five lines.
```

## 作为列表使用 to use as lists of lines
```csharp
Console.WriteLine(dui.Count);
Console.WriteLine();
// Output: 3

for (int i = 0; i < shaoYang.Count; i++)
    Console.Write(shaoYang[i]);
Console.WriteLine();
Console.WriteLine();
// Output: YinYang

foreach (var line in random)
    Console.Write(line);
Console.WriteLine();
Console.WriteLine();
// The output will be the 5 random lines.
```

## 和字符串相互转换 convert to string and try parse
```csharp
Console.WriteLine(dui.ToString()); // yang: 1, yin: 0, yang-yang-yin: 110
Console.WriteLine();
// Output: 110

Console.WriteLine(shaoYang.ToString());
Console.WriteLine();
// Output: 01

var r = Painting.TryParse("111011111", out var myPainting);
Debug.Assert(r is true);
Debug.Assert(myPainting is not null);
// 111011111 -> yang-yang-yang-yin-yang-yang-yang-yang-yang
Console.WriteLine(myPainting[3]);
Console.WriteLine();
// Output: Yin
```

## 和字节数组相互转换 convert to bytes and back
```csharp
byte[] bytes = dui.ToBytes();
/* 
 * yang -> 1, yin -> 0
 * yang,yang,yin -> 0,1,1 (the order is not the same as the string representation)
 * 
 * Add a '1' to represent that it has ended: 0,1,1 -> 1,0,1,1
 * 
 * Expand to a whole byte: 1,0,1,1 -> 0,0,0,0,  1,0,1,1
 */
Debug.Assert(bytes.Length == 1);
Console.WriteLine(Convert.ToString(bytes[0], 2));
Console.WriteLine();
// Output: 1011

bytes = myPainting.ToBytes();
/*
 * 0,0,0,0,  0,0,1,1,  1,1,1,1,  0,1,1,1
 */
Debug.Assert(bytes.Length == 2);
Console.Write(Convert.ToString(bytes[0], 2));
Console.Write(" ");
Console.WriteLine(Convert.ToString(bytes[1], 2));
Console.WriteLine();
// Output: 11110111 11

var myPainting2 = Painting.FromBytes(bytes);
Console.WriteLine(myPainting2.Equals(myPainting));
Console.WriteLine();
// Output: True
```

## 卦画之间进行比较 compare two paintings
```csharp
Console.WriteLine($"{myPainting2.Equals(myPainting)} " +
    $"{myPainting2 == myPainting} " +
    $"{myPainting2.CompareTo(myPainting)} " +
    $"{myPainting2 != myPainting}");
// Output: True True 0 False
```