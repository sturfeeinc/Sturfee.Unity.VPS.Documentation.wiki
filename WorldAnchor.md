_class in SturfeeVPS.SDK_

## Description

Monobehaviour attached to `WorldAnchor` gameobject. WorldAnchor objects are just like unity objects but they can also be positioned using geo-spatial coordinates (Latitude, Longitude, Altitude). A `WorldAnchor` can be added by going to Sturfee/Configure window under objects tab or simply by right-clicking in Hierarchy and selecting Create Other --> Sturfee --> WorldAnchor

## Public Members
Member| Description
---|---
SetPositionWhen | When should the GPS location be used: after the XR Session is ready or after Localization
Location | Location in Lat, Lon and Altitude
