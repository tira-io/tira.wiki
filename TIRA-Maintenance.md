
### Virtual Machine Backup
There are two steps to backing up a virtual machine: Backing up the appliance, and backing up all user metadata associated with that machine on TIRA.
#### Backing up the appliance:
Run the following command on the host where the machine is hosted
- `tira vm-backup vmname username`

Make sure the machine is backed up on ceph under `/mnt/ceph/tira/backup`.

Now delete the machine from the host by running:
- `tira vm-delete vmname`

#### Backing up the appliance:
Backup all user metadata by running:
- `./usr/lib/tira/tira-vm-info-backup.py -u username -b` and confirming when prompted.

You might need to install the `rich` and `click` packages if those are not yet installed on that particular host (`pip3 install rich click`) It would be useful to add this install step to the tira saltsate.



***

### Useful Commands
  - Removal of inaccessible VMs (leftovers from failed unsandboxing):
      - <code>sudo salt 'betaweb*' cmd.run 'sudo -i -u tira VBoxManage list vms | grep "&lt;inaccessible&gt;"'</code>
      - Make sure that the last command did not do something strange
      - <code>sudo salt 'betaweb*' cmd.run 'sudo -i -u tira VBoxManage list vms | grep "&lt;inaccessible&gt;" | cut -d " " -f 2 | cut -d "{" -f 2 | cut -d "}" -f 1 | sudo -i -u tira xargs -L 1 VBoxManage unregistervm'</code>
  
  - Graceful shutdown of VMs on multiple machines via salt:
      - <code>sudo salt -E 'betaweb(122|011|034|031|024).medien.uni-weimar.de' cmd.run 'sudo -i -u tira VBoxManage list runningvms | cut -d " " -f 1 | sudo -i -u tira xargs -L 1 tira vm-shutdown'</code>
  
  - Apply TIRA state from salt master (currently betaweb020) while avoiding connection resets by Gitlab:
      - <code>for i in $(seq -w 0 13);do sudo salt "betaweb$i*.medien*" state.apply tira;done</code>

### Migration of VM's between hosts

  1. Old host:
  
        ```bash
        ~$ tira vm-stop <vm name>
        ~$ VBoxManage export <vm name> -o <vm name>.ova
        ~$ scp <vm-name>.ova <user>@<host>:/home/tira/VirtualBox\ VMs/<vm-name>.ova
        ```  
        
  2. New host:
  
        ```bash
        ~$ VBoxManage import <vm name>.ova
        ~$ rm <vm name>.ova
        ~$ nano /home/tira/.tira/vms.txt
        ```
     
     - Transfer the line corresponding to <vm name> from old host to new host.
     - Change host name to new host.
     - Change the <vm id> from old host to the id of a new vm on new host.
     - Change IP and ports corresponding to new id.

  3. From configure VM script:
  
        ```bash
        ~$ VBoxManage hostonlyif create   (if need be)
        ~$ VBoxManage hostonlyif ipconfig "vboxnet<id>" --ip "10.<host id>.<id>.1"
        ~$ VBoxManage modifyvm "<vm name>" --nic1 hostonly --hostonlyadapter1 "vboxnet<id>"
        ~$ VBoxManage modifyvm "<vm name>" --vrde on
        ~$ VBoxManage modifyvm "<vm name>" --vrdeport "555<0-padded id>"
        ~$ VBoxManage modifyvm "<vm name>" --vrdeauthtype external
        ```

  4. NFS model:
        ```bash
        ~$ nano /mnt/nfs/tira/model/virtual-machines/virtual-machines.txt
        # Change host and vm name to correspond to new host and name.
        ~$ nano /mnt/nfs/tira/model/users/users.txt
        ~$ nano /mnt/nfs/tira/model/users/<vm name>.txt
        # Change vm name, vm id, ports, and host to correspond to new host and names.
        ```

  - *Limitations*:
  Hard disk drive name cannot be changed and will include old host vm id.

    
    
### Backup of all VM's on one host:
    
```bash
for f in *-tira-*; 
    do u=$(echo "$f" | awk -F '-[0-9][0-9]-' '{print $1}'); 
    tira vm-backup $f $u;  
done
```
### Recycling a Username

If you need to re-use an old username, which might occur if you accidentally create a VM with the wrong .ova file, follow these steps:

1. Delete the corresponding virtual machine by running <code>tira vm-delete {vm-name}</code>

2. Remove the corresponding user block from the following file: <code>/mnt/ceph/tira/model/users/users.prototext</code>

3. Delete the <code>{username}.prototext</code> file from the <code>/mnt/ceph/tira/model/virtual-machines/</code> directory.

### helpful commands

Recreate size files:

```bash
for f in ls -d */*/*; do
  if [ -d "$f/output" ]; then
    find $f/output -type f -exec cat {} + | wc -l >> $f/size.txt
    find $f/output -type f | wc -l >> $f/size.txt
    find $f/output -type d | wc -l >> $f/size.txt
  fi
done
```

Recreate file-list files:
```bash
for f in ls -d */*/*; do
  if [ -d "$f/output" ]; then
    tree -ahv $f/output > $f/file-list.txt
  fi
done
```

Exchange strings:
```bash
find -type f -name "*.prototext" -exec grep "corpus" {} \;
find -type f -name "*.prototext" -exec sed -i "s/corpus/dataset/g" {} \;
find -type f -name "*.prototext" -exec sed -i "s/Corpus/Dataset/g" {} \;
find -type f -name "*.prototext" -exec sed -i "s/corpora/datasets/g" {} \;
find -type f -name "*.prototext" -exec sed -i "s/Corpora/Datasets/g" {} \;
find -type f -name "run*.bin" -exec rm {} \;
find -type f -name "evaluation.bin" -exec rm {} \;
rename s/corpus/dataset/ *
```