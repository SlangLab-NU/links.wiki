# Intro to Cluster

- Get Access: https://rc-docs.northeastern.edu/en/latest/classroom/class_use.html#how-do-i-get-my-class-access-to-the-cluster

- Documentation: https://rc-docs.northeastern.edu/en/latest/ 

- Start a Session: https://rc-docs.northeastern.edu/en/latest/welcome/services/training.html

- GPUs: https://rc-docs.northeastern.edu/en/latest/gpus/gpuoverview.html

- Start a VSCode Session: https://github.com/SlangLab-NU/links/wiki/Cluster:-Running--and-Debugging-withVSCode

# Introduction to ML

- Introduction to LLM: https://developers.google.com/machine-learning/resources/intro-llms

- Introduction to Multimodal: https://huyenchip.com/2023/10/10/multimodal.html


# Text Based Error Correction:

- Introuction to ML: https://d2l.ai/chapter_introduction/index.html

- Introduction to LLM: https://developers.google.com/machine-learning/resources/intro-llms

- Introduction to Multimodal: https://huyenchip.com/2023/10/10/multimodal.html

- Efficient Fine-Tuning with LoRA: https://www.google.com/search?q=Lora+finetuning




# Hypo2Trans
- Hypo2Trans Paper: https://arxiv.org/pdf/2309.15701

- Hypo2Trans Dataset: https://huggingface.co/datasets/PeacefulData/HyPoradise-v0, https://huggingface.co/datasets/PeacefulData/HyPoradise-v1-GigaSpeech

- Hypo2Trans Code: https://github.com/Hypotheses-Paradise/Hypo2Trans

- Dataset Generation on Custom Dataset: https://github.com/Hypotheses-Paradise/Hypo2Trans/tree/main/generate_data

- After data generation run: https://github.com/Hypotheses-Paradise/Hypo2Trans/tree/main/H2T-LoRA to get inference result

# Prompt Optimization
- Large Language Model (LLMs) performance is sensitive to even the slightest changes in prompts. To this end, automatic prompt optimization libraries such as TextGrad and DSPy, aim to remove tedious prompt engineering from humans. In both libraries, LLMs iteratively adjust
their prompts to achieve better performance using human-defined evaluation metric, along with a small training and validation dataset.

- For our project, we hope to examine whether prompt optimizers such as DSPy/TextGrad/Evoprompt can improve LLM performance on ASR N Best list error correction.

- - Chatgpt API is needed (I think)

## EvoPrompt 
- https://github.com/beeevita/EvoPrompt

## Dspy 
- https://github.com/stanfordnlp/dspy
- Dspy tutorial: https://dspy-docs.vercel.app/docs/category/tutorials

## TextGrad

- https://github.com/zou-group/textgrad
- TextGrad paper: https://arxiv.org/pdf/2406.07496
- Code: prompt optimization tutorial: https://colab.research.google.com/github/zou-group/TextGrad/blob/main/examples/notebooks/Tutorial-Prompt-Optimization.ipynb

- make changes to the library so that it can support our particular datasets, you will need to make the following changes:
  - Go to the TextGrad folder and you will need to make an instance of your dataset like they did for the other dataset
    ![image](https://github.com/user-attachments/assets/2a99b15a-426d-4c68-a8f7-a667d9566971)
  - Write the logic for the evaluation metric, loading in the train, validation, and test sets, the __getitem__ function, and the get_task_description (this is for changing the system prompt of the inference LLM).
  - You will also need to update the system prompt directions for the LLM optimizer. Inside textgrad/tasks/__init__.py, add your dataset to the AVAILABLE_DATASETS list and also import your class to the load_task() function.
  - Lastly, run the same prompt optimization code as provided in the tutorial with your task instance loaded. You can tweak the hyperparameters as you see fit, but we are hoping for a 3-4% increase from the original prompt. Please save the original prompt, along with the prompts after each training set.

  - You should run evaluations for each dataset using 4 different LLMs mentioned below. For each of these cases, you should run use GPT-4 as the feedback/optimizer: Llama, phi


## Trace
https://github.com/microsoft/Trace

---
Below are optional
 
# Whispering Llama (Optional)
- N Best List is used for LLM correction

- Exploration of Phoneme information of Input audio and its effect of error correction

- https://github.com/Srijith-rkr/Whispering-LLaMA

![image](https://github.com/user-attachments/assets/c4ed8971-0f9b-4c9d-9c3f-7497145eb805)

# SLAM-LLM (Optional)
- Speech, Language, Audio, Music Processing with Large Language Model

- SLAM-LLM Code: https://github.com/X-LANCE/SLAM-LLM

- MooER-LLM: https://github.com/MooreThreads/MooER
