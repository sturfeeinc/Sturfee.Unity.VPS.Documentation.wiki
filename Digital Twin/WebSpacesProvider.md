_class in Sturfee.DigitalTwin.Spaces_

## Description

Spaces are the backbone of this SDK. Using this script you can create,publish,delete or find a space. Within a space you can load your AR and VR session. Additionally, you can also use the networking features within this sdk to host and/or join spaces

<span style="color:red">
Note: Please make sure you have initialized services by calling `ServiceManager.Instance.Init()`  before using  any of the below functions
</span>
<br><br>

## Public Methods

Method | Description
------------ | -------------
[FindSpaces](#FindSpaces) | Find all spaces matching the filter
[CreateSpace](#CreateSpace) | Create a space locally. <br>Note : Created will only be saved on server when SaveSpace is called
[SaveSpace](#SaveSpace) | Saves/Publish this space. If successful, this space can be found using FindSpaces
[DeleteSpace](#Deletespace) | Deletes this space locally and remote

<br><br>

---
### FindSpaces

`List<XrSceneData> FindSpaces(FindSpacesFilter filter, CancellationToken? token, int page = 1, int count = 10)`

#### Description

Find all spaces matching the filter. 

Returns a list of spaces(a.k.a scene data). Returned data is paginated. Use page and count parameters to fetch the spaces accordingly 

#### Params
Name | Description
-----|----
`filter` | filter for finding spaces
`token`| CancellationToken
`page`| start page number 
`count`| number of spaces after start page number

<br>

---
### CreateSpace

`CreateSpace(XrcsUserData user, double latitude, double longitude)`

#### Description
Create a space locally.

#### Params

Name | Description
-----|----
`user` | User who is creating this space
`latitude` | latitude at which the space needs to be created
`longitude` | longitude at which the space needs to be created
<br>

---
### SaveSpace

`SaveSpace(XrSceneData space)`

#### Description
aves/Publish this space. If successful, this space can be found using FindSpaces

#### Params

Name | Description
-----|----
`space` | space to save/publish


<br>

---
### DeleteSpace

`DeleteSpace(XrSceneData space)`

#### Description
Deletes this space locally and remote

#### Params

Name | Description
-----|----
`space` | space to delete




