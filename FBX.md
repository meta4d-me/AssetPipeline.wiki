# Setup FBX SDK environment

1. Download latest FBX SDK from Maya website : https://www.autodesk.com/developer-network/platform-technologies/fbx-sdk-2020-0. You should choose x64 version and match your machine's platform.
![image](https://user-images.githubusercontent.com/75730859/235344238-196a162d-386f-407a-a91f-7af56f9f2d8a.png)

2. Click fbxsdk.exe to install. Make sure SDK installs successfully.

3. Create a local folder in your disk, such as D:\fbx. Then you need to create three sub-folders : `include, lib, runtime`. The include folder needs to copy all files under `%root%\Autodesk\FBX\FBX SDK\%version%\include`. The lib folder needs to copy `libfbxsdk.lib` and other lib files with suffix "-
mt.lib" under `%root%\Autodesk\FBX\FBX SDK\%version%\lib\vs2019\x64\debug`. And `libfbxsdk.dll` file needs to copy to new created runtime folder.
![1682844598642](https://user-images.githubusercontent.com/75730859/235344344-f0567d02-bbe7-43be-adbc-10e00bf4888e.png)
![image](https://user-images.githubusercontent.com/75730859/235344321-e7ef109b-7c2b-497b-b061-888838352cee.png)
![image](https://user-images.githubusercontent.com/75730859/235344291-8feb3f9c-c91b-495e-a1a2-b8945be7f01f.png)


3. For AssetPipeline, there are multiple kinds of commerial sdks to integrate. The way is to create a `commercial_sdk_locations.bat` under %Root%/auto folder. For fbx, you need to set environment variable FBX_SDK_DIR inside this bat file. For example, `SET FBX_SDK_DIR=D:\fbx`.

4. Click make bat again, the makefile will read current sdk configs to generate FbxProducer/FbxConsumer/... projects.