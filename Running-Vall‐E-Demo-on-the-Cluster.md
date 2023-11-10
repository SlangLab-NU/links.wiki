1) Setup the srun 

```srun --constraint=ib --partition=gpu --nodes=1 --gres=gpu:t4:1 --time=08:00:00 --pty /bin/bash```

2) Load singularity version 3.5.3

```module load singularity/3.5.3```

3) Run the following singularity command to bind our vall-E script and our tokenized data folder from polaris to the container

```singularity run --nv --bind vallE/vall-e:/mnt --bind vallE/vall-e/egs/libritts/data/tokenized:/workspace/vall-e/egs/libritts/data/tokenized valle_container/valle.sif /bin/bash```

4) Once in singularity we can cd into the same libritts folder we would use normally on the cluster:

Singularity> ```cd vallE/vall-e/egs/libritts/```

5) Set the exp directory

Singularity> ```exp_dir=/mnl/egs/libritts```

Below is an image containing the proper inputs 

![image](https://github.com/SlangLab-NU/links/assets/105329387/2f05e4a4-d601-46b4-b253-f092b75a2cc4)
