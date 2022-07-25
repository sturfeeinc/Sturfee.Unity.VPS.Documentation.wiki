_class in Sturfee.DigitalTwin.CMS_

## Description

Provides functionalities to download,cache and load CMS assets in a space

**Note**: Please make sure you have initialized services by calling `ServiceManager.Instance.Init()`  before using  any of the below functions

## Public Methods

Method | Description
------------ | -------------
[AvailableInCache](#AvailableInCache) | Checks if all the assets for the given space are already downloaded and saved in cache
[DownloadAssets](#DownloadAssets) | Downloads assets for this space and saves in cache
[LoadAssets](#LoadAssets) | Loads all the assets saved in cache for this space. 

<br><br>

---
### AvailableInCache

`bool AvailableInCache(XrSceneData space)`

#### Description

Checks if assets needed for this space is already downloaded and saved in local cache

Returns true if all the assets are availale in cache

#### Params
Name | Description
-----|----
`space` | Space for which cache needs to be checked

<br>

---
### DownloadAssets

`DownloadAssets(XrSceneData space, Action<float> progress = null)`

#### Description
Downloads assets for this space and saves in cache

#### Params

Name | Description
-----|----
`space` | Space for which assets need to be downloaded
`progress` | download progress callback. Range (0,1)  
<br>

---
### LoadAssets

`LoadAssets(XrSceneData space, XrAssetLoadEvent onXrAssetLoadProgress = null, XrAssetLoadEvent onXrSceneLoadProgress = null, XrAssetErrorEvent onXrSceneLoadError = null)`

#### Description
Loads all the assets saved in cache for this space. Assets are first loaded into memory and then added to unity scene as gamobjects

#### Params

Name | Description
-----|----
`space` | Space for which assets need to be downloaded
`onXrAssetLoadProgress` | asset load progress callback. Range (0,1) 
`onXrSceneLoadProgress` | scene load progress callback.  Range (0,1) 
`onXrSceneLoadError` | error callback called when loading fails



