```cs
using System;
using System.IO;
using UnityEngine;
```

# VRM to Model

```cs
        VrmLib.Model ReadModel(string path)
        {
            var bytes = File.ReadAllBytes(path);

            if (!VrmLib.Glb.TryParse(bytes, out VrmLib.Glb glb, out Exception ex))
            {
                Debug.LogError($"fail to Glb.TryParse: {path} => {ex}");
                return null;
            }

            var storage = new Vrm10.Vrm10Storage(glb.Json.Bytes, glb.Binary.Bytes);
            var model = VrmLib.ModelLoader.Load(storage, path);
            return model;
        }
```

## This is possible on a thread

```cs
return Task.Run(()=>{
    return ReadModel(path);
});
```

# Model to GameObject

This requires a ScriptThread.

```cs
        GameObject BuildGameObject(VrmLib.Model model)
        {
            // convert Coordinate from Gltf to Unity
            VrmLib.ModelExtensionsForCoordinates.ConvertCoordinate(model, VrmLib.Coordinates.Unity);

            var importer = new UniVRM10.RuntimeUnityBuilder();

            // GLTF: create unity assets(texture, material, mesh, GameObject etc...)
            var assets = importer.ToUnityAsset(model);

            // VRM: build vrm component(blendshape, lookat, springbone etc...)
            UniVRM10.ComponentBuilder.Build10(model, importer, assets);

            return assets.Root;
        }
```

## フレームレートが落ちないようにする(TODO)

１フレームの処理を小さく小出しにして、スパイクを少なくする場合

# GameObject to Model

```cs
        VrmLib.Model ToModel(UnityEngine.GameObject target)
        {
            var exporter = new UniVRM10.RuntimeVrmConverter();
            var model = exporter.ToModelFrom10(target);
            return model;
        }
```

# Model to VRM

```cs
        byte[] ToVrm10(VrmLib.Model model)
        {
            // 右手系に変換
            VrmLib.ModelExtensionsForCoordinates.ConvertCoordinate(model, VrmLib.Coordinates.Gltf);
            var bytes = Vrm10.ModelExtensions.ToGlb(model);
            return bytes;
        }
```
