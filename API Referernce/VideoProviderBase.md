_class in SturfeeVPS.Core and implements interface `IVideoProvider`_

## Description
Abstract base class for VideoProvider that inherits from Monobehaviour

## Public Methods

Method | Description | Returns 
------------ | ------------- | ----------
GetCurrentFrame | Gets current frame of video as an image | `Texture2D`
GetHeight | Gets height of the video texture | `int`
GetWidth | Gets width of the video texture | `int`
IsPortrait | Determines whether the screen orientation is portrait | `bool`
GetProjectionMatrix | Gets Projection Matrix of Device Camera | `Matrix4x4`
GetFOV  | Gets Field of View of Device Camera | `float`
GetProviderStatus | Gets provider's current status | `ProviderStatus`
Destroy | Destroy any Objects/GameObjects that were cretaed using this provider | `void`
