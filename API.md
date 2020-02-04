# VRM to Model

```cs
var fi = new FileInfo(path);
var bytes = File.ReadAllBytes(path);

if (!Glb.TryParse(bytes, out Glb glb, out Exception ex))
{
    throw ex;
}

var storage = new Vrm10.Vrm10Storage(fi, glb.Json.Bytes, glb.Binary.Bytes);
var model = ModelLoader.Load(storage);
```

# Model to GameObject

```cs
// 左手系に変換
model.ConvertCoordinate(VrmLib.Coordinates.Unity);

var impoter = new UniVRM10.RuntimeUnityBuilder();
var assets = impoter.ToUnityAsset(model);
UniVRM10.ComponentBuilder.Build10(model, impoter, assets)
```

# GameObject to Model

```cs
var exporter = new UniVRM10.RuntimeVrmConverter();
var model = exporter.ToModelFrom10(target);
```

# Model to VRM

```cs
VrmLib.Model model;
// 右手系に変換
model.ConvertCoordinate(VrmLib.Coordinates.Gltf);
var bytes = model.ToGlb();
```
