Issue attached : https://github.com/orgs/SlangLab-NU/projects/2/views/1?pane=issue&itemId=36443170
Some available choices of tech stack we can use on AAC apps:
### 1. React Native

**Pros:**
- **Cross-Platform**: Write once and run on both iOS and Android.
- **Mature**: Established community, lots of libraries, plugins, and third-party integrations.
- **Performance**: While not quite native, performance is generally good for most use-cases.
- **Native Modules**: If we need to access platform-specific APIs or want performance enhancements, we can write native modules.

**Cons:**
- **Not Truly Native**: Some advanced features or deep integrations may need native code, causing the app to lose the "write once, run everywhere" advantage.
- **Size**: React Native apps can be larger in file size compared to native apps.

**Libraries that might be useful**
- **Speech Recognition**: React Native Voice, hook with OS speech recognition services. since OS model not customizable, it may not help us.
- **Speech Synthesis**: react-native-tts, provide call to system for text-to-speech.


### 2. Flutter

**Pros:**
- **Cross-Platform**: Like React Native, we write once and can run on both iOS and Android.
- **UI Widgets**: Flutter is known for its widget-based approach, allowing for beautiful, customized UI.
- **Performance**: Flutter compiles to native ARM code and has a consistent behavior across platforms.
- **Growing Ecosystem**: The community is rapidly growing, and so are the libraries and plugins.

**Cons:**
- **Younger Framework**: While growing, it's not as mature as React Native or native development, which may mean less community support for niche issues.
- **Integration with Native**: While possible, integrating Flutter with native code can be a bit more cumbersome than React Native.

**Libraries that might be useful**
- **Speech Recognition**: speech_to_text, similar to react native voice.
- **Speech Synthesis**: flutter_tts, provide call to system for text-to-speech.


### 3. Native (Swift for iOS, Kotlin/Java for Android)

**Pros:**
- **Performance**: Native apps generally provide the best performance since they're optimized for their specific platforms.
- **Deep Integration**: Full access to all platform-specific APIs without any bridging or extra layers.
- **Mature Ecosystem**: Both iOS (Swift/Objective-C) and Android (Kotlin/Java) have been around for a while, so there's a robust set of tools, libraries, and community support.

**Cons:**
- **Development Time**: We have to maintain two separate code bases. This means potentially longer development and maintenance cycles.
- **Skillset**: Requires expertise in two separate tech stacks.

**Libraries that might be useful**
- **Speech Recognition**: Speech Recognition model for swift
- **Speech Synthesis**: AVSpeechSynthesizer
- **Machine Learning / Deep Learning Support**: core ML, tensorflow lite and pytorch mobile.

CoreML provide methods for on-device model personalization:
https://developer.apple.com/documentation/coreml/model_customization

tensorflow Lite on device training:
https://www.tensorflow.org/lite/examples/on_device_training/overview

pytorch mobile:
https://pytorch.org/mobile/home/

**Overall Recommendation**
1. Use react-native for majority of frontend due to availability of developers (TypeScript). Native code integration will be required if on device model fine-tuning is necessary.
2. Native iOS app from start, may avoid some integration issues, but may be slow to pick up because we don't know swift. (Better quality but expensive)