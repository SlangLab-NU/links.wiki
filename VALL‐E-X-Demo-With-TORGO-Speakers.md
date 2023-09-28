# VALL-E X Demo With TORGO Speakers

This demo was taken from the following repo: https://github.com/Plachtaa/VALL-E-X/tree/master

Link for the voice conversion app in spaces: https://huggingface.co/spaces/Plachta/VALL-E-X

This demo was conducted as a means of testing voice conversion tools on impaired speech. Microsoft's VALL-E is a language modelling approach for text-to-speech synthesis (TTS). VALL-E is a trained neural codec language model, which uses discrete codes derived from a neural audio codec model and regards TTS as a conditional language modeling task over a continuous signal regression. VALL-E-X is a cross-lingual neural codec language model. This model is an extension of VALL-E, but trained on a multilingual conditional codec language model to predict the acoustic token sequences of the target language speech by using both the source language speech and the target language text as prompts.  

One of the main benefits of this model and why we conducted this demo is that VALL-E X able to complete voice conversion tasks with only 3 seconds of audio from a speaker whilst maintaining the speaker's identity. 

For our demo we utilized moderate/severe to moderate impaired speakers from the TORGO dataset. The results show some promise in terms of capturing the speaker's voice qualities, emotion, tone, etc. However, there are still shortcomings with legibility in the phrases we get the model to produce. For example, with the F01 speaker we asked the model to return the phrase "Hello. What can I do for you today?" The word 'hello' is not uttered at all, but the rest of the phrase is spoken fairly well. Speaker M05, who is listed as severe to moderate, phrase is almost entirely illegible other than a few words. Again, this model does well in terms of maintaining the speaker's voice qualities, but struggles with producing clear audio samples. 

Below are the audio samples produced for each of the four TORGO speakers. Each will be listed with the original audio and text of the phrase given, in addition to the VALL-E X voice conversion audio sample of the respective speaker and text we asked it to speak.

## Original Audio For Speaker F01 (Moderate)
### Phrase: Except in the winter when the ooze or snow or ice prevents

https://github.com/SlangLab-NU/links/assets/105329387/c20500a1-43fc-4252-95bc-7c3a45a26a1b

### If we provide only half of the original audio (Except in the winter), complete the original phrase
### Phrase: Except in the winter when the ooze or snow or ice prevents

**Original Source Utterance**

https://github.com/SlangLab-NU/links/assets/105329387/94ebd350-e3a7-46f3-9790-29cac24c7085

**VALL-E X Completing phrase**

https://github.com/SlangLab-NU/links/assets/105329387/b68f9f19-5384-4267-84ad-10f2ae865a75

### VALL-E X Audio For Speaker F01 saying a new phrase
### Phrase: Hello. What can I do for you today?

https://github.com/SlangLab-NU/links/assets/105329387/f73bf39c-8a41-460e-992f-5ed179deeb06

## Original Audio For Speaker M01 (Moderate)
### Phrase: Grandfather likes to be modern in his language

https://github.com/SlangLab-NU/links/assets/105329387/bc29d8f0-7d25-46fa-9600-54a24efe1ec5

## If we provide only half of the original audio (Grandfather likes to be), complete the original phrase
### Phrase: Except in the winter when the ooze or snow or ice prevents

**Original Source Utterance**

https://github.com/SlangLab-NU/links/assets/105329387/e7c86c8e-d3d3-4f7e-afae-bb4673f5cf33

**VALL-E X Completing phrase**

https://github.com/SlangLab-NU/links/assets/105329387/fa24b051-8cae-4330-8f0c-9825fd663932

## VALL-E X Audio For Speaker M01 Repeating the Original Phrase
### Phrase: Grandfather likes to be modern in his language

https://github.com/SlangLab-NU/links/assets/105329387/d3e33ae9-6912-49db-932c-7239ecd9a72a

### Phrase 2: Testing voice conversion. Is it working well?

https://github.com/SlangLab-NU/links/assets/105329387/b668ae7d-0d35-4609-8c69-bf9e509d193f

## Original Audio For Speaker M02 (Moderate)
### Phrase: Well he is nearly ninety-three years old

https://github.com/SlangLab-NU/links/assets/105329387/3b6431dc-b1c3-49c5-96db-b7bc66721086

## VALL-E X Audio For Speaker M02
### Phrase 2: Testing voice conversion. Is it working well?

https://github.com/SlangLab-NU/links/assets/105329387/0b566756-6c3a-4840-b69f-52086d545239

## Original Audio For Speaker M05 (Severe to Moderate)
### Phrase: She had your dark suit in greasy wash water all year

https://github.com/SlangLab-NU/links/assets/105329387/3da86a89-9b65-4fa5-b29b-f397a5e0cdd7

## VALL-E X Audio For Speaker M05
### Phrase 2: I am the fourth test voice for Microsoft's voice conversion

https://github.com/SlangLab-NU/links/assets/105329387/ddcf5593-6b10-4a58-b767-33330f997ddf


