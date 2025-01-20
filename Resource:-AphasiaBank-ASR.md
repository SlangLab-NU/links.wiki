# Intro to Cluster

- Get Access: https://rc-docs.northeastern.edu/en/latest/classroom/class_use.html#how-do-i-get-my-class-access-to-the-cluster

- Documentation: https://rc-docs.northeastern.edu/en/latest/ 

- Start a Session: https://rc-docs.northeastern.edu/en/latest/welcome/services/training.html

- GPUs: https://rc-docs.northeastern.edu/en/latest/gpus/gpuoverview.html

- Start a VSCode Session: https://github.com/SlangLab-NU/links/wiki/Cluster:-Running--and-Debugging-withVSCode


# Download Dataset to Cluster

- Open XFCE session at Cluster: https://ood.discovery.neu.edu/pun/sys/dashboard/batch_connect/sessions 

- Open Firefox inside XFCE Session

- Inside Firefox in XFCE Session, Go to  https://aphasia.talkbank.org/access/

- Login to Aphasiabank credentials as required

- Install Simple Mass downloader plugin in Firefox

https://addons.mozilla.org/en-CA/firefox/addon/simple-mass-downloader/

- Change the firefox download setting to the folder you want to locate (home directory have quota limiation, use /scratch or /work if you have access), make sure to preserve the folder structure of dataset

![image](https://github.com/user-attachments/assets/f4d4e816-1744-45ed-8b68-6794e810a961)


- To download Media, Click Load Page Links, wait for all files to be rendered, sort by mp4 and click download all

![image](https://github.com/user-attachments/assets/0fe8ad37-bfdb-4325-b13a-f88073d38192)

# Finetune Whisper

- https://huggingface.co/blog/fine-tune-whisper finetune whisper on custom dataset


# Data Preprocess
- https://github.com/Liting-Zhou/Aphasic_speech_recognition

- Before its processed, the files is mp4 and cht file, after its wav and csv.


