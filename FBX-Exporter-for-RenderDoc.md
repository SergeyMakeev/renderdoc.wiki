# What is it?

FBX Exporter for RenderDoc this is an extension to RenderDoc that allows you to export RenderDoc capture as an FBX scene. When exporting the FBX Exporter computes and restores the original transformation of objects in the world, even when an application using complex vertex shaders.

# How does it work?

FBX Exporter solves systems of linear equations to reconstruct a 3d scene from vertices projected onto a screen. This approach allows us to restore the camera transform and camera frustum and the world transform matrices for most 3D objects.

# Installation Instructions

Download and unzip [FBX Exporter beta2.](https://github.com/SergeyMakeev/renderdoc/releases/download/beta2/RenderDoc_0.35_FbxExport_beta2_x64.zip) Run the RenderdocUI.exe from the folder where you unzipped downloaded archive.

# How to use the FBX Exporter?

1. Capture a RenderDoc log using following [instructions.](https://renderdoc.org/docs/how/how_capture_log.html) 

2. Open the RenderDoc log that you previously captured before.

![Image01](https://www.dropbox.com/s/pp0gbk8flf6jzbg/step01.jpg?raw=1)

3. Open the FBX Exporter window.

![Image02](https://www.dropbox.com/s/3e059u9tgr6qrf5/step02.jpg?raw=1)

4. Select the group of events where you want to add to FBX Exporter. Then click a button "Add EID..." to add selected events to FBX Exporter.

![Image03](https://www.dropbox.com/s/ijimd0fru1c47si/step03.jpg?raw=1)

5. The FBX Exporter will immediately begin analyzing of the selected events (draw calls). When an event analysis is finished, its status changes to "Ready to Export."

![Image04](https://www.dropbox.com/s/9ag2lxuyni3qen7/step04.jpg?raw=1)

6. Select the draw calls that have the status "Ready to Export," that you would like to Save to a file.

![Image05](https://www.dropbox.com/s/5kh0f2il3m9gb92/step05.jpg?raw=1)

7. Type desired file name in the Save file dialog.

![Image06](https://www.dropbox.com/s/92qgnu6lk7lwadf/step06.jpg?raw=1)

8. Wait until FBX file is saved.

![Image07](https://www.dropbox.com/s/y7etxkbovqb4prk/step07.jpg?raw=1)

9. You will see the following message when the file is successfully saved.

![Image08](https://www.dropbox.com/s/70a5a4383d4c6a0/step08.jpg?raw=1)

10. Open your favorite 3D editor and import resulting FBX file.

![Image09](https://www.dropbox.com/s/8o4cz2wgej27vre/step09.jpg?raw=1)

11. You will see the complete 3D scene, and for most objects, even the pivots and transformations will be set properly.

![Image10](https://www.dropbox.com/s/9k47wt73lqqmrto/step10.jpg?raw=1)

12. Textures and UV sets will also export from RenderDoc log.

![Image11](https://www.dropbox.com/s/dtoe7k33vqng406/step11.jpg?raw=1)


Enjoy!