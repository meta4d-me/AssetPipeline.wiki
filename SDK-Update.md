AssetPipeline needs to apply SDK example to people who are not familiar with it and it is better to render some objects to visualize data correctly.
So we have a standalone example repo : https://github.com/CatDogEngine/CDSDK_Example.

After git clone the example repo, you need to follow these steps to update it:
1. Open CDSDK_Example.sln. Build and run. Make sure that current example is correct.
2. Find a successful AssetPipeline build from Github action : https://github.com/CatDogEngine/AssetPipeline/actions/workflows/win64_vs2022.yml.
3. Usually, we will use a offical main branch build. For example, https://github.com/CatDogEngine/AssetPipeline/actions/runs/5097867139. Download the zip.
4. Note that the downloaded package's PR number. PR number will be an important commit message.
5. Unzip downloaded file. Copy public/**.* folder to CDSDK_Example/Includes/CDScene/**.*. Replace files if already existed.
6. Copy build/bin/Debug/**.* to CDSDK_Example/Libs/**.*. Note that you can remove .pdb files to save repo size.
7. Then rebuild project to see if any new compile warning/error happens. Fix it.
8. Convert CDSDK_Example/Models/scene.gltf to a .cdbin file to replace scene.cdbin. Because serialization may change after SDK update.
9. Make sure that demo looks same with before.
10. Commit all update changes. Note that you should write the PR number in the commit message so others can know example's current status.