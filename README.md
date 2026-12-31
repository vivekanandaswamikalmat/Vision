# Vision

An Android voice assistant that helps blind and visually impaired people use the main features of their phone. Written in Kotlin.

- **Messages:** reads new messages aloud, and sends messages you dictate
- **Phone:** calls a number you type or say
- **Time and battery:** tells you the time, date and battery level
- **Camera:** recognises Indian banknotes and says what they are worth

## Banknote recognition

The model is a convolutional neural network trained with TensorFlow and Keras on about 2,000 photos of Indian banknotes. It tells apart 10 classes, from 10 to 2,000 rupees, including old and new designs. It was converted to TensorFlow Lite, so it runs on the phone.

- [Training notebook](SGPCurrencyDetection.ipynb)
- [App code](app/src/main/java/com/example/vision)

## Try it

Open the project in Android Studio, or install `app-debug.apk` on a phone with Android 5.0 or later.
