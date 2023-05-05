# 更新到 YiJingFramework.PrimitiveTypes

目前，我们已经发布了新的包 [YiJingFramework.PrimitiveTypes](https://github.com/YiJingFramework/PrimitiveTypes/wiki) 以及一系列相关的包。

实际上，它就相当于是 YiJingFramework.Core 的更新版本。因此，以 YiJingFramework.Core 为首的一系列包将停止维护，其中包括：

- YiJingFramework.Serialization （主要内容现在包含在 YiJingFramework.PrimitiveTypes 中）
- YiJingFramework.Core （主要内容现在包含在 YiJingFramework.PrimitiveTypes 中）
- YiJingFramework.FiveElements （主要内容现在包含在 YiJingFramework.PrimitiveTypes 和 YiJingFramework.EntityRelationships.MostAccepted 中）
- YiJingFramework.StemsAndBranches （主要内容现在包含在 YiJingFramework.PrimitiveTypes 中）
- YiJingFramework.Painting.Deriving （主要内容现在包含在 YiJingFramework.EntityRelationships.MostAccepted 中）
- YiJingFramework.Painting.Presenting （主要内容现在包含在 YiJingFramework.EntityRelationships.MostAccepted 中）

另外，有以下包抛弃了 YiJingFramework.Core 系列的依赖，而更新为 YiJingFramework.PrimitiveTypes 系列，这可能导致较大的 Api 变化：

- YiJingFramework.Annotating
- YiJingFramework.Annotating.Zhouyi

## 差异

在整体理念上，我们意图把更多地内容放在一个包中，避免拆地太过零碎。可以发现， YiJingFramework.PrimitiveTypes 其实相当于是了 YiJingFramework.Core 、 YiJingFramework.FiveElements 与 YiJingFramework.StemsAndBranches 的合并。

同时，我们更放开地使用拼音，而不是一定要找到对应的英语单词。

> 实际上，做这样的更新是因为我们感觉原来的 Core 这个名字取得太随意了，且名不副实（

### 更新 YiJingFramework.Serialization

原本的 YiJingFramework.Serialization 独立出来，主要为了在 YiJingFramework.Core 、 YiJingFramework.FiveElements 与 YiJingFramework.StemsAndBranches 之间复用。

现在， YiJingFramework.PrimitiveTypes 已经包含了上述三个包的所有内容，不再需要把序列化工具独立出来。在命名空间 `YiJingFramework.PrimitiveTypes.Serialization` 下有和先前 YiJingFramework.Serialization 几乎完全一致的内容。

### 更新 YiJingFramework.Core

原本的 YiJingFramework.Core 主要提供了阴阳 `YinYang` 和卦画 `Painting` 。在新的 YiJingFramework.PrimitiveTypes 中，我们相对应地提供了 `Yinyang` 和 `Gua` 。

另外，在 YiJingFramework.PrimitiveTypes.GuaWithFixedCount 提供了若干具有指定爻数的卦的类型，某些情况下可以直接使用此些类型，而不需要额外进行爻数检查。

### 更新 YiJingFramework.FiveElements

原本的 YiJingFramework.FiveElements 主要提供了五行 `FiveElements` 。在新的 YiJingFramework.PrimitiveTypes 中，我们相对应地提供了 `Wuxing` 。

但是，原本由 YiJingFramework.FiveElements 提供的五行关系，并不包含在 YiJingFramework.PrimitiveTypes 中，而是包含在 YiJingFramework.EntityRelationships.MostAccepted 中。

### 更新 YiJingFramework.StemsAndBranches

原本的 YiJingFramework.StemsAndBranches 主要提供了天干 `HeavenlyStem` 和地支 `EarthlyBranch` 。在新的 YiJingFramework.PrimitiveTypes 中，我们相对应地提供了 `Tiangan` 和 `Dizhi` 。

### 更新 YiJingFramework.Painting.Deriving

原本的 YiJingFramework.Painting.Deriving 主要提供了卦画的变化和比较。在新的 YiJingFramework.EntityRelationships.MostAccepted 中，我们提供了卦变化的一些方法。

但是，在 YiJingFramework.EntityRelationships.MostAccepted 中，我们选择直接实现几个静态方法，不再需要创建各种转换器等等。同时也不再提供比较器，如果需要比较，先进行变换，然后判断相等即可。

### 更新 YiJingFramework.Painting.Presenting

原本的 YiJingFramework.Painting.Presenting 主要提供了卦画的转字符和字符串。在新的 YiJingFramework.EntityRelationships.MostAccepted 中，我们提供了卦转字符的方法。

但是，在 YiJingFramework.EntityRelationships.MostAccepted 中，我们没有提供卦转字符串的方法，如果需要，自己实现即可，这非常简单。

### 更新 YiJingFramework.Annotating 和 YiJingFramework.Annotating.Zhouyi

YiJingFramework.Annotating 和 YiJingFramework.Annotating.Zhouyi 的依赖被更新后，它们的部分 Api 可能发生了变化，但是仍然兼容旧版的注解文件。

---

# Update to YiJingFramework.PrimitiveTypes

A new package [YiJingFramework.PrimitiveTypes](https://github.com/YiJingFramework/PrimitiveTypes/wiki) and some related packages has been published yet.

Actually, it is a big update of YiJingFramework.Core, and a series of packages will be no longer in maintenance, including:

- YiJingFramework.Serialization (Its main part is now in YiJingFramework.PrimitiveTypes)
- YiJingFramework.Core (Its main part is now in YiJingFramework.PrimitiveTypes)
- YiJingFramework.FiveElements (Its main part is now in YiJingFramework.PrimitiveTypes and YiJingFramework.EntityRelationships.MostAccepted)
- YiJingFramework.StemsAndBranches (Its main part is now in YiJingFramework.PrimitiveTypes)
- YiJingFramework.Painting.Deriving (Its main part is now in YiJingFramework.EntityRelationships.MostAccepted)
- YiJingFramework.Painting.Presenting (Its main part is now in YiJingFramework.EntityRelationships.MostAccepted)

Meanwhile, these packages has changed their dependency to YiJingFramework.PrimitiveTypes, this may cause lots of api changes：

- YiJingFramework.Annotating
- YiJingFramework.Annotating.Zhouyi

## Differences

In general, we are trying to put more things into one package. You can find it that YiJingFramework.PrimitiveTypes is actually a merged package of YiJingFramework.Core, YiJingFramework.FiveElements and YiJingFramework.StemsAndBranches.

Meanwhile, we are using Pinyin more freely, rather than to find a word in English.

### Update YiJingFramework.Serialization

The original YiJingFramework.Serialization is for being reused by YiJingFramework.Core, YiJingFramework.FiveElements and YiJingFramework.StemsAndBranches.

Now YiJingFramework.PrimitiveTypes has contained all the thing, so their is longer need to separate the serialization tools. In the namespace `YiJingFramework.PrimitiveTypes.Serialization` there is the classes almost completely same as the ones in original YiJingFramework.Serialization.

### Update YiJingFramework.Core

The original YiJingFramework.Core mainly provided Yinyangs (`YinYang`) and painting of Guas (`Painting`). In new YiJingFramework.PrimitiveTypes, there are `Yinyang`s and `Gua`s.

Meanwhile, YiJingFramework.PrimitiveTypes.GuaWithFixedCount contains some classes of fixed count Guas. In some situations, you can use these types to avoid line count checks.

### Update YiJingFramework.FiveElements

The original YiJingFramework.FiveElements provided Wuxings (`FiveElements`). In new YiJingFramework.PrimitiveTypes, there are `Wuxing`s.

However, the relationship between Wuxings, which was provided by YiJingFramework.FiveElements originally, is not provided in YiJingFramework.PrimitiveTypes, but in YiJingFramework.EntityRelationships.MostAccepted.

### Update YiJingFramework.StemsAndBranches

The original YiJingFramework.StemsAndBranches provided Tiangans (`HeavenlyStem`) and Dizhis (`EarthlyBranch`). In new YiJingFramework.PrimitiveTypes, there are `Tiangan`s and `Dizhi`s.

### Update YiJingFramework.Painting.Deriving

The original YiJingFramework.Painting.Deriving has provided some derivations and comparisons between Guas. In new YiJingFramework.PrimitiveTypes, we have also provided some derivations between Guas.

However, the derivations are now just some static methods. And there are no longer comparers provided. If you want to do comparisons, just derive one and detect whether the two Guas are equal.

### Update YiJingFramework.Painting.Presenting

The original YiJingFramework.Painting.Presenting has provided conversions between Guas and characters and strings. In new YiJingFramework.PrimitiveTypes, we have also provided the conversions between Guas and characters.

However, there are no longer conversions between Guas and strings. Just implement one if you want. It's very easy.

### Update YiJingFramework.Annotating and YiJingFramework.Annotating.Zhouyi

Some Apis of YiJingFramework.Annotating and YiJingFramework.Annotating.Zhouyi might have changed, but they are still capable with the old annotation files.