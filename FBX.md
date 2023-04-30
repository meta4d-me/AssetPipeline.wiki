# Setup FBX SDK environment

1. Download latest FBX SDK from Maya website : https://www.autodesk.com/developer-network/platform-technologies/fbx-sdk-2020-0. You should choose x64 version and match your machine's platform.
![image](https://user-images.githubusercontent.com/75730859/235344238-196a162d-386f-407a-a91f-7af56f9f2d8a.png)

2. Click fbxsdk.exe to install. Make sure SDK installs successfully.

3. Create a local folder in your disk, such as D:\fbx. Then you need to create three sub-folders : `include, lib, runtime`. The include folder needs to copy all files under `%root%\Autodesk\FBX\FBX SDK\%version%\include`. The lib folder needs to copy `libfbxsdk.lib` and other lib files with suffix "-
md.lib" under `%root%\Autodesk\FBX\FBX SDK\%version%\lib\vs2019\x64\debug`. And `libfbxsdk.dll` file needs to copy to new created runtime folder.
![1682845038767](https://user-images.githubusercontent.com/75730859/235344649-0b4a3393-ebda-4ac4-baf7-4825889ccf9e.png)
![1682845013738](https://user-images.githubusercontent.com/75730859/235344650-cafb33a7-1711-477b-ba7a-98b93aa57cb2.png)
![1682845111186](https://user-images.githubusercontent.com/75730859/235344692-191e8e95-1b7a-4b52-8c70-497a0ee0f395.png)

3. For AssetPipeline, there are multiple kinds of commerial sdks to integrate. The way is to create a `commercial_sdk_locations.bat` under %Root%/auto folder. For fbx, you need to set environment variable FBX_SDK_DIR inside this bat file. For example, `SET FBX_SDK_DIR=D:\fbx`.
![image](https://user-images.githubusercontent.com/75730859/235344395-aedbd4ee-6a47-4f49-bd45-3655e288a5a8.png)
![image](https://user-images.githubusercontent.com/75730859/235344449-7e599112-b697-4976-a45b-72e01f17156b.png)

4. Click make bat again, the makefile will read current sdk configs to generate FbxProducer/FbxConsumer/... projects.
![1682845178935](https://user-images.githubusercontent.com/75730859/235344760-43bb1c01-4d2f-49f7-b1dd-5b1522b3ca25.png)