# Smombie

## Introduction

The Smombie Android App is designed to help users detect and track their walking patterns using Convolutional Neural Networks (CNN). This wiki page provides documentation and information about the app's functionality, architecture, and usage.

## Table of Contents

- [App Overview](#app-overview)
- [Installation](#installation)
- [Usage](#usage)
- [CNN Model](#cnn-model)
- [Contributing](#contributing)
- [References](#references)

## App Overview

![overview](https://github.com/pogihae/Smombie/assets/76048647/d26188da-e790-449c-b53b-9fc390b4dff9)


## Installation

To install the Smombie Android App, follow the steps below:

1. **Step 1**: Download the APK file from the [GitHub repository](https://github.com/pogihae/Smombie).
2. **Step 2**: Enable installation from unknown sources on your Android device. To do this, navigate to `Settings > Security` and enable the "Unknown Sources" option.
3. **Step 3**: Connect your Android device to your computer using a USB cable.
4. **Step 4**: Transfer the downloaded APK file to your Android device.
5. **Step 5**: On your Android device, locate the transferred APK file using a file manager app.
6. **Step 6**: Tap on the APK file to start the installation process.
7. **Step 7**: Follow the on-screen instructions to complete the installation.
8. **Step 8**: Once the installation is complete, you will find the Smombie app icon in your app drawer.

> Note: Make sure that your Android device meets the minimum system requirements which is over 7.0.

If you encounter any issues during the installation process or have questions about compatibility, please refer to the **Issue** section or reach out to our support team.

Feel free to modify these installation steps based on the specific requirements of your Smombie Android App and any additional instructions or considerations that need to be mentioned.

## Usage

| Press Start | Just Walk! |
|----------|----------|
| <img src="https://github.com/pogihae/Smombie/assets/76048647/a1ac532a-6ccc-4a19-8a93-9d3bb0e54bc4" alt="Image" width="200" height="360" /> | <img src="https://user-images.githubusercontent.com/76048647/236119168-647fa600-6a6b-40f7-84b9-d629b8288438.gif" alt="Image" width="200" height="360" /> |


> Note: Provided app is only available in Gachon University. You must train your own data.

## CNN Model

EfficientNetb0

The code for training the model that goes into our app is train.py in the model folder. 
If you want to improve this app for your local region, we recommend fine-tuning the model with your own data.
Exporting and validating to ONNX is also included, so it's just a matter of collecting data and tweaking a few variables.

# How to train?

Prepare your data

Create a folder in the rootpath to hold the data. Create three folders with subfolders: tests, train, and vaild, 
and inside each folder create five folders: crosswalk, door, road, sidework, and stair, and put the data in them. 
There is an example in *sampleDataset.zip. 
We also recommend a ratio of train:tests:vaild of 7:2:2.
The rootpath is defined as "./data/project/", which can be changed if desired.




## Contributors

- [Park Minseok](https://github.com/pogihae)
- [Contributor 2](https://github.com/contributor2)
- [Contributor 3](https://github.com/contributor3)

This wiki page is open to contributions. If you have any suggestions, improvements, or would like to add more information, feel free to edit this page on GitHub.

