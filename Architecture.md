# The idea of AssetPipeline

For a 3D graphics software, it is very common to communicate with different DCC softwares or application specified midwares. Graphics softwares also have different kinds of abilities(Modeling, Animation, Rendering, Simulation, ...) so they designed different kinds of file formats to contain application specified data.

![1682846136766](https://user-images.githubusercontent.com/75730859/235345397-342a124d-280a-40b7-b948-5538badf1947.png)

For example, Maya is professional at Modeling and Animation, Unreal is professional at Realtime Rendering, Enscape is professional at Offline Rendering. Currently, there are hundreds of file formats about 3D graphics softwares. And it is very hard to flow data between them. In the development of 3D digital contents, it often loses some objects and properties after a loop of export and import. Recently, we have new collaborate workflows such Ominiverse but still existed many defects to improve. 

![image](https://user-images.githubusercontent.com/75730859/235345456-9ca9bd4b-622f-4791-a791-f989863d5f89.png)

In open source community, there is a project named assimp which is convenient for developers to convert different 3D file formats. But when it comes to develop advanced features such as punctual lights, skeleton animations, blendshape animations. It occurs many bugs in the data translation.

The best way to solve it is to contribute to assimp and I am active to report issues to assimp and see if I can help to fix. But some designs of basic data struct is different with what we want. For example, assimp bone node reused node to present so it requires to append a special string such as "Assimp_Fbx" to bone node' name. Assimp light data pre-calculates light intensity to light color so that we can't get intensity property after translation. There are serveral cases which will take me many time to modify or impossible to modify. So I decided to write a new translation tool and it also will have more abilities such as integrate different PCG(Procedural Content Generation), AIGC(AI Content Generation) tools in the 3D graphics area.

# Design pattern

At first, we designed a series of APIs to describe objects in the SceneGraph. The design references assimp, OpenGEX and some other related products.

![image](https://user-images.githubusercontent.com/75730859/235349281-b0708b70-5cea-4904-998a-edac5df9a006.png)

Then we designed a pipeline framework to include different modules to generate/import/export data. There are four important concepts inside AssetPipeline : CD Scene SDK, Producer, Consumer, Processor.

CD Scene SDK is a set of APIs to describe scene objects. It is a dll named AssetPipelineCore. The name of CD comes from CatDogEngine.

Producer is a module which takes responsible for converting one kind of data to another kind of data. Different kinds of data to produce is according to different kinds of Producers. For example, FbxProducer is a module to convert fbx data to CD Scene objects. Also, it may not depend on importing any file formats. For example, TerrainProducer generate terrain data by a specified noise algorithm to generate meshes.

Consumer is a module which takes responsible for converting CD Scene objects to another kind of data. Different kinds of data to consume is according to different kinds of Consumers. For example, FbxConsumer is a module to convert CD Scene objects to fbx file format. Also, it may not depend on creating any file formats. For example, you can leverage consumer just to do something.

And every Producer/Consumer is a dll or just a class if you don't want to expose.

Processor is a framework module to connect one Producer to one Consumer. So it can do some common optimization jobs for different Producers and Consumers. For example, you want to operate every produced mesh. You don't need to write your algorithm inside every Producer. You just need to write it in the Processor.

![image](https://user-images.githubusercontent.com/75730859/235349730-dcd79cb2-d997-46fd-a770-49e094e9c249.png)