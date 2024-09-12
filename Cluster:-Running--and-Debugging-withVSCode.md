# Why Running VSCode on Research Computing Cluster
- Compared to Jupyterlab notebook on Cluster used for jupyter notebook and explornary analysis, VSCode Application provides better interface for Python Script, which can used for debugging and useful for machine learning open source project such as VaLLE.

# How to Start
- Open to https://ood.discovery.neu.edu/pun/sys/dashboard. Click `My Interactive Sessions` on top panel.
![image](https://github.com/user-attachments/assets/c4b41c86-d95b-4d55-b3d5-6d1664933284)

- In the server panel on bottom left, choose VSCode Server
![image](https://github.com/user-attachments/assets/78c62141-e73d-46d7-bcdb-9f4179d168e1)

- In the opened session, select vscode 1.80.2(newest version might have GPU error sometimes can't detection GPU). Enter a random password, e.g. 1. Choose GPU partition if needed, choose a working GPU (e.g. v100-sxm2).
An example setup in below.
![image](https://github.com/user-attachments/assets/09827f0c-c485-40b5-8680-2e2d9bec979a)

- Wait for the session to start, enter the password you entered.

# Download the VSCode Plugin
- VSCode is a powerful IDE, different plugins can be installed to work with Python Script. Click the extension panel inside VSCode and install the extensions.The recommended Plugins are below.
![image](https://github.com/user-attachments/assets/99af4b63-d05a-4831-9c42-577949bc298a)


# Start the Debug the Source Code
- In this example, we use SLAM-LLM as an code example for Debugging https://github.com/X-LANCE/SLAM-LLM.

- Create a bash script for Debugging
