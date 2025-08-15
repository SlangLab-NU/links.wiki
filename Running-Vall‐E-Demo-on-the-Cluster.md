Build Container Image:

In dir of Dockerfile:

```podman build -t <container_name>:latest .```

```podman tag <container_name>:latest <docker.io username>/<container_name>:latest```

```podman push <docker.io username>/<container_name>:latest```

On Cluster:

```apptainer build <container_name>.sif docker://<docker.io username>/<container_name>:latest```

UPDATE FOR UASPEECH
1) Setup the srun

V100

```srun --constraint=ib --partition=gpu --nodes=1 --gres=gpu:v100-sxm2 --mem=15G --cpus-per-task=8 --time=08:00:00 --pty /bin/bash```

H200

```srun --partition=gpu --nodes=1 --pty --gres=gpu:h200:1 --ntasks=1 --mem=15GB --time=08:00:00 /bin/bash```

2) Load singularity version 3.10.3

```module load singularity/3.10.3```

3) Load singularity image

```singularity_image=/work/van-speech-nlp/valle_container/valle.3.sif```

4) Bind container to new VallE working dir (cleanenv can be added if pathing errors occur)

```singularity run --nv  --bind /work/van-speech-nlp/vallE/VallE:/workspace/vall-e  --cleanenv $singularity_image /bin/bash```

5) Change directory

```cd /workspace/vall-e/egs/uaspeech/```

6) Set exp_dir

```exp_dir=some_folder_name```

7) Run AR training

```/opt/conda/bin/python3 bin/trainer.py --max-duration 40 --filter-min-duration 0.5 --filter-max-duration 14 --train-stage 1 --num-buckets 6 --dtype "float16" --save-every-n 1000 --valid-interval 2000 --model-name valle --share-embedding true --norm-first true --add-prenet false --decoder-dim 1024 --nhead 16 --num-decoder-layers 8 --prefix-mode 0 --base-lr 0.0005 --warmup-steps 200 --average-period 0 --num-epochs 40 --start-epoch 1 --start-batch 0 --accumulate-grad-steps 4 --exp-dir ${exp_dir}```

8) Run NAR training

```cp ${exp_dir}/best-valid-loss.pt ${exp_dir}/epoch-2.pt  # --start-epoch 3=2+1```

```/opt/conda/bin/python3 bin/trainer.py --max-duration 40 --filter-min-duration 0.5 --filter-max-duration 14 --train-stage 2 --num-buckets 6 --dtype "float32" --save-every-n 1000 --valnterval 2000 --model-name valle --share-embedding true --norm-first true --add-prenet false --decoder-dim 1024 --nhead 16 --num-decoder-layers 8 --prefix-mode 0 --base-lr 0.005 --warmup-steps 200 --average-period 0 --num-epochs 60 --start-epoch 3 --start-batch 0 --accumulate-grad-steps 4 --exp-dir ${exp_dir}```

1) Setup the srun 

```srun --constraint=ib --partition=gpu --nodes=1 --gres=gpu:t4:1 --mem=15G --cpus-per-task=8 --time=08:00:00 --pty /bin/bash```

2) Load singularity version 3.5.3

```module load singularity/3.5.3```

3) Run the following singularity command to bind our vall-E script and our tokenized data folder from polaris to the container

```cd /work/van-speech-nlp/```

```singularity run --nv --bind vallE/vall-e:/mnt --bind vallE/vall-e/egs/libritts/data/tokenized:/workspace/vall-e/egs/libritts/data/tokenized valle_container/valle.sif /bin/bash```

4) Once in singularity we can cd into the same libritts folder we would use normally on the cluster:

Singularity> ```cd vallE/vall-e/egs/libritts/```

5) Set the exp directory

Singularity> ```exp_dir=/mnt/egs/libritts```

Below is an image containing the proper inputs 

![image](https://github.com/SlangLab-NU/links/assets/105329387/2f05e4a4-d601-46b4-b253-f092b75a2cc4)

6) Run the training script 

If this is the first instance of running the training script:

```
python3 bin/trainer.py --max-duration 80 --filter-min-duration 0.5 --filter-max-duration 14 --train-stage 1 \
      --num-buckets 6 --dtype "bfloat16" --save-every-n 10000 --valid-interval 20000 \
      --model-name valle --share-embedding true --norm-first true --add-prenet false \
      --decoder-dim 1024 --nhead 16 --num-decoder-layers 12 --prefix-mode 1 \
      --base-lr 0.05 --warmup-steps 200 --average-period 0 \
      --num-epochs 20 --start-epoch 1 --start-batch 0 --accumulate-grad-steps 4 \
      --exp-dir ${exp_dir}
```

If the script has run, but has not finished training first check the directory to see what checkpoints have been saved. If the first epoch has not finished running, you will see checkpoint files like ```checkpoint-{batch number}.pt```. To continue from that checkpoint update ```--start-batch {batch number}```.  If you are past the first epoch of training you will see a checkpoint file ```epoch-1.pt```, update ```--start-epoch {epoch number + 1}```. 

![image](https://github.com/SlangLab-NU/links/assets/105329387/16f888d5-8b36-4b2b-8518-9208fd2d459c)

