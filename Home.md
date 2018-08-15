**Framework**
# ARVideoKit
Enabling developers to capture videos 📹, photos 🌄, Live Photos 🎇, and GIFs 🎆 with augmented reality components.

***

## Overview
[ARVideoKit](https://github.com/AFathi/ARVideoKit) framework uses Apple's [ARKit](https://developer.apple.com/documentation/arkit), [AVFoundation](https://developer.apple.com/documentation/avfoundation), [Metal](https://developer.apple.com/documentation/metal) and [CoreMedia](https://developer.apple.com/documentation/coremedia) under the hood to render [`ARSCNView`](https://developer.apple.com/documentation/arkit/arscnview) 🚀 or [`ARSKView`](https://developer.apple.com/documentation/arkit/arskview) 👾 content with the device's camera stream. Enabling developers to easily capture videos 📹, photos 🌄, Live Photos 🎇 and GIFs 🎆.

**ARVideoKit** framework simplify the process of:

1. Rendering scenes in real-time.
   - Augmented Reality with **SpriteKit** content
   - Augmented Reality with **SceneKit** content
   - Game **SceneKit** content
2. Writing the rendered scenes into a video file.
3. Starting an audio session.
4. Writing the audio buffers with the rendered scenes.
5. Calculating media time when using pause/resume functionalities.
6. Writing the rendered scenes into a Live Photo file.
7. Writing the rendered scenes into a GIF file.
8. Recording video & audio while playing audio in the background (e.g. playing songs from `Music.app` while recording).
9. Modifying video orientations based on device's orientation.
10. Exporting media to the device's Camera Roll.



## Topics
### Classes 
##### `class` [`ARView`](https://github.com/AFathi/ARVideoKit/wiki/ARView)

A class that configures the Augmented Reality View orientations.

##### `class` [`RecordAR`](https://github.com/AFathi/ARVideoKit/wiki/RecordAR)

A class that renders an `ARSCNView`, `ARSKView`, or `SCNView` content with the device's camera stream to generate a video 📹, photo 🌄, Live Photo 🎇 or GIF 🎆.

##### `class` [`PHLivePhotoPlus`](https://github.com/AFathi/ARVideoKit/wiki/PHLivePhotoPlus)

A [`PHLivePhoto`](https://developer.apple.com/documentation/photos/phlivephoto) sub-class that contains objects to allow manual exporting of a live photo.

### Protocols 
##### `protocol` [`RecordARDelegate`](https://github.com/AFathi/ARVideoKit/wiki/RecordARDelegate)

A protocol that defines the methods triggered when the video recorder status change.

##### `protocol` [`RenderARDelegate`](https://github.com/AFathi/ARVideoKit/wiki/RenderARDelegate)

A protocol that defines the method triggered when the `ARSCNView` or `ARSKView` content is rendered with the device's camera stream.
### References
[ARVideoKit Enumerations](https://github.com/AFathi/ARVideoKit/wiki/ARVideoKit-Enumerations) 