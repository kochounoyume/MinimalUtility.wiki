# 記述途中

class in MinimalUtility / Inherits from: [UnityEngine.Math](https://docs.unity3d.com/ja/2021.1/ScriptReference/Mathf.html) / Implemented in: MinimalUtility.Runtime

# Description

三角関数や対数関数などの一般的な数値関数の定数や静的メソッドを提供するMathクラスです。

# Inherited Members

## Public Field

***

### PI

#### Declaration

```cs
public const float PI = 3.1415927f;
```

#### Description


円周率（読み取り専用）



***

### Infinity

#### Declaration

```cs
public const float Infinity = float.PositiveInfinity;
```

#### Description

無限大（読み取り専用）



***

### NegativeInfinity

#### Declaration

```cs
public const float NegativeInfinity = float.NegativeInfinity;
```

#### Description

負の無限大（読み取り専用）


***

### Deg2Rad

#### Declaration

```cs
public const float Deg2Rad = 0.017453292f;
```

#### Description

度からラジアンに変換する定数（読み取り専用）


***

### Rad2Deg

#### Declaration

```cs
public const float Rad2Deg = 57.29578f;
```

#### Description

ラジアンから度に変換する定数（読み取り専用）


***

## Public ??????

### Epsilon

#### Declaration

```cs
get => Mathf.Epsilon;
```

#### Description
ごくわずかな浮動小数点の値（読み取り専用）



## Public Methods

### Abs(float)

#### Declaration

```cs
public static float Abs(in float f) => System.Math.Abs(f);
```

#### Description
/f/の絶対値を返します

***

### Abs(value)

#### Declaration

```cs
public static int Abs(in int value) => System.Math.Abs(value);
```

#### Description
/value/の絶対値を返します


***

### Approximately

#### Declaration

```cs
return (double)System.Math.Abs(b - a) < (double)Max(1E-06f * Max(System.Math.Abs(a), System.Math.Abs(b)), Mathf.Epsilon * 8f);
```

#### Description
2つの浮動小数点値を比較し、近似している場合は true を返します


***


### Min(float, float)

#### Declaration

```cs
(double)a < (double)b ? a : b;
```

#### Description
2つ以上の値から最小値を返します


***

### Min(int, int)

#### Declaration

```cs
a < b ? a : b;
```

#### Description
2つ以上の値から最小値を返します


***

### Max(float, float)

#### Declaration

```cs
(double)a > (double)b ? a : b;
```

#### Description
2つ以上の値から最大値を返します.


***

### Max(int, int)

#### Declaration

```cs
a > b ? a : b;
```

#### Description
2つ以上の値から最大値を返します.
