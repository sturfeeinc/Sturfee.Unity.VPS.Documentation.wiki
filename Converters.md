_class in SturfeeVPS.SDK_

## Description 

Utility class that provides conversion methods between different coordinate systems

## Public Methods

Method | Description
--- | ---
`static` [UnityToWorldRotation](#UnityToWorldRotation) | Gets a World Coordinate System rotation for a rotation provided in Unity Coordinate System
`static` [WorldToUnityRotation](#WorldToUnityRotation) | Gets a World Coordinate System position for a position provided in Unity Coordinate System
`static` [UnityToWorldPosition](#UnityToWorldPosition) | Gets a World Coordinate System position for a position provided in Unity Coordinate System
`static` [WorldToUnityPosition](#WorldToUnityPosition) | Gets a Unity Coordinate System position for a position provided n World Coordinate System
`static` [GeoToUnityPosition](#GeoToUnityPosition) | Gets a Unity Coordinate System position for a location provided in Geo-spatial Coordinate System
`static` [UnityToGeoLocation](#UnityToGeoLocation) | Gets a Geo-spatial location for a position provided in Unity Coordinate System
<br><br>

---
### UnityToWorldRotation

`UnityToWorldRotation(Quaternion unityRotation)`

#### Description

Gets a World Coordinate System rotation for a rotation provided in Unity Coordinate System

---
### WorldToUnityRotation

`WorldToUnityRotation(Quaternion worldRotation)`

#### Description

Gets a World Coordinate System position for a position provided in Unity Coordinate System

---
### UnityToWorldPosition

`UnityToWorldPosition(Vector3 unityPos)`

#### Description

Gets a World Coordinate System position for a position provided in Unity Coordinate System

---
### WorldToUnityPosition

`WorldToUnityPosition(Vector3 worldPos)`

#### Description

Gets a Unity Coordinate System position for a position provided in World Coordinate System

---
### GeoToUnityPosition

`GeoToUnityPosition(GeoLocation location)`

#### Description

Gets a Unity Coordinate System position for a location provided in Geo-spatial Coordinate System

---
### UnityToGeoLocation

`UnityToGeoLocation(Vector3 unityPos)`

#### Description
Gets a Geo-spatial location for a position provided in Unity Coordinate System


---


