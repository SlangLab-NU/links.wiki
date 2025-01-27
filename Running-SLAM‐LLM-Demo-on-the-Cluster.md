
To start the session and run the SLAM-LLM script with the given configuration, follow these steps:

- Navigate to the Script folder:

`cd /work/van-speech-nlp/jindaznb/jslpnb/mllm_experiments/slam-llm/examples/asr_librispeech/scripts/`

(To ensure we avoid conflicting changes, please consider making a copy of the repository or cloning it from the Github source:
[SLAM-LLM GitHub Repository](https://github.com/SlangLab-NU/SLAM-LLM/) and change the path variables accordingly.)


- Run the SLAM-LLM script by executing the a shell script, (e.g. `./1_test_cross_domain.sh`)



---


- To change LLM and speech encoder model configurations, see details in `slam_run.sh`

- Available Options:
```
-t, --task
Specify the task flag (e.g., 'train', 'eval', 'all').

-c, --encoder_config
Path to the configuration file for the encoder.

-e, --num_epochs
Number of epochs to train.

-b, --batch_size_training
Training batch size.

-f, --train_data_folder
Path to the training data folder.

--test_data_folder
Path to the test data folder (optional). Defaults to the same as the training data folder.

-p, --use_peft
Flag to use PEFT (true/false).

--debug
Enable debugging mode (true/false).

--test_run
Enable testing with a smaller subset of data.

-s, --seed
Set the random seed for reproducibility.

-l, --llm_name
Specify the language model to use.

--freeze_encoder
Freeze the encoder (true/false). Default is true.

--eval_ckpt
Set evaluation checkpoint ('last' or 'best'). Default is 'last'.

--encoder_projector
Specify the encoder projector to use. Available options:

'linear' - Use a linear projector.
'cov1d-linear' - Use a 1D convolutional linear projector.
'q-former' - Use a QFormer-based projector.
'dual_linear' - Use a dual linear concatenation projector.
Default: 'linear'.
--encoder_projector_ds_rate
Set the encoder projector down-sampling rate (default is 5).

--save_embedding
Save embeddings during inference (true/false). Default is false.

--projector_transfer_learning
Use projector transfer learning (true/false). Default is false.

--transfer_data_folder
Specify the folder for transfer data (optional).
```

- To change LLM generation parameter configuration:, visit `llm_config` folders, where we set `model.generate` to control LLM output inside `test_config.json`

- Inside `/slam-llm/data` is where dataset of SLAM-LLM located, to generate new dataset, follow the format described in https://github.com/X-LANCE/SLAM-LLM/blob/main/examples/asr_librispeech/README.md