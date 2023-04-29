* Setup FBX SDK environment

Download FBX SDK from Maya website : https://www.autodesk.com/developer-network/platform-technologies/fbx-sdk-2020-0. You should choose x64 version and match your machine's platform.
Click fbxsdk.exe to install.
For AssetPipeline, there are multiple kinds of commerial sdks to integrate. The way is to create a commercial_sdk_locations.bat under %Root%/auto folder. For fbx, you need to set environment variable FBX_SDK_DIR inside this bat file. For example, SET FBX_SDK_DIR=D:\fbx.
Click make bat again, the makefile will read current sdk configs to generate FbxProducer/FbxConsumer/... projects.