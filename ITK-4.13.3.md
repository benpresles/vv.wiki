![mcplatforms_itk](https://user-images.githubusercontent.com/106101286/170846053-cfec1807-0dce-43d2-8bea-d69a1d1e0227.png)

ITK (for Insight Toolkit) is an open-source, cross-platform library that provides developers with an extensive suite of software tools for image analysis. This library is necessary to use clITK.

<br>

## To download
Click on the link below: [https://itk.org/download/](https://itk.org/download/)  
In “An Earlier Release - No longer supported (4.13.3) > Library Source Code” click on “InsightToolkit-4.13.3.zip“ to download.

![ITK11](https://user-images.githubusercontent.com/106101286/171150201-8f799cfa-f9dc-453d-a32d-6173742567e8.png)

Create a folder “YOURITKFOLDER”. Uncompressed “InsightToolkit-4.13.3.zip“ here.  
CAUTION: this path must not be longer than 35 characters, otherwise you may get an error message when you open the folder with Visual Studio 2022.

<br>

## To compile
Open Visual Studio 2022 and click on **“Open a local folder”**.

![VSOpenning](https://user-images.githubusercontent.com/106101286/171150958-f8d16e1c-5f8c-410f-8f3d-a1cb4bb98d16.png)

<br>

Select the folder “YOURITKFOLDER”.
Wait the ending of CMake process (the output from CMake is displayed in the “Output” square in Visual Studio window). When the Cmake shows the message **“CMake generation finished”**, click on **“Open CMake Settings editor”** to edit the compilation parameters of ITK.

![clitk44V2](https://user-images.githubusercontent.com/106101286/171152078-21f9b6ef-795a-4232-9d8d-d516ba130656.png)

<br>

Wait again the “Cmake generation finished” signal and then in “CMake Variables and cache”:  
1. Checked “Show advanced variables”  
2. Make sure **“BUILD_SHARED_LIBS”** option is checked if so, go to the step 3. Otherwise, checked it. This option is now checked and in blod  
* Save the CMakeSettings.json file (File > Save CMakeSettings.json or Ctrl + S)  
* The option is checked and not in bold 

![ITK44v2](https://user-images.githubusercontent.com/106101286/171153847-b1aea381-ed11-4374-b0e8-12bb344fabda.png)

<br>

3. Checked **“Module_ITKReview”**, this option is now checked and in blod  
* Save the CMakeSettings.json file (“File” > “Save CMakeSettings.json” or Ctrl + S)  
* The option is checked and not in bold  

<br>

**CAUTION: At this step, make sure that all changes have been applied correctly.**  

<br>

4. To compile, 
* Click on **“Build” > “Build All”** in the menu bar  
* Click on **“Build” > “Install ITK”** in the menu bar  
ITK is now install in YOURITKFOLDER/out/install/x64-Debug by default (you can change this folder with the option CMAKE_INSTALL_PREFIX)  









