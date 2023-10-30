Running GPU jobs - srun example
---
1. Understand which GPU nodes are available.
`sinfo -p gpu --Format=nodes,cpus,memory,features,statecompact,nodelist,gres`
2. You might notice something like this in the output:
`2                   28                  187000              ib,cascadelake,prod idle                d[1005,1025]        gpu:t4:4(S:0-1)`
This shows that a node with a t4 GPU is available. GPUs and their available on-board memory is listed [here](https://rc-docs.northeastern.edu/en/1.2.0/using-discovery/workingwithgpu.html). In this case we are interested in a `t4` node which has 15GB of on-board GPU memory.
3. You can do an srun to get a particular in an interactive session. You might need to experiment with the amount of memory and cpu's needed.
`srun --partition=gpu --nodes=1 --gres=gpu:t4:1 --time=08:00:00 --pty /bin/bash`. Resources for this were immediately made available with a session active for 8 hours.

Running batch jobs using sbatch
---
1. To use `sbatch` a small modification is required to the bash script. A small section needs to be added on top of the script.
```
#SBATCH --nodes=1                                                                                 
#SBATCH --time=08:00:00                                                                           
#SBATCH --job-name=run_prepare                                                                    
#SBATCH --partition=gpu                                                                           
#SBATCH --gres=gpu:k80:1                                                                          
#SBATCH --output=myrun-prepare.out                                                                
#SBATCH --error=myrun-prepare.err
```
These are SBATCH command line arguments, similar to the ones we specified using `srun`
This requests k80 GPU node for 8 hours with a job name `run_prepare`. It will output any logs or errors to the files specified by the `--output` and `--error` switches.
2. You can submit the job using `sbatch prepare.sh`
3. You can monitor the status of your job using `squeue -u <username>`

