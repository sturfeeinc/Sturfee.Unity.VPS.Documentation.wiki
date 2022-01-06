_class in SturfeeVPS.SDK_

## Description
 Monobehaviour managing lifecycle of XRSession.Provides option of selecting appropriate provider set in inspector

## Public Members
Member | Description
--- | ---
GpsProvider | GpsProvider used to create XRSession. This provider is set in inspector upon selection of provider set dropdown
PoseProvider | PoseProvider used to create XRSession. This provider is set in inspector upon selection of provider set dropdown
VideoProvider | VideoProvider used to create XRSession. This provider is set in inspector upon selection of provider set dropdown
PlayOnStart | If true, [CreateSession](#CreateSession) is called on `Start` method of this MonoBehaviour 


## Public Methods

Method | Description
------------ | -------------
[CreateSession](#CreateSession) | Creates an XRSession based on provider set selected in inspector

<br><br>

---
### CreateSession() 

`CreateSession()`

#### Description
Creates an XRSession based on provider set selected in inspector

---