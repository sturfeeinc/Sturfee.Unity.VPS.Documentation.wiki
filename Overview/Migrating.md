
# Migrating from previous(old) version of SDK

This section guides you with the steps required to migrate your old SturfeeVPS SDK to SDK v2.1.0 or higher

---

## Migrating from SDK before v2.0.3

_If you are migrating from SDK version before v2.0.0 then follow the migration steps from [here](#Migrating-from-SDK-before-v2.0.0)_

1. Delete folder `SturfeeVPS`
2. Delete folder(s) named `GoogleArCore`
3. Delete folder(s) named `UnityArKitPlugin`
4. Follow SDK quickstart installation guide [here](https://developer.sturfee.com/quick-start)

---


## Migrating from SDK before v2.0.0

_Please note that the steps mentioned below are only for guidance. It is possible you may still encounter errors even after following all the steps. It is highly recommended that you familiarize yourself with this version of SDK(v2.1.0 or higher) on a separate unity project before you start updating your SDK_

### Setup

1. Delete folder `Sturfee`
2. Delete folder(s) named `GoogleArCore`
3. Delete folder(s) named `UnityArKitPlugin`
4. Delete folder `Sturfee` in Assets/Resources
5. Follow SDK quickstart installation guide [here](https://developer.sturfee.com/quick-start)

### API Changes

**Namespaces**

1. All namespaces that start with `Sturfee.Unity.XR.Core` can be replaced with `SturfeeVPS.Core` 

    Example:
    ```
    using Sturfee.Unity.XR.Core.Constants; 
    using Sturfee.Unity.XR.Core.Events;       
    .
    .
    .
    using Sturfee.Unity.XR.Core.<any-type-or-namespace-name>; 
    ```

    All the namespaces of the above type can be replaced with 
    ``` 
    using SturfeeVPS.Core;
    ```
2. All other classes that is accessible in Unity but not part of `SturfeeVPS.Core.dll` assembly belong to namespace `SturfeeVPS.SDK` 

    Example : `SturfeeXRSession`, `XRCamera`, `LocalizationScanner`(earlier `LocalizationManager`), `LocalizationUI`, `ToastManager` etc belong to  namespace `SturfeeVPS.SDK`
3. All other scripts under Assets/SturfeeVPS/Examples belong to namespace `SturfeeVPS.SDK.Examples`



**Classes**

1. `GpsPosition` can be replaced with `GeoLocation`

**Functions**

1. `GetXRCameraPosition` is no longer available from XRSession. Use `XRCamera.Pose.Position` static funnction from `XRCamera` class under namespace `SturfeeVPS.SDK`. 
2. `GetXRCameraOrientation` now provides XR Camera's orientation in World Coordinate system. If you want orientation in unity coordinate system then use `XRCamera.Pose.Rotation` static funnction from `XRCamera` class under namespace `SturfeeVPS.SDK`. 
2. `GpsToLocalPosition` is no longer available from XRSession. Use `GeoToUnityPosition` funnction from `Converters` static class under namespace `SturfeeVPS.SDK`. 
4. `LocalPositionToGps` is no longer available from XRSession. Use `UnityToGeoLocation` funnction from `Converters` static class under namespace `SturfeeVPS.SDK`. 
3. `GetLocationCorrection` is no longer available from XRSession. You can use the location from `GetXRCameraLocation` when `OnLocalizationSuccessful` event is called
6. `GetYawOrientationCorrection` and `GetYawOrientationCorrection` will no longer be available from this version of SDK  
7. `DetectSurfaceAtPoint` will no longer be     available from this version of SDK. Refer to `SurfaceDetectino.cs` for alternatives
8. `PerformLocalization` should be used only for initial(multi-frame) localization. For relocalization you can call `PerformRelocalization`


**Events**

1. `OnLocalizationFail(ErrorType type, string error)` changed to `OnLocalizationFail(string error)`
2. Surface Detection related events (`OnDetectSurfacePointComplete`, `OnDetectSurfacePointFailed`) are now moved inside `SturfeeVPS.SDK` namespace under classs `SurfaceDetection`. Refer to `GridDisplay.cs` example script at Assets/SturfeeVPS/Examples/SurfaceDetection

**Providers**

1. GpsProvider : `GetGpsPosition` changed to `GetCurrentLocation`
2. ImuProvider (changed to PoseProvider) : `GetOffsetPosition` changed to `GetPosition`


    
  
