# Slides

https://docs.google.com/presentation/d/1BXmb01__GyMCAK163QIbhxWWTb6oNPGPQR6Ai_BrfL4/edit?slide=id.p#slide=id.p


# Intro to Research Cluster

Documentation: https://rc-docs.northeastern.edu/en/latest/ 

Start a Session: https://rc-docs.northeastern.edu/en/latest/welcome/services/training.html

GPUs: https://rc-docs.northeastern.edu/en/latest/gpus/gpuoverview.html

# Why Running VSCode on Research Computing Cluster
Using VSCode on a research computing cluster offers a superior interface for working with Python scripts compared to JupyterLab notebooks, especially for tasks beyond exploratory analysis. VSCode excels in debugging and is well-suited for working on complex machine learning projects like Speech T5 and VaLLE.

VSCode is run on the cluster via Singularity. In the VSCode terminal, you can type bash to exit the Singularity environment and return to the bash terminal. Keep in mind that the code executed in the VSCode terminal might not behave identically in the cluster environment due to differences in virtual environments. If you encounter issues related to the environment, don’t hesitate to contact the research cluster support staff.

Note: One known drawback is that you’ll need to manually reopen files each time you start VSCode.

# Start a VSCode Session
- Open to https://ood.discovery.neu.edu/pun/sys/dashboard. 
- Click `My Interactive Sessions` on top panel.

![image](https://github.com/user-attachments/assets/c4b41c86-d95b-4d55-b3d5-6d1664933284)

- In the server panel on bottom left, choose VSCode Server

![image](https://github.com/user-attachments/assets/78c62141-e73d-46d7-bcdb-9f4179d168e1)

- In the opened session, select vscode 1.80.2(newest version might have GPU error sometimes can't detect GPU). Enter a random password, e.g. 1. Choose GPU partition if needed, choose a working GPU (e.g. t4) with 16GB VRAM.
An example setup in below.

![image](https://github.com/user-attachments/assets/985ba014-e839-4896-b722-acbf0d71abcc)


- Wait for the session to start, enter the password you entered.

# Download VSCode Plugin
- VSCode is a powerful IDE, different plugins can be installed to work with Python Script. Click the extension panel inside VSCode and install the extensions.The recommended plugins are below. Python and Python Debugger are needed for setup a VSCode Debugger.

![image](https://github.com/user-attachments/assets/9fff9a7a-9df7-4511-a959-0d83e30829b6)



# Debugging with Debugpy
- In this example, we use SLAM-LLM as an code example for Debugging https://github.com/X-LANCE/SLAM-LLM.

- Create a bash script for Debugging, Using bash script e.g. test.sh to pass in argument for your project, and activate your conda environment/virtual environment on Cluster if needed. An example bash script for debugging finetune_asr.py
```
source activate /work/van-speech-nlp/jindaznb/slamenv/

python -m debugpy --listen 5678 --wait-for-client finetune_asr.py \
    --config-path "conf" \
    --config-name "prompt.yaml" 
```

- Notice that python -m debugpy --listen 5678 --wait-for-client $code_dir/finetune_asr.py is using Debugpy python module
- Add a breakpoint in your source code, where you want to jump into that line of code
- on VSCode commandline, run  
`chomod +x test.sh`

`./test.sh`
- Then VSCode will listen at PORT 5678, our next step is to attach a debugger to PORT 5678


# Attach a Debugger to the PORT
- Once you have the breakpoint and run the debugging script, Click the Run or Debug on top right corner
![image](https://github.com/user-attachments/assets/31cd432b-1b79-4e9f-9e69-d9d080db282a)

- Choose Python Debugger: Debug with launch.json
- Click add configuration
- In the launch.json file, paste the following code into launch.json. (If you need to go into third party code, replace "justMyCode": false)

```
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "debugpy: Python: Attach 5678",
      "type": "debugpy",
      "request": "attach",
      "connect": {
          "host": "localhost",
          "port": 5678
      },
      "justMyCode": true
    }
  ],
  
}
``` 

- save the configuration file
- Choose Python Debugger: Debug with launch.json, then choose debugpy: Python: Attach 5678
- A debugger will be attached to your current running code

![image](https://github.com/user-attachments/assets/da94398f-5386-4e40-aa6c-819cbd7c2892)


# Difference between Discovery and Explorer
- Discovery can use multiple GPUs, Explorer only have H200 for larger tasks (seometimes hard to get)
- on discovery /work/van-speech-nlp is used, on explorer its /projects/van-speech-nlp



# Use VSCode to remote SSH into Cluster

- Guide: https://code.visualstudio.com/docs/remote/ssh-tutorial

- Required Plugin: Remote SSH VSCode

- Enter your ssh command, e.g. ssh USER_NAME@login.discovery.neu.edu

- Once logged in, choose the folder location you want to open: e.g. /work/van-speech-nlp/

- You will be on login node, to  request a compute node
`
srun --partition=short --nodes 1 --ntasks 10 --cpus-per-task 2 --pty --mem=40G --time=24:00:00 /bin/bash
`