例えば

```
[8:0:0:0]    disk    ATA      ST4000DM000-1F21 CC52  /dev/sdg 
```

なら、

```
# echo "0 0 0" > /sys/class/scsi_host/host8/scan 
```

として強制的にスキャンする