

_Scene in Sturfee/Examples/Surface Detection_

This scene illustrates surface detection feature that is provided by this SDK. After the session is localized, simply tap anywhere in the scene to see a grid appear. This grid also has it's orientation  perpendicular to the surface of the tapped structure

Notice the ProviderSet in SturfeeXRSession inspector is set to `Photosphere Provider Set`. This allows us to quickly test this feature in editor. If you are making a build to a handheld device change the provider set to `AR Provider Set`

### GameObjects :

  __SturfeeXrSession__ : Initializes XRSession using the the selected provider set in ProviderSet dropdown.   
 
  __SatellliteScanControler__ : Handles all aspects of localization, including the UI, calls to the Sturfee VPS server, and event handling.  

  __XRCamera__ : Applies Pose obtained from XRSession to XRCamera.

  __Debugger__ : Adds a helper UI toggle that toggles visibility of debug buildings and terrain. This would be needed only for debugging purposes

  __SturfeeXRLight__ : A GameObject with Light component which gets its intensity and color values based on sun's direction at the location provided by GPS Provider.   

  __Grid Display__ : Consists of a script that calls this SDK's Surface Detection API



