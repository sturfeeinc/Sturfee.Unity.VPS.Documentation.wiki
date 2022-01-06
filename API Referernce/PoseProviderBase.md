_class in SturfeeVPS.Core and implements interface `IPoseProvider`_

## Description
Abstract base class for PoseProvider that inherits from Monobehaviour

## Public Methods

Method | Description | Returns 
------------ | ------------- | ----------
GetOrientation | Gets orientation of device in world coordinate system| `Quaternion`
GetPosition | Gets relative position of device in world coordinate system | `Vector3`
GetProviderStatus | Gets provider's current status | `ProviderStatus`
Destroy | Destroy any Objects/GameObjects that were cretaed using this provider | `void`

