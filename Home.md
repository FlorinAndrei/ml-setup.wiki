To add:

- lua
- pandas
- seaborn
- matplotlib
- numpy
- scipy

Install OS:

## visudo

## Grub
```
cd /etc/grub.d
mv 30_os-prober 07_os-prober
update-grub
```

## time

`sed -i 's/UTC=yes/UTC=no/' /etc/default/rcS`

# installing CUDA

switch to text mode

stop lightdm

nvidia-smi -p 0

kill nvidia-persistenced

rmmod nvidia ...
