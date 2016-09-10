To add:

- pandas
- seaborn
- ggplot
- jupyter
- https://github.com/bokeh/bokeh
- rpy2
- https://github.com/blaze/blaze
- https://github.com/dask/dask
- ipywidgets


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

`timedatectl set-local-rtc 1`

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


# Compile TF

```
git clone https://github.com/tensorflow/tensorflow.git -b r0.10
cd tensorflow

export PYTHON_BIN_PATH=/usr/bin/python
export TF_NEED_GCP=0
export TF_NEED_CUDA=1
export GCC_HOST_COMPILER_PATH=/usr/bin/gcc
export TF_CUDA_VERSION=8.0
export CUDA_TOOLKIT_PATH=/usr/local/cuda
export TF_CUDNN_VERSION=5
export CUDNN_INSTALL_PATH=/usr/local/cuda
export TF_CUDA_COMPUTE_CAPABILITIES=6.1
./configure

bazel build -c opt --config=cuda //tensorflow/tools/pip_package:build_pip_package

bazel-bin/tensorflow/tools/pip_package/build_pip_package $HOME
```