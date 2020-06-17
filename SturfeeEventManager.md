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
OnSessionReady | Fires when Sturfee XR Session is initialized and ready. |  `void`
OnSessionFailed | Fires when Sturfee XR Session initialization fails.  | `string` error 
OnLocalizationSuccessful | Fires after the localization request completes successfully. | `void`
OnLocalizationLoading | Fires when localization request is made. | `void`
OnFrameCaptured | Fires after every frame capture during localization. Returns the frame number that was captured | `int`
OnLocalizationFail  | Fires when Localization request fails | `ErrorType` errorType, `string` error

