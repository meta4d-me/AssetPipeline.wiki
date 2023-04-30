If you want to experience AssetPipeline, you can follow github action to build projects. And choose one of example projects to have a try.

![image](https://user-images.githubusercontent.com/75730859/235349827-bb2e0f63-fdcf-4297-b011-e5cad05be1db.png)

For example, set `ConvertGenericToCatDog` project as Startup project. Then modify this project's debug command line arguments : `D:\cube.gltf D:\cube.cdbin`. The first parameter is the input file path which can be any file formats supported by assimp and the second parameter is the output file path which will convert to CD Scene format data.

![image](https://user-images.githubusercontent.com/75730859/235350030-b8346d4a-4b6d-4bf0-9f78-ec197b30ee3d.png)

Processor module has a detail log output for you to view scene data struct.

`ImportSceneFile : D:\Cube.gltf`

`SceneDatabase :`
        `Name : D:\Cube.gltf`
        `AABB :`
                `Min : (x = -1.000000, y = -1.000000, z = -1.000001)`
                `Max : (x = 1.000000, y = 1.000000, z = 1.000000)`
        `AxisSystem :`
                `Handedness : LeftHandSystem`
                `UpAxis : (x = 0.000000, y = 1.000000, z = 0.000000)`
                `FrontAxis : (x = 1.000000, y = 0.000000, z = 0.000000)`
        `UnitSystem :`
                `Unit : CenterMeter`
        `Node count : 1`
        `Mesh count : 1`
        `Material count : 1`
        `Texture count : 2`
        `Camera count : 0`
        `Light count : 0`
        `Bone count : 0`
        `Animation count : 0`
        `Track count : 0`

`[Node 0] ParentID = 4294967295, Name = Cube`
        `Translation : (x = 0.000000, y = 0.000000, z = -0.000000)`
        `Rotation : (w = 1.000000, x = 0.000000, y = 0.000000, z = 0.000000)`
        `Scale : (x = 1.000000, y = 1.000000, z = 1.000000)`
        `[Associated Mesh 0]`

`[Mesh 0] Name = Cube`
        `VertexCount = 36, TriangleCount = 12`
        `[Associated Material 0]`

`[MaterialID 0] Name = Cube`
        `[Associated Texture 0] Type = BaseColor`
                `Path = D:/Cube_BaseColor.png`
        `[Associated Texture 1] Type = Roughness`
                `Path = D:/Cube_MetallicRoughness.png`
        `[Associated Texture 1] Type = Metallic`
                `Path = D:/Cube_MetallicRoughness.png`
        `[Associated Mesh 0] Cube`

`[Texture 0] Type = BaseColor`
        `Path = D:/Cube_BaseColor.png`
`[Texture 1] Type = Metallic`
        `Path = D:/Cube_MetallicRoughness.png`

`AssetPipeline costs 0.294779 seconds`