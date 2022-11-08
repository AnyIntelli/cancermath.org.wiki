DEPRECATED PROJECT
********
> **[Download "aidScans 4.7"](https://github.com/AnyIntelli/cancermath.org/raw/main/aidscans_4.7_setup.exe)** / Released - November 2013 / Size - 3.9 MB / Platform - Windows 7+

## Download and Requirements
The program requires Windows, .NET Framework 4.0, 1G RAM, 1GHz+ CPU, 256MB free on hard disk. Setup above would check whether the framework is available and download/install it if required. You will need administrative permissions to perform installation.

## Overview
Solution is designed for object volume calculation based on tomography data. The software estimates brain tumor volume, volume of the brain and would handle different types of tumors and objects which are visible at CT/MRI scans. The aim of the software is to provide full support to researchers who treat oncology diseases. Feel free to [contact us](https://agata.anyintelli.com/contact) for improvements.

## Tumor volume estimation
Importance of the quantitative analysis of a tumor linked with decision of surgical intervention: “to be or not to be?”. Slices set of a brain is prepared using tomograph ([MRI](https://en.wikipedia.org/wiki/Magnetic_resonance_imaging), [CT](https://en.wikipedia.org/wiki/Computed_tomography)). Volume of a tumor and near-brain space are required for decision making. Tumour and near-brain space do not have simple forms, thus calculation is performed by the application. You can find tumor estimated below appeared on CT scans of brain.

### Slices
The brain slices. Tumor area was marked at each slice.

![Example 1. Slices](https://github.com/AnyIntelli/cancermath.org/raw/main/aidscans/head.jpg)

### Volume
All tumor areas were calculated, as well as volume of the tumor.

![Example 1. Volume](https://github.com/AnyIntelli/cancermath.org/raw/main/aidscans/volume.jpg)

## Head 3D-model reconstruction
The aidScans is able to render 3D-models of objects. The head model you can see below was reconstructed using set of MRI slices. The model itself, points and outlines, was obtained by the aidReady library.

### Example 2. Slices
170 head slices. Ones were received from a MRI tomograph. 

![Example 2. Slices](https://raw.githubusercontent.com/AnyIntelli/cancermath.org/main/aidscans/head_samples.jpg)

### Example 2. Surface noise filtering
The head model was reconstructed using slices listed before.

![Example 2. Surface noise filtering](https://raw.githubusercontent.com/AnyIntelli/cancermath.org/main/4_3_vs_4_4.png)

### Example 2. 3D Model
The head model was reconstructed using slices listed before.

![Example 2. 3D Model](https://raw.githubusercontent.com/AnyIntelli/cancermath.org/main/aidscans/head_model.jpg)

### Example 2. 3D Model. Export to AutoCAD. Wireframe.
The head model was reconstructed using slices listed before.

![Example 2. 3D Model. Export to AutoCAD. Wireframe.](https://github.com/AnyIntelli/cancermath.org/raw/main/aidscans/head_cad_2.png)

### Example 2. 3D Model. Export to AutoCAD.
The head model was reconstructed using slices listed before.

![Example 2. 3D Model. Export to AutoCAD.](https://github.com/AnyIntelli/cancermath.org/raw/main/aidscans/head_cad_1.png)


## Video Examples
* [Volume estimation](https://youtu.be/roZPi2e7Zhs)
* [Angiogram](https://youtu.be/g9B5WSKqGUY)
