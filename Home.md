To add:

- lua
- pandas
- seaborn
- matplotlib
- numpy
- scipy

Install OS:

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

# installing CUDA

switch to text mode

stop lightdm

nvidia-smi -p 0

kill nvidia-persistenced

rmmod nvidia ...
