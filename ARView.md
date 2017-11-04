**Class**
# ARView
`ARView` is the class that handles Augmented Reality View orientations.
***

## Topics
### Initialization
##### `init` `(ARSceneKit:ARSCNView)`

Initializes 🌞🍳 a new `ARView` object with an [`ARSCNView`](https://developer.apple.com/documentation/arkit/arscnview) 🚀.

##### `init` `(ARSpriteKit:ARSKView)`
Initializes 🌞🍳 a new `ARView` object with an [`ARSKView`](https://developer.apple.com/documentation/arkit/arskview) 👾.

### Configuration
##### `var` `inputViewOrientations`:[`[ARInputViewOrientation]`](https://github.com/AFathi/ARVideoKit/wiki/ARInputViewOrientation)
An array of `ARInputViewOrientation` objects that allow customizing the accepted orientations in a `UIViewController` that contains Augmented Reality scenes.
##### `var` `inputViewOrientationMode`:[`ARInputViewOrientationMode`](https://github.com/AFathi/ARVideoKit/wiki/ARInputViewOrientationMode)
An object that allow customizing which subviews will rotate in a `UIViewController` that contains Augmented Reality scenes.