# Model Review Sheet(VLLM, SLLM)
https://docs.google.com/spreadsheets/d/11ZsDS6i9J14WxieWfXjsVZZXJG0yx1mdpKnJpD3MfyQ/edit#gid=0



# AudioFlamingo


# VoiceBox and AudioBox
VoiceBox: VoiceBox is an AI model that can perform speech generation tasks like editing, sampling, and stylizing. Voicebox original paper can be found [here](https://arxiv.org/abs/2306.15687). 

AudioBox: Audiobox is built on top of the Voicebox framework, but it can generate a larger variety of sounds, including speech in various environments and styles, non-speech sound effects, and soundscapes. Audiobox paper: [link](https://scontent.fyyc3-1.fna.fbcdn.net/v/t39.2365-6/409888290_7034043649985312_3955071562101333219_n.pdf?_nc_cat=106&ccb=1-7&_nc_sid=3c67a6&_nc_ohc=4UdcJcwSXIYAX813zTc&_nc_ht=scontent.fyyc3-1.fna&oh=00_AfCIUIdgC-82nCQFI3j4YiTIjN2L7YUlZVSn6cU7vcAoUg&oe=6581BAD4)
There is no code and paper for Audiobox.

## Qwen Audio and Qwen Audio Chat

Qwen-Audio: Qwen-Audio is a multimodal version of the large-scale model, accepts various audios (human voice, natural sound, music and songs) and text as input, and outputs text.

Qwen-Audio-Chat: Based on Qwen-Audio, it which allows for various audio and text inputs, supports multi-turn dialogue, and supports various audio-centric scenarios. Through instruction fine-tuning

## Flash Attention
FlashAttention is an attention algorithm used to reduce memory bottlenecks and scale transformer-based models more efficiently, enabling faster training and inference. FlashAttention can help Qwen-Audio scale up efficiently.

FlashAttention hugging face can be find in: https://huggingface.co/docs/text-generation-inference/conceptual/flash_attention
FlashAttention can be found in: https://arxiv.org/abs/2205.14135

## Qwen Demo
Qwen official demo can be found here. https://qwen-audio.github.io/Qwen-Audio/. 
Qwen-Audio and Qwen-audio-chat inference: https://colab.research.google.com/drive/1bNJAB7whJLqnBgO3uSkWc3bopRPWqCZm#scrollTo=7M21nljWP8EN
run web Demo:
pip install -r requirements_web_demo.txt
python web_demo_audio.py



## Qwen Architecture


Audio Encoder: The model uses a single encoder design to handle various audio types, with shared representation learning. The audio encoder’s initialization with Whisper-large-v2's weights provides a good pre-training starting point for expanding the audio capabilities. Preprocessing: The audio encoder transforms raw audio waveforms into a structured 80-channel mel-spectrogram using a window size of 25ms and a hop size of 10ms.
Large Language Model (QwenLM): At the heart of Qwen-Audio lies the Qwen-7B model, a 32-layer Transformer decoder with 7.7 billion parameters. The transformer structure of Qwen-7B serves as the backbone for text sequence processing, integrating with the audio encoder.






# Reference

https://github.com/QwenLM/Qwen-Audio
https://medium.com/@profitfromai/alibaba-researchers-introduce-qwen-audio-series-a-set-of-large-scale-audio-language-models-with-d7f571fa2a7e


## large language models (LLMs) with visual information: 
LLaVA: Large Language and Vision Assistant: uses visual instruction tuning to adapt a pre-trained LLM to multimodal tasks. It can handle natural language instructions and generate text and images based on the input image and text.
Large Language and Multimodal Adapter. A model that uses adapter modules to inject visual information into a pre-trained LLM. It can perform multimodal tasks such as image captioning, visual question answering, and image-text retrieval
mPLUG-Owl: It consists of a foundation LLM, a visual knowledge module, and a visual abstractor module. It can support multiple modalities and diverse unimodal and multimodal tasks