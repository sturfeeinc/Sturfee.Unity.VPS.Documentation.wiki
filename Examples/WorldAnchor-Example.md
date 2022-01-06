

_Scene in Sturfee/Examples/WorldAnchor_

This scene illustrates the WorldAnchor feature of this SDK. 

WorldAnchors are nothing but an empty gameobject that can be placed in any vps-related scene by simply providing a geo-based location i.e. latitude, longitude and altitude. As soon as the  session is loaded the WorldAnchor gameobject calculates it's  position based on the provided geo-location.

Notice the ProviderSet in SturfeeXRSession inspector is set to `Photosphere Provider Set`. This allows us to quickly test this feature in editor. If you are making a build to a handheld device change the provider set to `AR Provider Set`
### GameObjects :


  __SturfeeXrSession__ : Initializes XRSession using the the selected provider set in ProviderSet dropdown.   
 
  __SatellliteScanControler__ : Handles all aspects of localization, including the UI, calls to the Sturfee VPS server, and event handling.  

  __XRCamera__ : Applies Pose obtained from XRSession to XRCamera.

  __Debugger__ : Adds a helper UI toggle that toggles visibility of debug buildings and terrain. This would be needed only for debugging purposes

  __SturfeeXRLight__ : A GameObject with Light component which gets its intensity and color values based on sun's direction at the location provided by GPS Provider.   

  __WorldAnchors__ : Includes multiple WorldAnchor objects as it's child. Objects under `Occluded` are the worldAnchors that are loaded in the scene based on geo-location but they are not visible since they are occcluded behind buildings/terrain. Whereas, objects under `Visible` are also loaded in scene based on their geo-location and these objects are visible as well since they are not occluded   



