# WorldAnchor

WorldAnchor objects are just like unity objects but they can also be positioned using geo-spatial coordinates (Latitude, Longitude, Altitude).

 A WorldAnchor can be added by going to Sturfee/Configure window under objects tab or simply by right-clicking in Hierarchy and selecting SturfeeVPS --> WorldAnchor

If you know the accurate GeoLocation at which you want to place your WorldAnchor then you can simply fill out the Latitude, Longitude and Altitude field of this object and attach your asset as a child to this WorldAnchor gameobject. 

In case you don't have exact coordinates for your anchor, you can use the power of Unity Editor to manually set the location of this anchor in editor. To manually adjust the location of a
 WorldAnchor in scene you would typically go through these steps : 

 1. Third-party Map : You can use any third party map application (like Google Maps) to get an initial gps coordinate which can be then used in Unity editor to further determine the accurate location depending on where exactly you want to place this anchor

      ![Third-party-Map](https://sturfee-public-share.s3.us-west-1.amazonaws.com/Documentation/Images/WorldAnchor/Third-party-map.png)

 2. Use Fake GPS : Once you have a latitude and longitude you can go back to Unity, open your scene and enable `Use Fake Gps` in SturfeeGpsProvider component of SturfeeXRSession (make sure the provider set selected is `AR Provider Set`). Fill the latitude and longitude field of GeoLocation with the location value obtained in step 1. This would allow SDK to load tiles using this location.

      ![Fake-GPS](https://sturfee-public-share.s3.us-west-1.amazonaws.com/Documentation/Images/WorldAnchor/Fake-GPS.png)
 
    (Optional) You can test this by simply playing the scene in Editor. You will see Sturfee Tiles loaded for this location. Set the Draw Mode of your scene view to `Shaded Wireframe` to see sturfee tiles in scene view. 

    ![Shared-Wireframe](https://sturfee-public-share.s3.us-west-1.amazonaws.com/Documentation/Images/WorldAnchor/Shared-Wireframe.png)

 3. Create WorldAnchor : Now create a WorldAnchor by right-clicking in hierarchy window and selecting SturfeeVPS-->WorldAnchor. Set the coordinates of this Worldanchor same as step 1. Set the `SetPositionWhen` to `OnTilesLoaded`. This will allow SDK to position this worldAnchor in the scene as soon as the tiles are loaded.  Attach your asset as a child to this WorldAnchor 

      ![Create-WorldAnchor](https://sturfee-public-share.s3.us-west-1.amazonaws.com/Documentation/Images/WorldAnchor/Create-WorldAnchor.png)

      ![SetPositionWhen](https://sturfee-public-share.s3.us-west-1.amazonaws.com/Documentation/Images/WorldAnchor/SetPositionWhen.png)

 4. Scene Mode Edit : Hit Play and wait for tiles to load. Once loaded, you will see the WorldAnchor (along with your asset) placed in scene based on the gps coordinates we have set. 
 
    You can now fine tune this position by clicking `Edit` in inspector window for this WorldAnchor. Edit allows you to move your WorldAnchor in playmode( using transform component) and it's corresponding GPS coordinate is updated accordingly live in inspector. 
    
    At any point you can chose to hit `Save` if you are satisfied with the positioning of this WorldAnchor. This will save the current Gps coordinate as coordinates for this WorldAnchor even after you stop playing the scene

    ![Edit-Save](https://sturfee-public-share.s3.us-west-1.amazonaws.com/Documentation/Images/WorldAnchor/Edit-Save.png)
 
    
