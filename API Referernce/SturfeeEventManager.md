_class in SturfeeVPS.Core_

## Description
Singleton managing the events for XR session

## Static

Method | Description
--------|----------
Instance | Gets the current instance object of `SturfeeEventManager`

## Public Events

Event | Description | Returns
------------|-------------------|---------
OnSessionInitializing | Fires when XR Session has started initializing | `void`
OnTilesLoaded |  Fires when tiles are loaded in session | `void`
OnSessionReady | Fires when Sturfee XR Session is initialized and ready. |  `void`
OnReadyForScan |  Fires after SDK is ready to scan for localization | `void`
OnLocalizationSuccessful | Fires after the localization request completes successfully. | `void`
OnLocalizationLoading | Fires when localization request is made. | `void`
OnFrameCaptured | Fires after every frame capture during localization. Returns the frame number that was captured | `int`
OnLocalizationFail  | Fires when Localization request fails | `string` error, `string` errorId

