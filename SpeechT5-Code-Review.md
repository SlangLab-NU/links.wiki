# SpeechT5 Reviews for ASR Inference

## Prerequisites

### Step 1: Prerequisites
Git submodule update: Navigate to the directory where you have the SpeechT5 code and run the following commands to initialize the Fairseq submodule:

```bash
git submodule update --init SpeechT5/fairseq
```

```bash
cd SpeechT5/
```

Install required Python packages:
```bash
pip install --editable fairseq/
pip install espnet
```


### Download Pretrained Model
Pretrained Model can be accessed at https://github.com/microsoft/SpeechT5/tree/main/SpeechT5, under section `Pre-Trained Models`.


### Load Pretrained Model

Load a pre-trained SpeechT5 model checkpoint using the provided code:
```python
import torch
from speecht5.tasks.speecht5 import SpeechT5Task
from speecht5.models.speecht5 import T5TransformerModel

checkpoint = torch.load('/path/to/speecht5_checkpoint')

checkpoint['cfg']['task'].t5_task = 'pretrain'
checkpoint['cfg']['task'].hubert_label_dir = "/path/to/hubert_label"
checkpoint['cfg']['task'].data = "/path/to/tsv_file"

task = SpeechT5Task.setup_task(checkpoint['cfg']['task'])
model = T5TransformerModel.build_model(checkpoint['cfg']['model'], task)
model.load_state_dict(checkpoint['model'])
```


## Inference 

### Inference for S2T

Below are code for ASR inference entry point.

```bash
CHECKPOINT_PATH=
DATA_ROOT=
SUBSET=
BPE_TOKENIZER=
LABEL_DIR=
USER_DIR=
BEAM=
MAX_TOKENS=
CTC_WEIGHT=
LM_WEIGHT=
LM_PATH=

fairseq-generate ${DATA_ROOT} \
  --gen-subset ${SUBSET} \
  --bpe-tokenizer ${BPE_TOKENIZER} \
  --user-dir ${USER_DIR} \
  --task speecht5 \
  --t5-task s2t \
  --path ${CHECKPOINT_PATH} \
  --hubert-label-dir ${LABEL_DIR} \
  --ctc-weight ${CTC_WEIGHT} \
  --lm-weight ${LM_WEIGHT} \
  --lm-path ${LM_PATH} \
  --max-tokens ${MAX_TOKENS} \
  --beam ${BEAM} \
  --scoring wer \
  --max-len-a 0 \
  --max-len-b 620 \
  --sample-rate 16000
```

- fairseq is used for model training and inference, it takes a pre-trained model and uses it to generate predictions for a given input.

- DATA_ROOT: This is where input data for speech recognition is located.

- in `/task/speechT5.py`,`task speecht5`, `t5-task s2t`: s2t task is called 

![image](https://github.com/SlangLab-NU/links/assets/70824612/a5dc1a5d-ccf3-49c7-8e24-2cb860c6cb1d)

- in `/task/speechT5.py`, Line 344-364 uses the TextToSpeechDataset class to create datasets based on the provided manifest files, which contain information about the text and labels. Text is tokenized using the Byte-Pair Encoding (BPE) tokenizer.

![image](https://github.com/SlangLab-NU/links/assets/70824612/cba86515-abc6-4e13-997a-9c85fd012a77)

- in `/task/speechT5.py`, Line 648-654 `inference_t2s`: defines entry point for inference task, this function takes a list of models and an input sample, extracts source tokens and speaker embeddings from the sample, and performs inference using the first model in the list.

```bash
  --path ${CHECKPOINT_PATH} \
  --hubert-label-dir ${LABEL_DIR} \
  --ctc-weight ${CTC_WEIGHT} \
  --lm-weight ${LM_WEIGHT} \
  --lm-path ${LM_PATH} \
  --max-tokens ${MAX_TOKENS} \
  --beam ${BEAM} \
  --scoring wer \
  --max-len-a 0 \
  --max-len-b 620 \
  --sample-rate 16000
```

- these lines uses a pretrained model checkpoint, label data, CTC loss weight, language model weight, language model file, and a maximum token limit, beam search, scoring metric (WER), and parameters for controlling sequence length and audio sample rate for S2T task.


## Model for S2T(Automatic Speech Recognition)

### Loss

- Model Loss is set in `criterion/speechT5criterions` line 136-215. It calculates and logs various metrics related to the model's performance, including loss, accuracy, and error rates.
![image](https://github.com/SlangLab-NU/links/assets/70824612/0a1fba68-baa2-4772-a9ca-d98c9f88c55c)

- In `speech_to_text_loss.py` defines and implements the loss function for training and evaluating a Speech-to-Text model

### speech_encoder_prenet

- For SpeechT5, just like in wav2vec 2.0, the speech-encoder pre-net is a part of the model that takes the raw audio as input. Its main job is to process and downsample raw audio. This downsampling results in a sequence of information representing the speech utterance, which can be thought of as a set of features (h1, h2, etc.) that capture the important characteristics of the spoken words.


### transformer_layer
- The TransformerSentenceEncoderLayer is an implementation of a transformer encoder layer used in pre-trained models. It includes multi-head self-attention and feedforward neural network (FFN) layers. The TransformerDecoderLayer is a decoder layer block used in the model, which also includes multi-head self-attention and FFN layers.


### text_decoder_prenet
- It defines a TextDecoderPrenet class, it transforms a token index into an embedding vector. 

- In line 84-124, the forward method is used to process input text tokens by embedding them, adding positional encodings, and applying optional noise and normalization. 


### text_decoder_postnet

- The post-net transforms the hidden state into the probability distribution of tokens, normalized by the softmax function.

- In line 40-46, this transformation is performed by the output_layer function, which include an adaptive softmax layer. The class also roject the hidden states back to the size of the vocabulary and can handle scenarios where input and output embeddings are shared or when an adaptive softmax is used.



## Reference

https://github.com/microsoft/SpeechT5/tree/main/SpeechT5

https://github.com/facebookresearch/fairseq
