_class in SturfeeVPS.Core and implements interface `IGpsProvider`_

## Description
Abstract base class for GpsProvider that inherits from Monobehaviour

## Public Methods

Method | Description | Returns 
------------ | ------------- | ----------
GetCurrentLocation | Gets the current Geo-spatial Location | `GeoLocation`
GetProviderStatus | Gets provider's current status | `ProviderStatus`
Destroy | Destroy any Objects/GameObjects that were cretaed using this provider | `void`

