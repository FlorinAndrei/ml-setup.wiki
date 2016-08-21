To add:

- lua
- pandas
- seaborn
- matplotlib
- numpy
- scipy

Install OS:

1. visudo

2. Grub
```
cd /etc/grub.d
mv 30_os-prober 07_os-prober
update-grub
```

3. time

`sed -i 's/UTC=yes/UTC=no/' /etc/default/rcS`