

_Scene in SturfeeVPS/Examples/AR/_

This scene illustrates how you can use this SDK on top of your already exisiting XR scene. If you have a project or a scene that uses ARFoundation objects then you simply need to add this SDK related objects like `SturfeeXRSession`, `XRCamera`, `SatelliteScanController` and  `XRLight` in your scene. No additional changes will be needed in any of you other scene objects. 

Notice the ProviderSet in SturfeeXRSession inspector is set to `AR Provider Set`.

### GameObjects :

  __SturfeeXrSession__ : Initializes XRSession using the the selected provider set in ProviderSet dropdown.   
 
  __SatellliteScanControler__ : Handles all aspects of localization, including the UI, calls to the Sturfee VPS server, and event handling.  

  __XRCamera__ : A unity camera that gets its pose updates (using VPS) from XRSession

  __Debugger__ : Adds a helper UI toggle that toggles visibility of debug buildings and terrain. This would be needed only for debugging purposes

  __SturfeeXRLight__ : A GameObject with Light component which gets its intensity and color values based on sun's direction at the location provided by GPS Provider. 
 
  __StartMessage__ : A helper script that provides UI for ground plane detection at the beginning of app's runtime. Detected ground plane is used by SDK to accurately detect the height of XRCamera

  __ARSession__ : ARFoundation's ARSession object

  __ARSessionOrigin__ : ARFoundation's ARSessionOrigin object


