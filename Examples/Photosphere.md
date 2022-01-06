

_Scene in Sturfee/Examples/RemoteAR/Photosphere_

This scene is a representation of how an actual outdoor test would look like when you run this scene in editor. This scene is useful in quick iterations for your testing, without having to make a build on a device. It removes the dependency on using device's sensors for IMU and GPS data and also the camera. It uses precaptured data that simulates the outdoor environment.

`Precaptured Data` : A photosphere image and a fixed GPS value 


Notice the ProviderSet in SturfeeXRSession inspector is set to `Photosphere Provider Set`.


__Photosphere Provider set__ is the provider set that provides  the providers used to simulate a real test field using a photosphere image.

  `PhotosphereVideoProvider` : Simulates device's back camera by rendering a photosphere image 

  `PhotospherePoseProvider` : Provides IMU orientation to XRCamera by reading orientation from data stored in a text file. This file consists of orientation mapped for each frame that is used by SampleVideoProvider

  `PhotosphereGpsProvider` : Provides GPS data to XRCamera by reading GPS values from data stored in a text file

  `PhotosphereManager` : Loads pre-captured data and provides an input based controller using either Keyboard or mouse/touch. 
  Provides the option of performing localization _locally_ using the pre-saved localization results on file.



### GameObjects :

  __SturfeeXrSession__ : Initializes XRSession using the the selected provider set in ProviderSet dropdown.   
 
  __SatellliteScanControler__ : Handles all aspects of localization, including the UI, calls to the Sturfee VPS server, and event handling.  

  __XRCamera__ : Applies Pose obtained from XRSession to XRCamera.

  __Debugger__ : Adds a helper UI toggle that toggles visibility of debug buildings and terrain. This would be needed only for debugging purposes

  __SturfeeXRLight__ : A GameObject with Light component which gets its intensity and color values based on sun's direction at the location provided by GPS Provider.   



