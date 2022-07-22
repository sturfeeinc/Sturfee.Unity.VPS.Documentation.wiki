_class in SturfeeVPS.Networking_

## Description

GeoNetworkTransform is a component that can be attached to a gameobject that you want to synchronize over the network. With this component your gameobjects's pose will be sync'd across the network using the GeoLocation (latitude, longitude) of that gameobject 

## Public Members
Member name | Description
----------- | ------------
[PositionThreshold](#PositionThreshold) | A threshold to prevent sending positional updates over the network on every frame 
[RotationThreshold](#RotationThreshold) | A threshold to prevent sending rotational updates over the network on every frame 
[InterpolatePosition](#InterpolatePosition) | If enabled, interpolates(smooths) positional updates received over the network
[InterpolateRotation](#InterpolateRotation) | If enabled, interpolates(smooths) rotational updates received over the network
[SnapToSurfaceNormals](#SnapToSurfaceNormals) | If enabled, snaps this gameobject to nearest available surface. 
[SnapToTerrain](#SnapToTerrain) | If enabled, snaps this gameobject to nearest available terrain surface. 

<br><br>

---
### PositionThreshold

`float PositionThreshold`

#### Description

A threshold to prevent sending positional updates over the network on every frame 

When the distance between previous frame and current frame is greater than or equal to the threshold value, only then the position is updated over the network

<br>

---
### RotationThreshold

`float RotationThreshold`

#### Description

A threshold to prevent sending rotational updates over the network on every frame 

When the angle in degrees between previous frame and current frame is greater than or equal to the threshold value, only then the rotation is updated over the network

<br>

---
### InterpolatePosition

`bool InterpolatePosition`

#### Description

If enabled, interpolates(smooths) positional updates received over the network

For example, when your gameobject is at position A and you receive an update on that gameobject from network, say position B. Change in position from A to B will be smooth and will take over multiple frames.

<br>

---
### InterpolateRotation

`bool InterpolateRotation`

#### Description

If enabled, interpolates(smooths) rotational updates received over the network

For example, when your gameobject is at rotation A and you receive an update on that gameobject from network, say rotation B. Change in porotationition from A to B will be smooth and will take over multiple frames.

<br>

---
### SnapToSurfaceNormals

`bool SnapToSurfaceNormals`

#### Description

If enabled, snaps this gameobject to nearest available surface.

<br>

---
### SnapToTerrain

`bool SnapToTerrain`

#### Description

If enabled, snaps this gameobject to nearest available terrain surface.

<br>

---




