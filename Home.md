# About the SDK
### Localization and Geometry Detection
Sturfee has developed the world’s first city-scale Visual Positioning Service (VPS) using cutting edge advancements in satellite imaging, deep learning, geometrical computer vision, and big data to provide on-the-ground localization and environmental awareness to cameras based on what’s seen from the sky.
Using just a few pictures from your camera device, we are able to determine:


    1. accurate user location
    2. user’s orientation and gaze target
    3. 3D geometry of the local surroundings (planar surfaces and meshes)

### VPS Localization Flow

VPS localization follows roughly the same flow for each app using the Sturfee-VPS SDK.
1. Initialize the XR Session using the [XRSessionManager](XRSessionManager) (Turns on the device camera and sensors)
2. Point the camera at the surroundings (take image(s))
3. Ask the SDK to localize (send image(s) to the server)
4. Wait for the localization to complete (server response; usually within 1-2 seconds)
5. Initiate the AR experience (use your imagination!)



# Requirements

In order to use VPS, we have few hardware and software requirements.

#### Outdoors ONLY

Sturfee VPS technology only works on the streets! So go outside and experience world-scale AR at its finest.

#### GPS Accuracy: 30m

In the current version of VPS, we use the device's GPS sensor to get an initial location and search within 30 meters of this location to perform accurate localization.  

#### Unity: version 2020.3.11f1

While the Sturfee-VPS SDK can work on older versions of Unity, we are officially supporting Unity 2020.3.11f1. This is especially important for integrating with ARkit and ArCore.

    
# Setup 
We encourage you to go through the [Getting Started](https://developer.sturfee.com/quick-start) document.

1. Generate a [token](https://developer.sturfee.com/sdk) and keep it handy for next step.
2. Import the package from git url `https://github.com/sturfeeinc/com.sturfee.vps.sdk.git` using Package Manager
3. Install SDK package (unitypackage) available inside the package installed from git in step 2
4. Open `Sturfee -> Configure` window and paste the token from step 1 in API key (under Subscription tab) and hit "Request Access"    

<br><br>
Furthermore, you can refer to API reference [here](XRSession)