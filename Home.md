To add:

- lua
- pandas
- seaborn
- ggplot
- jupyter
- https://github.com/bokeh/bokeh
- rpy2
- https://github.com/blaze/blaze
- https://github.com/dask/dask
- ipywidgets
- keras
  - pyyaml
  - theano
  - tensorflow
  - numpy
  - scipy
  - h5py


Install OS:

## stuff

```
apt-get install openssh-server
```

## visudo

username    ALL=(ALL:ALL) NOPASSWD:ALL

## Grub
```
cd /etc/grub.d
mv 30_os-prober 07_os-prober
update-grub
```

## time

`sed -i 's/UTC=yes/UTC=no/' /etc/default/rcS`

## stuff

`apt-get install vim git ntp htop mc`

```
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
git config --global credential.helper cache
git config --global credential.helper 'cache --timeout=36000'
```

# installing CUDA

switch to text mode

stop lightdm

nvidia-smi -p 0

kill nvidia-persistenced

rmmod nvidia ...
