class in MinimalUtility / Inherits from: [UnityEngine.Graphic](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/api/UnityEngine.UI.Graphic.html) / Implemented in: MinimalUtility.Runtime

# Description

空処理のGraphicクラスです。

EmptyGraphicクラスは利用者から呼び出されることを想定したクラスではなく、基本的にUnity上でのアタッチが主な利用法です。

単にGraphicを継承したクラスが必要なときに便利です。

もちろん、何か必要な機能があるのであれば、Graphicを継承した各コンポーネント（Image, Text, TextMeshPro）を使うべきです。

# Inherited Members

## Protected Methods

### OnPopulateMesh(VertexHelper)

#### Declaration

```cs
protected override void OnPopulateMesh(VertexHelper vh)
```

#### Description

[UnityEngine.UI.Graphic.OnPopulateMesh(VertexHelper)](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/api/UnityEngine.UI.Graphic.html#UnityEngine_UI_Graphic_OnPopulateMesh_UnityEngine_UI_VertexHelper_)を参照してください。

EmptyGraphicクラスでは、頂点情報をクリアする処理のみで上書きしています。

#### Parameters

| Type         | Name | Description           | 
| ------------ | --- | --------------------- | 
| VertexHelper | vh  | --- | 

## Public Methods

### SetMaterialDirty()

#### Declaration

```cs
public override void SetMaterialDirty()
```

#### Description

[UnityEngine.UI.Graphic.SetMaterialDirty()](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/api/UnityEngine.UI.Graphic.html#UnityEngine_UI_Graphic_SetMaterialDirty)を参照してください。

EmptyGraphicクラスでは、空処理で上書きしています。

### SetVerticesDirty()

#### Declaration

```cs
public override void SetVerticesDirty()
```

#### Description

[UnityEngine.UI.Graphic.SetVerticesDirty()](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/api/UnityEngine.UI.Graphic.html#UnityEngine_UI_Graphic_SetVerticesDirty)を参照してください。

EmptyGraphicクラスでは、空処理で上書きしています。