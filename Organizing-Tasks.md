## Get a reviewer account
 - Create an account at [https://www.tira.io/](https://www.tira.io/) and ask an admin to add you to the [tira_reviewer](https://www.tira.io/g/tira_reviewer) group.


## Create a virtual machine (for a user)
  0. Login to the betaweb machine on which you want to create the virtual machine and make the tira user the active one.
      - Attention, only use already migrated betaweb hosts. The list of migrated hosts is currently maintained in [this issue](https://github.com/tira-io/tira/issues/124).
      - Become the tira user: `sudo su tira`
      - Hosts should have at most 4 VMs: Check this with `tira vm-list | grep THIS-BETAWEB-MACHINE`
      - Check if there is a docker tira-host running on this betaweb machine by using `docker ps -a` (if no host is running choose another betaweb machine from the list, and change this ones status to "ready for migration")
  1. Run <code>tira vm-create **ovaName** **userId**</code>
      - **ovaName** must be chosen from the list of available images. The current default should be `tira-ubuntu-20-04-server-64bit.ova`. you can look up alternatives with `tira vm-create -l`.
      - **userId** is the internal name of the VM. This must be unique. 
  2. Reload the website data and create the discourse invite link:
     - Go to the [TIRA admin page](https://www.tira.io/tira-admin) -> System Actions -> Reload VM Data
     - Go to the [TIRA admin page](https://www.tira.io/tira-admin) -> System Actions -> Create Discourse Group
         - The invite link should be displayed to you. Send this to the user. If the user already has an account, add him to the group tira_vm-username. 
  3. Final "smoke test"
     - double check that you can start and stop the VM in the frontend by accessing https://www.tira.io/task/TASK_ID/user/VM_ID
     - and that you can login via SSH

 - Note: Windows 7 has a maximum user account name length of 20 characters. The Windows .ova is deprecated.
 - Note: All machines have the TIRA data and model mounted at `/mnt/ceph/tira`
 - Note: Only create new VMs on migrated `dockerized_tira_hosts` ([See here](https://github.com/tira-io/tira/issues/124)).

### Modifying virtual machines
  - Login to the machine where the VM exists (ssh tira@betawebXYZ)
  - Locate the complete **vmName** from <code>tira/model/users/**users**.prototext</code> 
  - RAM
      - On dockerized tira hosts: enter the docker container (e.g.: <code>docker exec -ti $(docker ps|grep 'tira-io/tira-host'|awk '{print $1}') bash</code>)
      - <code>tira vm-shutdown **userId**</code>
      - <code>VBoxManage modifyvm **vmName** --memory **MBs**</code>
      - <code>tira vm-start **userId**</code>
  
  - CPUs
      - On dockerized tira hosts: enter the docker container (e.g.: <code>docker exec -ti $(docker ps|grep 'tira-io/tira-host'|awk '{print $1}') bash</code>)
      - <code>tira vm-shutdown **userId**</code>
      - <code>VBoxManage modifyvm **vmName** --cpus **number**</code>
      - <code>tira vm-start **userId**</code>

  - HDD space (read/write from VM, is sandboxed along with VM)
      - On dockerized tira hosts: enter the docker container (e.g.: <code>docker exec -ti $(docker ps|grep 'tira-io/tira-host'|awk '{print $1}') bash</code>)
      - <code>cd /home/tira/VirtualBox\ VMs/**virtualMachineId**</code>
      - <code>tira vm-stop $(basename "$PWD")</code>
      - <code>VBoxManage createhd --filename data.vmdk --format VMDK --size **MBs**</code>
      - <code>VBoxManage storageattach $(basename "$PWD") --storagectl "SATA" --port 1 --type hdd --medium data.vmdk</code> (if "SATA" does not work, try "SATA Controller" or "SATAController")
      - <code>tira vm-start $(basename "$PWD")</code>
      - <code>tira vm-ssh $(basename "$PWD")</code>
      - Use <code>fdisk -l</code> to check that the new partition is indeed "/dev/sdb". Adjust below instructions otherwise.
      - <code>sudo parted -s -a optimal /dev/sdb mklabel gpt -- mkpart primary ext4 1 -1</code>
      - <code>sudo mkfs -t ext4 /dev/sdb1</code>
      - <code>sudo mkdir /mnt/data</code>
      - <code>sudo nano /etc/fstab</code> and add <code>/dev/sdb1 /mnt/data ext4 defaults 0 2</code>
      - <code>sudo mount /dev/sdb1</code>

  - HDD space (read-only from VM, is not sandboxed)
      - See [https://git.webis.de/code-generic/code-saltstack/blob/master/src/srv/salt/pillars/tira-sftp-users.sls]
      - Follow the instructions there; then
      - <code>tira vm-shutdown **userId**</code>
      - <code>VBoxManage sharedfolder add **virtualMachineId** --name data --hostpath /home/**userId**/data --readonly --automount</code>
      - <code>tira vm-start **userId**</code>
      - Note that this allows connections by SFTP, but not by SSH (as the home directory is not writable)

## Moderate a Task:

1. Log in to tira.io with a reviewer account. 
2. (optional) Add a new organizer using `Add organizer` on the website. 
3. Create a master-vm (see (Set up the master-vm)[#set-up-the-master-vm])
4. Reload the vm's on the Admin Panel on the website.
5. Add a new task using `Add Task` on the website. Requires a master-vm
6. Add a new dataset using `Add Dataset` on the page of the respective task. You can also add the evaluator data during this step.
7. Install the evaluator on the master-vm in accordance to the data entered during step. 6

Alternatively, edit the file database and reindex the files via the admin panel. **This is deprecated and discouraged**.

### Set up the master vm
  1. Create the virtual machine using <code>tira vm-create</code>. The name should end with *-master*.
  2. Connect to the TIRA host container: `docker exec -ti $(docker ps|grep 'tira-io/tira-host'|awk '{print $1}') bash`
  3. Give yourself permission to the VM's group on tira.io (if you followed [the instructions](#get-a-reviewer-account))
  4. **For each dataset you add:** Give the virtual machine access to all test and truth directories
     <code>VBoxManage sharedfolder add **virtualMachineId** --name **typeDirectory** --hostpath /mnt/ceph/tira/data/datasets/**typeDirectory**/ --readonly --automount</code>
     Where you need to run it three times with **typeDirectory** being test-datasets, test-datasets-truth, and training-datasets-truth, respectively.

### Add a dataset via file database (deprecated)

  1. Put the instances data into <code>tira/data/datasets/**type**-datasets/**taskId**/**datasetId**</code> and the ground-truth into <code>tira/data/datasets/**type**-datasets-truth/**taskId**/**datasetId**</code>, where
      - **type** is *training* when you want participants to see it and *test* otherwise
      - **taskId** is the name of the respective task
      - **datasetId** is the name of the respective dataset (should end with *YYYY-MM-DD*)
  2. Create a file <code>tira/model/datasets/**taskId**/**datasetId**.prototext</code>
      - Copy it from another task
      - Change the **datasetId**
      - Change the **evaluatorId** (must have the prefix "*evaluator*"; in doubt, use "*evaluator1*")
      - Change **isConfidential** to *true* for test sets and *false* for training sets
  3. If you already set up an evaluation machine (see there), add the **datasetId** as **trainingDataset** or **testDataset** to the <code>tira/model/tasks/**taskId**.prototext</code>
  4. Got to https://tira.io/tira-admin and
      - -> System Actions -> Reload Datasets Data
      - -> System Actions -> Reload VM Data


### Add a task via file database (deprecated)

  1. Create a file <code>tira/model/tasks/**taskId**.prototext</code>
      - Copy it from another task
      - Change the **taskId**
      - Change the **virtualMachineId** to the name you used in 1.
      - Add **trainingDataset**s and **testDataset**s, if they already exist
      - Give it a **taskName** and **taskDescription** to display on the web page, and a **web** link to use as the task page
      - Change the **hostId** the the ID of the Organizer of the task
  3. [Add an evaluation script](#add-an-evaluation-script)
  7. Got to https://tira.io/tira-admin and
      - -> System Actions -> Reload Datasets Data
      - -> System Actions -> Reload VM Data


### Add an evaluation script via file database (deprecated)
  1. SSH on to the master machine (see there) and install the evaluation script (if you need to write one, best start by copying from a current PAN)
  2. Add an <code>evaluators</code> block to <code>tira/model/virtual-machines/**virtualMachineId**.prototext</code> (copy from some other master)
      - **evaluatorId** has to match the one used when you added the dataset (see there)
      - **command** is the shell command that is executed (same variables are available as for participant commands)
      - **workingDirectory** should be "" (aka user home)
      - **measures** are the column headers for the result table (comma-separated)
      - **measureKeys** are the keys used by your evaluation script
  3. Got to https://tira.io/tira-admin and
      - -> System Actions -> Reload Datasets Data
      - -> System Actions -> Reload VM Data


### Local installation of the tira command on your machine

- Navigate to `/usr/local/share/`
- Clone the tira repository: `git clone git@github.com:tira-io/tira.git`
- Add the tira cmd to your PATH: `ln -s /usr/local/share/tira/tira-host/src/tira_scripts/tira.sh /usr/local/bin/tira`
- Test your local installation: The execution of `tira k8s hostname -s` should print the name of the pod to the console (something like `tira-bg-web-client-7c76f8bb8f-dmfwv`).


### Troubleshooting
  - Changes do not show up on the website
      - Got to https://tira.io/tira-admin -> System Actions -> Reload Data
  - Error on creating a virtual machine: *VBoxNetAdpCtl: Error while adding new interface: failed to open /dev/vboxnetctl: No such file or directory*, usually comes with an error on vm start: *Nonexistent host networking interface, name 'vboxnetXX'*.
      - Log in as webis
      - Check if /dev/vboxnetctl exists <code>ls /dev/vboxnetctl</code>. If not, proceed. If yes, there is a different error.
      - Run <code>sudo modprobe vboxnetadp</code>
      - Run <code>sudo modprobe vboxpci</code> (needs to be a separate call like here!)
      - To check if VMs are running run <code>sudo -H -u tira VBoxManage list runningvms</code>
      - If so, run <code>tira stop</code>
      - Wait a few seconds
      - Run <code>sudo service vboxdrv restart</code>
      - Run <code>tira start</code>
  - A virtual machine does not <code>tira vm-start</code> with error *is not a valid username/vmname*.
      - The <code>vbox</code> file might be lost. Go to <code>/home/tira/VirtualBox VMs/**vm-name**</code>. If there is a <code>.vbox-prev</code> but no <code>.vbox</code> file, copy the former to create the latter (effectivley restoring it).
  - Read-only file system in a virtual machine.
      - Restart the virtual machine
  - A virtual machine has <code>/media/training-datasets/</code> not mounted.
      - On betaweb020: <code>sudo salt '**server**' state.apply tira</code>
      - Then maybe it is needed to restart the VM
  - Prometheus says there are errors in <code>vboxmanage list vms --long</code>
      - Perform maintenance: "Removal of inaccessible VMs"