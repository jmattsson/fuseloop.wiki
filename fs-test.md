## FORMAT
### btrfs:
2 writes: 144 sectors  
1 writes: 8920 sectors  
0 writes: 2088088 sectors  

### fat32:
1 writes: 4104 sectors  
0 writes: 2093048 sectors  

### ext4:
2 writes: 8 sectors  
1 writes: 66328 sectors  
0 writes: 2030816 sectors  

### f2fs:
1 writes: 12392 sectors  
0 writes: 2084760 sectors  

## FIRST MOUNT-UNMOUNT
### btrfs:
2 writes: 16 sectors  
1 writes: 384 sectors  
0 writes: 2096752 sectors  

### fat32:
2 writes: 1 sectors  
0 writes: 2097151 sectors  

### ext4:
3 writes: 8 sectors  
2 writes: 8 sectors  
1 writes: 32792 sectors  
0 writes: 2064344 sectors  

### f2fs:
1 writes: 48 sectors  
0 writes: 2097104 sectors  

## MOUNT-UNMOUNT
### btrfs:
1 writes: 208 sectors  
0 writes: 2096944 sectors  

### fat32:
2 writes: 1 sectors  
0 writes: 2097151 sectors  

### ext4:
2 writes: 8 sectors  
0 writes: 2097144 sectors  

### f2fs:
1 writes: 48 sectors  
0 writes: 2097104 sectors  

## ( i=0; while [ "$i" -lt 1024 ]; do dd if=/dev/zero of=/mnt/test/test.img bs=1M count=1 conv=notrunc 2>/dev/null; sync; : $(( i++ )); done )
### btrfs:
1024 writes: 16 sectors  
512 writes: 4096 sectors  
2 writes: 52928 sectors  
1 writes: 156352 sectors  
0 writes: 1883760 sectors  

### fat32:
1024 writes: 2048 sectors  
16 writes: 1 sectors  
0 writes: 2095103 sectors  

### ext4:
1024 writes: 2056 sectors  
1 writes: 24584 sectors  
0 writes: 2070512 sectors  

### f2fs:
512 writes: 48 sectors  
69 writes: 16 sectors  
56 writes: 16 sectors  
55 writes: 56 sectors  
54 writes: 56 sectors  
6 writes: 8 sectors  
5 writes: 8 sectors  
2 writes: 65664 sectors  
1 writes: 1978128 sectors  
0 writes: 53152 sectors  

## ( i=0; while [ "$i" -lt 1024 ]; do mount -o noatime /dev/loop7 /mnt/test; umount -D /mnt/test; : $(( i++ )); done )
### btrfs:
1024 writes: 16 sectors  
512 writes: 384 sectors  
0 writes: 2096752 sectors  

### fat32:
2048 writes: 1 sectors  
0 writes: 2097151 sectors  

### ext4:
2048 writes: 8 sectors  
0 writes: 2097144 sectors  

### f2fs:
512 writes: 96 sectors  
0 writes: 2097056 sectors  