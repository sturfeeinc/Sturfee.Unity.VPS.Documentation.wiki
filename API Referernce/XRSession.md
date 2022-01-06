_class in SturfeeVPS.Core_

## Description
Current active session and main entry point to this SDK. This session object is the interface between the SDK and your app.	

## Public Methods

Method | Description
------------ | -------------
[PerformLocalization](#PerformLocalization) | Performs Localization by capturing multiple frames. 
[EnableVPS](#EnableVPS) | Begins the process to perform localization to enable VPS on current session
[CancelVPS](CancelVPS) |  Stops current VPS Localization request, if any
[DisableVPS](DisableVPS) | Resets any offsets applied using VPS Localization
[GetXRCameraOrientation](#GetXRCameraOrientation) | Gets XR Camera's current orientation in World coordinate system
[GetXRCameraLocation](#GetXRCameraLocation) | Gets XR Camera's current location in Geo-spatial coordinate system(Lat, Lon, Alt)
[GetOrientationOffset](#GetOrientationOffset) | Gets offset orientation that can be applied to orientation read from sensor (PoseProvider).The resulting orientation is equivalent to [GetXRCameraOrientation](GetXRCameraOrientation)
[GetLocationOffset](#GetLocationOffset) | Gets offset position that can be added to local position read from sensor (PoseProvider).The resulting position is equivalent to [GetXRCameraLocation](GetXRCameraLocation), but converted into local space


## Properties

Property Name | Description
--------------- | ------------
[PoseProvider](#PoseProvider) | Returns the PoseProvider interface the current XR session is configured with.
[GpsProvider](#GpsProvider) | Returns the GpsProvider interface the current XR session is configured with.
[VideoProvider](#VideoProvider) | Returns the VideoProvider interface the current XR session is configured with.

<br><br>

---
### PerformLocalization()

`PerformLocalization()`

#### Description
Performs Localization by capturing multiple frames/pictures. After calling this function, SDK will asynchrously capture [ScanProperties.TargetCount()](Scan-Properties) pictures at an yaw angle difference of [ScanProperties.YawAngle()](Scan-Properties)
<br>

---
### EnableVPS()

`EnableVPS()`

#### Description
Begins the process to perform localization to enable VPS on current session
<br>

---
### CancelVPS()

`CancelVPS()`

#### Description
 Stops current VPS Localization request, if any.
<br>

---
### DisableVPS()

`DisableVPS()`

#### Description
  Resets any offsets applied using VPS Localization
<br>

---
### GetXRCameraOrientation()

`GetXRCameraOrientation()`

#### Description
Get XR Camera's current orientation in World coordinate system

<br>

---
### GetXRCameraLocation()

`GetXRCameraLocation()`

#### Description
Gets XR Camera's current location in Geo-spatial coordinate system(Lat, Lon, Alt)

<br>

---
### GetOrientationOffset()

`GetOrientationOffset()`

#### Description
Gets offset orientation that can be applied to the orientation read from sensor (PoseProvider).The resulting orientation is equivalent to [GetXRCameraOrientation](#GetXRCameraOrientation)<br>

---
### GetLocationOffset()

`GetLocationOffset()`

#### Description
Gets offset position that can be added to local position read from sensor (PoseProvider).The resulting position is equivalent to [GetXRCameraLocation](#GetXRCameraLocation), but converted into local space<br>

---

### VideoProvider

`Videoprovider`

#### Description
Returns the VideoProvider interface the current XR session is configured with.<br>

---
### PoseProvider

`PoseProvider`

#### Description
Returns the PoseProvider interface the current XR session is configured with.
<br>

---
### GpsProvider

`GpsProvider`

#### Description
Returns the GpsProvider interface the current XR session is configured with.<br>

---



