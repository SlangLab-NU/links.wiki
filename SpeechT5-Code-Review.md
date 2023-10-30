# SpeechT5 

## Prerequisites

### Step 1: Prerequisites
Git submodule update: Navigate to the directory where you have the SpeechT5 code and run the following commands to initialize the Fairseq submodule:

```bash
git submodule update --init SpeechT5/fairseq
```

```bash

cd SpeechT5/
Install required Python packages:
```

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


## Inference Entry point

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

CHECKPOINT_PATH: Path to the loaded model checkpoint.
DATA_ROOT: Root directory where your inference data is stored.
SUBSET: The specific data subset you want to perform inference on.
BPE_TOKENIZER: The tokenizer used for preprocessing input.
LABEL_DIR: The directory containing labels or transcriptions for the inference data.
USER_DIR: User-defined directory for custom code or extensions (if any).
BEAM: Beam width for beam search decoding.
MAX_TOKENS: Maximum number of tokens in the generated output.
CTC_WEIGHT: Weight for the CTC (Connectionist Temporal Classification) component.
LM_WEIGHT: Weight for the language model component.
LM_PATH: Path to the language model if used.