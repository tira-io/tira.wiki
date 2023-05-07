## Get a reviewer account
 - Create an account at [https://www.tira.io/](https://www.tira.io/) and ask an admin to add you to the [tira_reviewer](https://www.tira.io/g/tira_reviewer) group.

## Create/Edit your Organization

- Click on "Edit Organization" to add / edit your organization.
- In the "Edit Organization" modal, you can specify the credentials for your git integration that is used as backend in your tasks

## Create a Docker Image for your Evaluator

An evaluator is a software that gets a system's run and the truth data as input to create the run's evaluation.

Evaluators get three variables as input in TIRA:

1. the `$inputDataset` variable contains the ground-truth data,
2. the `$inputRun` variable contains the to-be-evaluated run, and
3. the `$outputDir` variable points to the directory at which the evaluator should create the `evaluation.prototext` file containing the evaluation results.

Evaluators should produce helpful guidance for runs that are not valid (e.g., clarify the inconsistency with a message printed to stdout instead of failing with an exception). Users can see the output (stdout and stderr) and the evaluation results of unblinded evaluations (in case it is a test dataset an admin manually unblinds the evaluation after ensuring it does not leak confidential data) or all training/validation evaluations (i.e., evaluations that use a training or validation dataset as input).

Your evaluator must be compiled as a docker image and uploaded to Docker Hub so that TIRA can load your image. Here are some recent evaluators that you can use as blueprint for your own evaluator:

- The [huggingface evaluator](https://github.com/tira-io/hf-evaluator) is an evaluator that supports all evaluations in huggingface evaluate. This should be the default evaluator in most cases.
- The [evaluator for multilingual stance detection of Touché23](https://github.com/touche-webis-de/touche-code/blob/main/clef23/multilingual-stance-classification/evaluation/evaluation.py) together with [instructions on how to build the docker image](https://github.com/touche-webis-de/touche-code/tree/main/clef23/multilingual-stance-classification#build-the-evaluator)
- The [clickbait-spoiling-eval.py](https://github.com/pan-webis-de/pan-code/blob/master/semeval23/clickbait-spoiling-eval.py) script used in the Clickbait Spoiling task at SemEval 23 together with [instructions on how to build the docker image](https://github.com/pan-webis-de/pan-code/tree/master/semeval23#development) and the [command to add in TIRA](https://github.com/pan-webis-de/pan-code/tree/master/semeval23#integration-in-tira).
- The [ValueEval 2023 evaluator](https://github.com/touche-webis-de/touche-code/tree/main/semeval23/human-value-detection/evaluator) used in SemEval-2023.
- [ir_measures](https://github.com/tira-io/ir-experiment-platform/tree/main/ir-measures) for the evaluation of IR experiments.

## Add a new Task and new Datasets to TIRA

We assume that you have [a reviewer login to tira](#get-a-reviewer-account), the dataset, and the [evaluator](#create-a-docker-image-for-your-evaluator) for your task ready.

- Visit the overview of all tasks at [https://www.tira.io/](https://www.tira.io/)
- Click on "Add Task" and fill out the corresponding form (use the Master VM Id that you received during registration, e.g., `princess-knight` was a baseline in Touché)
- Click on your newly created task
- Click on "Add a new Dataset" and fill out the corresponding form
- Navigate to the Evaluator section of your new dataset. Click on "Git CI" to use the CI backend and specify the Docker image of the evaluator and the [evaluation command](#create-a-docker-image-for-your-evaluator).

## Provide Public Baselines to Simplify Participation

In the best case, you provide the code, a published docker image, and instructions on how to compile the code into a docker image to simplify participation in your shared tasks.

We have some examples on baselines that you can adopt for your shared task, e.g.:

- The [clickbait spoiling baselines from SemEval-2023](https://github.com/pan-webis-de/pan-code/tree/master/semeval23/baselines)
- The [ValueEval baseline from SemEval-2023](https://github.com/touche-webis-de/touche-code/tree/main/semeval23/human-value-detection/1-baseline)
- The baselines for [Touché-2023 at CLEF](https://github.com/touche-webis-de/touche-code/tree/main/clef23/evidence-retrieval-for-causal-questions/baseline-pyterrier)
- The baseline for [PAN-2023 at CLEF](https://github.com/pan-webis-de/pan-code/tree/master/clef23/trigger-detection/baselines)

To simplify testing software submissions locally before they are uploaded to TIRA, we provide a `tira-run` command that participants can use to test their image locally. The `tira-run` commands executes a software as it would be executed in TIRA.

You can find some examples of shared tasks that use `tira-run` in their baselines to simplify participation here:

- [https://github.com/touche-webis-de/touche-code/tree/main/clef23/evidence-retrieval-for-causal-questions/baseline-pyterrier](https://github.com/touche-webis-de/touche-code/tree/main/clef23/evidence-retrieval-for-causal-questions/baseline-pyterrier)
- [https://github.com/touche-webis-de/touche-code/tree/main/clef23/multilingual-stance-classification](https://github.com/touche-webis-de/touche-code/tree/main/clef23/multilingual-stance-classification)

We recommend that you have for all of your baselines an `tira-run` example so that you can point participants to this example if their software submission fails in TIRA. For this, you need:

- The baseline should be publicly available, e.g., at Dockerhub
- You need a small sample of the data (can be artificial, but must have the same structure/format as the test data)

Assuming that you have published the baseline for your task at dockerhub under the name `<DOCKER_IMAGE_BASELINE>` and that the baseline is executed via the command `<BASELINE_SOFTWARE_COMMAND>` inside the container and that you have a directory `tira-sample-input` with the sample data in the git repository of your baseline, you can add the following documentation (replace the placeholders with the correct values) to your README:

```
You can test docker images that you would submit to TIRA locally via `tira-run`. 
The `tira-run` commands executes a software as it would be executed in TIRA (i.e., with sandboxing using the same command pattern).

We recommend that you test your software locally on the sample dataset `tira-sample-input` before uploading it to TIRA to ensure that your software works correctly (this also simplifies debugging as everything is under your control and runs on your machine).

Please install `tira-run` via `pip3 install tira`.

After `tira-run` is installed, you can execute the baseline on the sample dataset `tira-sample-input` via this command:
`tira-run --input-directory ${PWD}/tira-sample-input --image <DOCKER_IMAGE_BASELINE> --command <BASELINE_SOFTWARE_COMMAND>`

This command should create the following output in `tira-output`: <TODO_ADD_EXAMPLE_OUTPUT>

```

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
  4. Give the master VM access to the test and truth directories.
     <code>vboxmanage sharedfolder add **virtualMachineId** --name **typeDirectory** --hostpath **typeDirectoryPath** --readonly --automount</code>
     This should be done for **training-datasets-truth, test-datasets, and test-datasets-truth**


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