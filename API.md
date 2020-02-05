# VRM to Model

```cs
VrmLib.Model ReadModel(string path)
{
    var fi = new FileInfo(path);
    var bytes = File.ReadAllBytes(path);

    if (!Glb.TryParse(bytes, out Glb glb, out Exception ex))
    {
        Debug.Error($"fail to Glb.TryParse: {path} => {ex}");
        return null;
    }

    var storage = new Vrm10.Vrm10Storage(fi, glb.Json.Bytes, glb.Binary.Bytes);
    var model = ModelLoader.Load(storage);
    return model;
}
```

## This is possible on a thread

```cs
async Task<VrmLib.Model> ReadModelAsync(string path)
{
    return Task.Run(()=>{
        return ReadModel(path);
    });
}
```

# Model to GameObject

This requires a ScriptThread.

```cs
UnityEngine.GameObject BuildGameObject(VrmLib.Model model)
{
    // convert Coordinate from Gltf to Unity
    model.ConvertCoordinate(VrmLib.Coordinates.Unity);

    var impoter = new UniVRM10.RuntimeUnityBuilder();
    var assets = impoter.ToUnityAsset(model);
    var go = UniVRM10.ComponentBuilder.Build10(model, impoter, assets)
    return go;
}
```

## フレームレートが落ちないようにする(TODO)

１フレームの処理を小さく小出しにして、スパイクを少なくする場合

# GameObject to Model

```cs
VrmLib.Model ConvertGameObject(UnityEngine.GameObject target)
{
   var exporter = new UniVRM10.RuntimeVrmConverter();
   var model = exporter.ToModelFrom10(target);
   return model;
}
```

# Model to VRM

```cs
VrmLib.Model model;
// 右手系に変換
model.ConvertCoordinate(VrmLib.Coordinates.Gltf);
var bytes = model.ToGlb();
```
