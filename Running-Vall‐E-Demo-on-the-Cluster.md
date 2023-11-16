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

6) Run the training script

```
python3 bin/trainer.py --max-duration 80 --filter-min-duration 0.5 --filter-max-duration 14 --train-stage 1 \
      --num-buckets 6 --dtype "bfloat16" --save-every-n 10000 --valid-interval 20000 \
      --model-name valle --share-embedding true --norm-first true --add-prenet false \
      --decoder-dim 1024 --nhead 16 --num-decoder-layers 12 --prefix-mode 1 \
      --base-lr 0.05 --warmup-steps 200 --average-period 0 \
      --num-epochs 20 --start-epoch 1 --start-batch 0 --accumulate-grad-steps 4 \
      --exp-dir ${exp_dir}
```

![image](https://github.com/SlangLab-NU/links/assets/105329387/2f05e4a4-d601-46b4-b253-f092b75a2cc4)
