# Playtorch a react native library for machine learning:
https://playtorch.dev/docs/tutorials/get-started/
My thoughts: I could not get it to work on iOS. Project seems to be still under development but last release is 0.2.4 from last year. Will see if I can find any workarounds for that.
# Speech Recognition on iOS with pytorch mobile (Wav2Vec2):
https://github.com/pytorch/ios-demo-app/tree/master/SpeechRecognition
optimize_for_mobile call would create mobile optimized model in ptl format
My thoughts: React Native modules could be theoretically created in swift and have RN utilize the custom module.

# Speech Recognition on iOS with tensorflow lite (Wav2Vec2):
https://github.com/tensorflow/examples/tree/master/lite/examples/speech_commands/ios

``` python
import tensorflow as tf

# Load the Keras model
model = tf.keras.models.load_model('path_to_your_model.h5')

# Convert the model
converter = tf.lite.TFLiteConverter.from_keras_model(model)
tflite_model = converter.convert()

# Save the TFLite model to disk
with open('model.tflite', 'wb') as f:
    f.write(tflite_model)
```
Recommendation: 
Create custom module in native language with PyTorch mobile / tensorflow lite and expose them via an interface.