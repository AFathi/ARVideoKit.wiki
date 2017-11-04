**Class**
# RecordAR
`RecordAR` is an [`ARView`](https://github.com/AFathi/ARVideoKit/wiki/ARView) sub-class that renders an `ARSCNView` or `ARSKView` content with the device's camera stream to generate a video 📹, photo 🌄, live photo 🎇 or GIF 🎆.

***

## Topics
### Initialization
##### `init` `(ARSceneKit:ARSCNView)`
Initializes 🌞🍳 a new `RecordAR` object with an [`ARSCNView`](https://developer.apple.com/documentation/arkit/arscnview) 🚀.

##### `init` `(ARSpriteKit:ARSKView)`
Initializes 🌞🍳 a new `RecordAR` object with an [`ARSKView `](https://developer.apple.com/documentation/arkit/arskview) 👾.

### Configuration
##### `var` `delegate`:[`RecordARDelegate`](#)
An object that passes the AR video recorder errors and status through the protocol methods.
##### `var` `renderAR`:[`RenderARDelegate`](#)
An object that passes the AR rendered content through the protocol method.
##### `var` `status`:[`RecordARStatus`](#)
An object that returns the AR recorder current status.
##### `var` `micStatus`:[`RecordARMicrophoneStatus`](#)
An object that returns the current Microphone status.
##### `var` `requestMicPermission`:[`RecordARMicrophonePermission`](#)
An object that allow configuring when to ask for Microphone permission, if needed. Default is `.auto`.
##### `var` `fps`:[`ARVideoFrameRate`](#)
An object that allow customizing the video frame per second rate. Default is `.auto`.
##### `var` `videoOrientation`:[`ARVideoOrientation`](#)
An object that allow customizing the video orientation. Default is `.auto`.
##### `var` `onlyRenderWhileRecording`:`Bool`
A boolean that enables or disables AR content rendering before recording for image & video processing. Default is `true`.
##### `var` `onlyRenderWhileRecording`:`Bool`
A boolean that enables or disables AR content rendering before recording for image & video processing. Default is `true`.
##### `var` `enableAudio`:`Bool`
A boolean that enables or disables audio recording. Default is `true`.
##### `var` `enableMixWithOthers`:`Bool`
A boolean that enables or disables audio `mixWithOthers` if audio recording is enabled. This allows playing music and recording audio at the same time. Default is `true`.
##### `var` `onlyRenderWhileRecording`:`Bool`
A boolean that enables or disables AR content rendering before recording for image & video processing. Default is `true`.
##### `var` `adjustVideoForSharing`:`Bool`
A boolean that enables or disables adjusting captured media for sharing online. Default is `true`.
##### `var` `adjustGIFForSharing`:`Bool`
A boolean that enables or disables adjusting captured GIFs for sharing online. Default is `true`.
##### `var` `deleteCacheWhenExported`:`Bool`
A boolean that enables or disables clearing cached media after exporting to Camera Roll. Default is `true`.
### Methods
