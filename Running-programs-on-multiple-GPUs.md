The training programs in this project support learning with multiple GPUs. For this purpose, [`torchrun`](https://pytorch.org/docs/stable/elastic/run.html) is used. If the command to run a training program using a single GPU is as follows

```
$ docker run ..... cryolite/container-name python3 -m path.to.module OPTIONS...
```

then the command to use multiple GPUs becomes, for example,

```
$ docker run ..... cryolite/container-name torchrun --standalone --nproc_per_node gpu -m path.to.module OPTIONS...
```

For more information on how to use `torchrun`, see `torchrun --help` and others.
