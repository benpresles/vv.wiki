![logoHOME](https://user-images.githubusercontent.com/106101286/171228882-c47a9e2c-3d15-4c77-8736-a29bfb085dcd.png)

  
CLITK (for Command Line Insight Toolkit) is a multiplatform toolbox for medical image processing and analysis. This set of solutions includes algorithms for pre-processing, segmentation, registration, analysis, evaluation of the results obtained as well as the VV visualization tool and more. This wiki presents you the installation steps of the tutorials for using these tools. This tutorial was done on Windows 10 and will be done soon on other OS.

<br>

## Contents

1. [Pre-requisite sources and tools](#1-pre-requisite-sources-and-tools)
2. [Download CLITK](#2-download-CLITK)
3. [Compiling CLITK](#3-compiling-CLITK)
4. [CLITKtools Wiki and examples](#4-CLITK-tools-wiki-and-examples)
5. [Create a new tool for CLITK](#5-creat-a-new-tool-for-CLITK)

<br>

## 1. Pre-requisite sources and tools
To use CLITK, your system needs the following third party software (click on the link to get the download links a step by step installation instructions):
* [Visual Studio 2022](https://github.com/benpresles/vv/wiki/Visual-Studio-2022)  
* [Qt 5.12](https://github.com/benpresles/vv/wiki/Qt-5.12)  
* [ITK 4.13.3](https://github.com/benpresles/vv/wiki/ITK-4.13.3)  
* [VTK 8.2.0](https://github.com/benpresles/vv/wiki/VTK-8.2.0)  
* [Git 2.36.1](https://github.com/benpresles/vv/wiki/git-2.36.1) (only for contributers)  

Other versions are compatible but not tested yet, we advise you to use the one indicated.

<br>

## 2. Download CLITK
Create on your computer a folder **“YOURCLITKFOLDER”**.
Depending on your use of CLITK there are 2 ways to download it:
1. For users, simple download of the archive
2. For contributors, use git to download and upload files

<br>  

**For users**  
Click on the link below: [https://github.com/benpresles/vv](https://github.com/benpresles/vv)  
Click on **“Code”** button > **“Download ZIP”**:

![clitk11](https://user-images.githubusercontent.com/106101286/171135253-992af986-00dc-4a14-a228-f4bb1a834e08.png)

Uncompressed the vv-master.zip files in the folder **“YOURCLITKFOLDER\vv-master”**.

<br>  

**For contributors**  
Click on the link below: [https://github.com/benpresles/vv](https://github.com/benpresles/vv)  
Click on **“Code”** button and then click on the button next to the URL to copy it:

![clitk22](https://user-images.githubusercontent.com/106101286/171134504-f1c50a74-733a-4e1f-a27e-9652f70822e0.png)

In your Git folder, launch **“git-cmd.exe”**.  
Go to **“YOURCLITKFOLDER”** and enter the command **“git clone + the copied URL"** ([https://github.com/benpresles/vv.git](https://github.com/benpresles/vv.git)).  
The CLITK project is now in **“YOURCLITKFOLDER\vv”**:  

![clitk3](https://user-images.githubusercontent.com/106101286/171185830-9f741a28-46d7-47b6-9ba3-cae309f7006c.png)

<br>

## 3. Compiling CLITK
Open Visual Studio 2022 and click on **“Open a local folder”**:  
 
![VSopening22](https://user-images.githubusercontent.com/106101286/171067880-2dc046d5-646c-4a17-90d9-a2beccad8a2c.png)

<br>  

For users only, select the folder **“YOURCLITKFOLDER\vv-master”.**  
For contributors, select the folder **“YOURCLITKFOLDER\vv”.**  
Wait the ending of CMake process (the output from CMake is displayed in the “Output” square in Visual Studio window). When the Cmake shows the message “CMake generation finished”, click on **“Open CMake Settings editor”** to edit the compilation parameters of CLITK:

![clitk44V2](https://user-images.githubusercontent.com/106101286/171151844-8b48bbf8-7ba3-4bce-80ac-7fe594ff7603.png)

<br>  

Wait again the “Cmake generation finished” signal and then in “CMake Variables and cache”:

<br> 

1. Checked **“Show advanced variables”**

<br>

2. Make sure **“Qt5\*\*\*_DIR”** option is correct.  
The good folder is **"YOURQT5FOLDER/5.12.2/msvc2017_64/lib/cmake/Qt5\*\*\*"** (see the image below).  
If you have made a change:
* Save the CMakeSettings.json file (“File” > “Save CMakeSettings.json” or Ctrl + S)
* The option is checked and not in bold

![clitk55v2](https://user-images.githubusercontent.com/106101286/171151863-3e1b9bae-5109-4cc1-86cb-5631da1c5e83.png)

<br>  

3. Make sure **“ITK_DIR”** option is correct. By default for a Debug Mode compilation, the good folder is **“YOURITKFOLDER/out/install/x64-Debug/lib/cmake/ITK-4.13”**.  
If you have made a change:
* Save the CMakeSettings.json file (“File” > “Save CMakeSettings.json” or Ctrl + S)
* The option is checked and not in bold
<br>

4. Make sure **“VTK_DIR”** option is correct. By default for a Debug Mode compilation, the good folder is **“YOURVTKFOLDER/out/install/x64-Debug/lib/cmake/vtk-8.2”**.  
If you have made a change:
* Save the CMakeSettings.json file (“File” > “Save CMakeSettings.json” or Ctrl + S)
* The option is checked and not in bold
<br>

5. **Checked “CLITK_BUILD_REGISTRATION”**, this option is now checked and in blod. 
* Save the CMakeSettings.json file (File > Save CMakeSettings.json or Ctrl + S)
* The option is checked and not in bold
<br>

6. **Checked “CLITK_BUILD_SEGMENTATION”**, this option is now checked and in blod 
* Save the CMakeSettings.json file (File > Save CMakeSettings.json or Ctrl + S)
* The option is checked and not in bold
<br>

7. **Checked “CLITK_BUILD_TOOLS”**, this option is now checked and in blod 
* Save the CMakeSettings.json file (File > Save CMakeSettings.json or Ctrl + S)
* The option is checked and not in bold
<br>

8. **Checked “CLITK_EXPERIMENTAL”**, this option is now checked and in blod 
* Save the CMakeSettings.json file (File > Save CMakeSettings.json or Ctrl + S)
* The option is checked and not in bold
<br>

**CAUTION: At this step, make sure that all changes have been applied correctly.**

<br>  

9. To compile, 
* Click on **“Build” > “Build All”** in the menu bar
* Click on **“Build” > “Install CLITK”** in the menu bar
CLITK is now install in “YOURCLITKFOLDER/vv-master/out/install/x64-Debug/bin” for users or “YOURCLITKFOLDER/vv/out/install/x64-Debug/bin” for contributors  by default (you can change this folder with the option “CMAKE_INSTALL_PREFIX”)
<br>

10. **PATH environment variable update**

For Windows 10 system:  
Press “Start” button > enter “Edit the system environment variables” (you must be Administrator to do that)  
Click on “Environment variables” button

![WinSystemProperties](https://user-images.githubusercontent.com/106101286/171127875-08cab41f-ce09-4e24-b0d6-b9bf99078f37.png)

In “System variables” square, double click on “Path” to edit the PATH environment variable.

![WinEnvironmentVariables](https://user-images.githubusercontent.com/106101286/171127848-efd853c4-7840-42ef-bb92-f6c16fe20dbb.png)

* Click on “New” button and add "YOURQT5FOLDER\5.12.2\msvc2017_64\bin"
* Click on “New” button and add "YOURITKFOLDER\out\install\x64-Debug\bin"
* Click on “New” button and add "YOURVTKFOLDER\out\install\x64-Debug\bin"
* For users, click on “New” button and add  
"YOURCLITKFOLDER\vv-master\out\install\x64-Debug\bin"  
For contributors, click on “New” button and add  
"YOURCLITKFOLDER\vv\out\install\x64-Debug\bin"

![WinEditEnvironmentVariable](https://user-images.githubusercontent.com/106101286/171127000-c1bf0ef7-4f6e-493c-9a64-f995bdf4379d.png)

Now, you can use all tools in "YOURCLITKFOLDER\vv-master\out\install\x64-Debug\bin" for users or "YOURCLITKFOLDER\vv\out\install\x64-Debug\bin" for contributors.

<br>

## 4. CLITK tools Wiki and examples
Work in progress...

<br>

## 5. Create a new tool for CLITK
Work in progress...  
  


