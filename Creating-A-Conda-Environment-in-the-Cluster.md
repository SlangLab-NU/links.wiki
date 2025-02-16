# Referenced Links
For accessing the windows and mac startup for MobaXterm
* https://rc-docs.northeastern.edu/en/latest/first_steps/connect_windows.html

At the 28:20 mark of the training video, they briefly go over creating a conda environment 
* https://rc.northeastern.edu/support/training/

# Creating a Conda Environment on the NEU Discovery Cluster

To create a conda environment, launch MobaXterm and SSH into the NEU cluster. Accessing the cluster for Mac and Windows can be done through following these steps:
* https://rc-docs.northeastern.edu/en/latest/first_steps/connect_windows.html

Once on the discovery cluster you will be in your default home directory. There are many space limitations when working in this directory, so our work will be conducted in the ```/work/van-speech-nlp``` directory. To access this from your home directory, simply enter ```cd /work/van-speech-nlp```. 

From here we can ensure the proper modules are installed in this directory. To install anaconda, enter ```module load anaconda3/3.7```. To verify the module is in your current directory you can type ```module list``` to display all loaded modules.

Lastly, to create the conda environment enter the command ```conda create python=<specified version> anaconda --prefix /path/to/directory/<env name> -y``` To run modules such as ```transformers``` or ```pytorch``` you will need python version 3.8 or above. 

## TBD
I am unsure if through the cluster there are packages that will be installed automatically, or are dictated by a requirements.txt folder in the directory. Once the command ```conda create python=<specified version> anaconda --prefix /path/to/directory/<env name>``` is run, you will be able to see the list of packages that will be installed in the environment. 

# Accessing Your Environment On Open OnDemand

To access Open OnDemand enter http://ood.discovery.neu.edu/ in your web browser. The documentation for Open OnDemand can also be accessed here: https://rc-docs.northeastern.edu/en/latest/first_steps/connect_ood.html

Up to this point, our work has been conducted using Jupyter Notebooks. To access the notebook select the Interactive Apps tab on the top menu and select Jupyter Notebook. From here you will be directed to a page where you can select a variety of CPU and GPU options to run your notebook. The documentation for these options can be found here: https://rc-docs.northeastern.edu/en/latest/hardware/partitions.html. **NOTE** Some methods and libraries are not compatible with certain GPUs. If you run the _any_ option for the GPU partition, you may be given whatever GPU is available first and may not be compatible. So far K80 has been the best option for running our scripts. 

To access the created conda environment, be sure to have the path to the conda environment as listed below. The ```/bin``` directory **MUST** be included

![image](https://github.com/SlangLab-NU/links/assets/105329387/73cecebb-949b-438a-9344-13d4dd3ddf45)

