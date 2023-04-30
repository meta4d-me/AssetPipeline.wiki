If you want to experience AssetPipeline, you can follow github action to build projects. And choose one of example projects to have a try.

![image](https://user-images.githubusercontent.com/75730859/235349827-bb2e0f63-fdcf-4297-b011-e5cad05be1db.png)

For example, set `ConvertGenericToCatDog` project as Startup project. Then modify this project's debug command line arguments : `D:\cube.gltf D:\cube.cdbin`. The first parameter is the input file path which can be any file formats supported by assimp and the second parameter is the output file path which will convert to CD Scene format data.

![image](https://user-images.githubusercontent.com/75730859/235350030-b8346d4a-4b6d-4bf0-9f78-ec197b30ee3d.png)

Processor module has a log output for you to view scene information.
![image](https://user-images.githubusercontent.com/75730859/235350148-f7a681c6-cf0d-47da-bf70-d1f5a8120f1d.png)

Also, you can see node hierarchy and mesh, material, texture info.
![image](https://user-images.githubusercontent.com/75730859/235350184-4b40a9d1-5136-4889-9b16-d1ed51d296fb.png)

We also care about performance issue so that we store all scene objects in plain array. We don't want to write a big class to storage every related data inside it to make a big object. That is not CPU cache friendly if you just want to loop all transform nodes or all mesh nodes. In our way, the memory address is consistent when you loop every kind of scene objects. And different scene objects are associated with object ID which is same to plain array index which can be O(1) to get the object you want.

![image](https://user-images.githubusercontent.com/75730859/235350468-c298a2bc-cf50-4c36-8046-231575ae7725.png)
