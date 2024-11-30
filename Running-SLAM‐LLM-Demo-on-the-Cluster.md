
To start the session and run the SLAM-LLM script with the given configuration, follow these steps:

- Navigate to the project folder:

`cd /work/van-speech-nlp/jindaznb/jslpnb/mllm_experiments/slam-llm`

(To ensure we avoid conflicting changes, please consider making a copy of the repository or cloning it from the Github source:
[SLAM-LLM GitHub Repository](https://github.com/SlangLab-NU/SLAM-LLM/) and change the path variables accordingly.)

- Go to the scripts folder for ASR:

`cd examples/asr_librispeech/scripts/`


- Run the SLAM-LLM script by executing the `slam_run.sh` script with the appropriate flags, an example as below. (e.g. For training, set `--task` as `train`, for inference, set `--task` as `test`)

Run `./slam_run.sh` in a cluster GPU environment or `sbatch slam_run.sh`

![image](https://github.com/user-attachments/assets/8e534407-77b7-429b-80e4-db89d4f55eb3)

(There is no extra steps required, as the script will automatically load the environment)

---


- To change LLM and speech encoder model configurations, see details in `slam_run.sh`
```
Options:
  -t, --task                Specify the task flag (e.g., 'train', 'test', 'all').
  -d, --prompt_flag         Prompt Flag.
  -c, --config_file         Path to the configuration file.
  -e, --num_epochs          Number of epochs to train.
  -b, --batch_size_training Training batch size.
  -f, --data_folder         Path to the data folder.
  -p, --use_peft            Use PEFT flag (true/false).
      --debug_flag          Debug flag (true/false). -- for testing purpose
      --test_small          Enable testing with a smaller subset of data.
  -s, --seed                Set the random seed.
  -l, --llm_name            Specify the language model to use.
      --freeze_encoder      Freeze the encoder (true/false). Default is true.
      --eval_ckpt           Set evaluation checkpoint ('last' or 'best'). Default is 'last'.
      --help                Display this help message and exit. 
```


- To change LLM and speech encoder model config, visit `/examples/asr_librispeech/scripts/model_config` folder, where we set different encoder, decoder paths
    - where we can set up single speech encoder (e.g. w2p-mono.sh), or dual encoders setup with phoneme encoder (e.g. w2p-wavlm-dual.sh)


- To change LLM generation configuration:, visit `llm_config` folders, where we set `model.generate` to control LLM output inside `test_config.json`

- Inside `/slam-llm/data` is where dataset of SLAM-LLM located, to generate new dataset, follow the format described in https://github.com/X-LANCE/SLAM-LLM/blob/main/examples/asr_librispeech/README.md