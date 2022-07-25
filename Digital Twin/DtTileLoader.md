_class in Sturfee.DigitalTwin.Tiles_

## Description

Provides functionalities to download,cache and load Digital Twin tiles for a given location


**Note**: Please make sure you have initialized services by calling `ServiceManager.Instance.Init()`  before using  any of the below functions

## Public Methods

Method | Description
------------ | -------------
[AvailableInCache](#AvailableInCache) | Checks if all the tiles needed for the given location are already downloaded and saved in cache
[DownloadTilesAt](#DownloadTilesAt) | Downloads all tiles for the location provided and saves them in cache
[LoadTilesAt](#LoadTilesAt) | Load all the tiles needed for this location from cache into scene

<br><br>

---
### AvailableInCache

`bool AvailableInCache(double latitude, double longitude)`

#### Description

Checks if all the tiles needed for the provided latitude, longitude are already downloaded and saved in cache

Returns true if all the tiles are availale in cache

#### Params
Name | Description
-----|----
`latutude` | latiitude of the location to check in cache
`longitude` | longitude of the location to check in cache

<br>

---
### AvailableInCache(geohash)

`bool AvailableInCache(string geohash)`

#### Description

Checks if all the tiles needed for the provided geohash location are already downloaded and saved in cache

Returns true if all the tiles are availale in cache

#### Params
Name | Description
-----|----
`geohash` | 7-digit geohash of the location to check in cache

<br>

---
### DownloadTilesAt

`DownloadTilesAt(double latitude, double longitude, DtTileLoadEvent progress = null, DtTileLoadEvent error = null)`

#### Description
Downloads tiles at given latitude, longitude

#### Params

Name | Description
-----|----
`latutude` | latitude of tile download location 
`longitude` | longitude of tile download location 
`progress` | download progress callback. Range (0,1)
`error` | error callback called when download fails

<br>

---
### DownloadTilesAt(geohash)

`DownloadTilesAt(string geohash, DtTileLoadEvent progress = null, DtTileLoadEvent error = null)`

#### Description
Downloads tiles at given latitude, longitude

#### Params

Name | Description
-----|----
`geoHash` | 7-digit geohash of tile load location 
`progress` | download progress callback. Range (0,1)
`error` | error callback called when download fails

<br>

---
### LoadTilesAt

`LoadTilesAt(double latitude, double longitude, DtTileLoadEvent progress = null, DtTileLoadEvent error = null)`

#### Description
Load all the tiles needed for this location from cache into scene

#### Params

Name | Description
-----|----
`latutude` | latitude of tile load location 
`longitude` | longitude of tile load location 
`progress` | load progress callback. Range (0,1)
`error` | error callback called when download fails

<br>

---
### LoadTilesAt(geohash)

`LoadTilesAt(string geohash, DtTileLoadEvent progress = null, DtTileLoadEvent error = null)`

#### Description
Load all the tiles needed for this geohash location from cache into scene

#### Params

Name | Description
-----|----
`geoHash` | 7-digit geohash of tile load location 
`progress` | load progress callback. Range (0,1)
`error` | error callback called when download fails



