

Hardware: Dell Laptop (Quadro RTX 3000)


1. Install the AR SDK binaries for End User. They are installed in the C:\Program Files\NVIDIA Corporation\NVIDIA AR SDK\

2. Download the source code and sample application, which hosted on GitHub at: [https://github.com/NVIDIA/BROADCAST-AR-SDK](https://github.com/NVIDIA/BROADCAST-AR-SDK). Put them in the C:\BROADCAST-AR-SDK-master
3. Using the Surrey Face Model
Download the following Surrey Face Model files from [eos project page on GitHub](https://github.com/patrikhuber/eos/tree/master/share):
* sfm_shape_3448.bin
* expression_blendshapes_3448.bin
* sfm_3448_edge_topology.json
* sfm_model_contours.json
* ibug_to_sfm.txt

4. Create the folder _input-path_ and _output-path_ inside the _tools_ folder. Put the download files into _input-folder_, then under the _tools_ folder convert these files to the NVIDIA .nvf format. This file should be written into _output-path_ folder. 


       ConvertSurreyFaceModel.exe --shape=input-path/sfm_shape_3448.bin --blend_shape=input-path/expression_blendshapes_3448.bin --topology=input-path/sfm_3448_edge_topology.json --contours=input-path/sfm_model_contours.json --ibug=input-path/ibug_to_sfm.txt --out=output-path/face_mode10.nvf

5. Place the face_mode10.nvf file in the C:\Program Files\NVIDIA Corporation\NVIDIA AR SDK\models folder, create by SDK installer.

6. Running the sample application. A prebuilt FaceTrace.exe file is supplied with the NVIDIA SDK. This application uses the video feed from the camera.
6.1 Open a Command Prompt window.
6.2 From the samples\FaceTrack folder, execute the run.bat file. (This command launches n OpenCV window with the camera feed and draws a #D face mesh over the largest detected face.
