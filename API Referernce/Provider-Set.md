A provider set is a combination of a PoseProvider, a GpsProvider and a VideoProvider. 

This SDK ships with pre-defined provider sets that are designed to work with different platforms that are supported. 

For example, if you want to read pose from ARFoundation you can use the script `ARPoseProvider` that reads all the pose from ARFoundations's ARCamera. Similary, if you want to use the camera feed texture that ARFoundation uses to render  the background, you can use `ARVideoProvider`. However, you won't need ARFoundation to read any GPS readings so you can simply use `SturfeeGPSProvider` which is a generic GPSProvider that reads Gps values from your device. The combination of all the above providers (`ARPoseProvider`, `ARVideoProvider` & `SturfeeGPSProvider`) forms a provider set which can then be used in your scene use VPS localization along with ARFoundation

This combination is already a part of this SDK and the provider set is called `AR Provider Set`. This provider set is also the default provider set when you create `SturfeeXRSession` object in the scene.


