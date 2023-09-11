# Running K-Nearest Neighbours Voice Conversion

The KNN-VC script is currently accessible on the Polaris server directory ```/home/data1/work/PSST_Training/KNN_voice_conversion.py```. This script is based off of the knn-vc repo found here: https://github.com/bshall/knn-vc

In it's current state, the script has been utilized to perform voice conversion tasks on the PSST dataset. The script operates by finding all utterances for a given phrase, uses one utterance as the source and then is trained with the remaining utterances from other speakers. To run, simply enter either the test, train or valid set and choose a phrase (lowercase) that exists within the set on the command line. **NOTE: To run the knn voice conversion script python 3.9 or higher is required**

```python KNN_voice_conversion.py test --utterance-phrase drive```

The audio files with then be saved to ```/home/data1/psst-data-out/KNN_VC_wav_files/```

Below are some examples of the output for the word 'drive'

Original:

https://github.com/SlangLab-NU/links/assets/105329387/3a167add-0604-4d64-ac89-5125524e0f66

After Conversion:

https://github.com/SlangLab-NU/links/assets/105329387/7fedf8b6-eedf-4ba8-b1c4-2d5a609a7877

Original (Less clear speaker):

https://github.com/SlangLab-NU/links/assets/105329387/2ae5b65c-d162-44e9-9958-369f436c9135

After Conversion:

https://github.com/SlangLab-NU/links/assets/105329387/1d640b2f-22cd-4c75-b0dd-3595e8dfd11a

