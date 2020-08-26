# Getting Started

## Prerequisites

- Unity 2019.3.15f1
- Unity Android Module (**even if you are not building to Android**)
- Unity iOS Module (**even if you are not building to iOS**)

   ![alt text](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Unity+2.0/Modules.png "Android and iOS Modules")

## Unity SDK Setup

1. In Unity, go to `Assets->Import Package->Custom Package...` and navigate to the the SDK package you downloaded [here](https://developer.sturfee.com/sdk)
2. Open Package Manager window and add `Multiplayer HLAPI` and `XR Legacy Input Helpers` packages
3. After the package is imported, go to Sturfee->Configure in the main menu

   ![alt text](https://s3-us-west-1.amazonaws.com/sturfee-public-share/Documentation/Images/GettingStarted/unity-sdk_sturfee-menu-1.JPG "Sturfee Menu")
   
4. Paste your access token and hit "Request Access"

   ![alt text](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Unity+2.0/Paste+token+here.png "Request Access")
   
5. This should unlock more options in the Sturfee Editor window. Keep this window open for the next section.

   ![alt text](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Unity+2.0/Token+features.png "Access Granted")
   

## AR Scene Setup

1. Delete the default "Main Camera" and "Directional Light" from the scene
2. In the Sturfee Editor window, click on the "Objects" tab

   ![alt text](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Unity+2.0/XR+objects.png "XR Objects")
   
3. If this is your first time, you should see "First time Setup". Go ahead and click that before proceeding further.
4. Click the "Create XRSession" button and note that a new GameObject was added to the scene
5. Click the "Create XRCamera" button and note that a new Camera was added to the scene
6. Click the "Create XRLight" button and note that a new light was added to the scene
7. Click the "Create WorldAnchor" button and note that a new GameObject was added to the scene 
8. In the scene, add a 3D object (i.e. Cube, Sphere, etc) as a child to the new WorldAnchor GameObject

   ![alt text](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Unity+2.0/WorldAnchor.png "Scene Setup")
   
9. Click on the WorldAnchor in the hierarchy and find the attached WorldAnchor script in the inspector. Set the GPS coordinates somewhere nearby (you can use an online map to get a valid location and elevation, such as [this](http://www.mapcoordinates.net/en)).

   ![alt text](https://s3-us-west-1.amazonaws.com/sturfee-public-share/Documentation/Images/GettingStarted/unity-sdk_map-for-world-anchor-setup-1.JPG "Map for World Anchor")
   
10. Add LocalizationScanner prefab from Assets/SturfeeVPS/SDK/Localization to your scene. This will take care of all aspects of localization, including the UI, calls to the sturfee VPS server, and event handling.
11. Finally add SturfeeUIManager prefab from Assets/Sturfee/Resources/UI/SturfeeUI which provides helpful UI functionality outside of localization
12. If EventSystem is not added by default add EventSystem by selecting UI/EventSystem after right-clicking in hierarchy window


   
## ARkit and ArCore

### Change Provider Set

ArCore                     |  ArKit
:-------------------------:|:-------------------------:
![](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Unity+2.0/Arcore+provider+set.png)  |  ![](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Unity+2.0/Arkit+provider+set.png)

### Setting up ArKit
  
1. In the Provider Set dropdown of `SturfeeXRSession` gameobject in scene select ArKit Provider Set.
 
### Setting up ArCore
 
1. Go to `Edit->Project Settings->Player Settings` to open the Player Setting inspector window
2. Scroll down to `XR Settings` section and check `ArCore Supported`. Remember to uncheck if not working with ArCore
3. In the Provider Set dropdown of `SturfeeXRSession` gameobject in scene select ArCore Provider Set.

## Build

### Android

1. Go to File->Build Settings and change your platform to Android
2. Click the "Player Settings" button
3. Find the "Other Settings" in the Editor window and edit the **Package Name** to your choice
4. If you are using ArCore configure your project settings based on [this](https://developers.google.com/ar/develop/unity/quickstart-android#configure_project_settings)
5. Save and Build the Project

### iOS

1. Go to File->Build Settings and change your platform to iOS
2. Click the "Player Settings" button
3. Find the "Other Settings" in the Editor window and set the **Bundle Identifier** to your choice
4. Make sure Camera and Location permissions are enabled (Player Settings -> iOS tab -> Other Settings -> Configuration section)

![alt text](https://s3-us-west-1.amazonaws.com/sturfee-public-share/Documentation/Images/GettingStarted/unity-sdk_arkit-permissions-1.JPG "ARkit permissions")

5. Save and Build the Project

## Play

After you deployed the build onto your device, go outside near the location where you added your `WorldAnchor` object and start the app. Once the device camera feed starts, point your camera outward and hit the scan button and follow the arrows on screen to capture images. After a moment, you should see your object exactly where you placed it on the map!


## Next Steps

1. Now that you've set up the SDK, go check out the [Overview](Home) to understand more about how our technology works so you can start building your own Sturfee VPS app.
2. Also checkout the API reference for XRSession [here](XRSession)

