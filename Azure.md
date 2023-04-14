# Azure

## Table of Contents

1. Azure Basics
    - [Overview of Azure Cloud Computing Platform](#overview-of-azure-cloud-computing-platform)
    - [What is the Cloud?](#what-is-the-cloud)
    - [Access the Azure Portal](#access-the-azure-portal)
    - [Dashboard: NFS Share Slurm](#dashboard-nfs-share-slurm)
2. [CycleCloud](#cyclecloud)
    - [Overview of CycleCloud](#overview-of-cyclecloud)
    - [Rebooting CycleCloud](#rebooting-cyclecloud)
    - [Checking if FlextNet License Manager is Running](#checking-if-flextnet-license-manager-is-running)
    - [Creating or Updating an Image from a VM](#creating-or-updating-an-image-from-a-vm)
    - [Creating User accounts on CycleCloud](#creating-user-accounts-on-cyclecloud)
3. [SLURM Commands](#slurm-commands)
    - [Overview of SLURM](#overview-of-slurm)
    - [Common SLURM commands](#common-slurm-commands)
    - [Submitting Jobs](#submitting-jobs)
4. Troubleshooting
    - Common issues and their solutions
    - Contacting Azure support

## Azure Basics

### Overview of Azure Cloud Computing Platform

#### What is the Cloud?

 US NIST defines 5 critical characteristics to be a cloud service:

- On-demand self-service
  
- Broad Network Access
  
- Resource Pooling: `Applications sharing a pool of resources, rather than originally being multiple 'islands' where a lot of resources were wasted.`
  
- Rapid Elasticity: As load increases, we meet the requirements, and as load decreases, we can scale down in response
  
- Measured Service: Show users how much they are using

Azure is a cloud computing platform that allows users to create virtual machines (VMs) and run applications on them. Azure is a pay-as-you-go service, meaning that you only pay for the resources you use. Azure is a great platform for running HPC applications because it allows you to create a large number of VMs and run your applications on them. Azure also allows you to create a cluster of VMs that can be used to run your applications.

There are *four* types of Cloud Computing:

1. **Private Cloud**: A private cloud is a cloud that is only accessible to a single organization. Private clouds are usually used by large organizations that have a large number of users. Private clouds are usually hosted on the organization's own servers. Private clouds are usually more expensive than public clouds because they are only accessible to a single organization.

![Imgur](https://i.imgur.com/udcwVxz.png)

2. **Public Cloud**: A public cloud is a cloud that is accessible to the general public. Public clouds are usually used by small organizations that do not have the resources to host their own private cloud. Public clouds are usually hosted on the cloud provider's servers. Public clouds are usually less expensive than private clouds because they are accessible to the general public.

![Imgur](https://i.imgur.com/7SLsGIe.png)

3. **Community Cloud**: A community cloud is a cloud that is accessible to a group of organizations. Community clouds are usually used by organizations that are part of the same community. Community clouds are usually hosted on the cloud provider's servers. Community clouds are usually less expensive than private clouds because they are accessible to a group of organizations.

![Imgur](https://i.imgur.com/aXdcbS5.png)

4. **Hybrid Cloud**: A hybrid cloud is a cloud that is a combination of a private cloud and a public cloud. Hybrid clouds are usually used by large organizations that have a large number of users. Hybrid clouds are usually hosted on the organization's own servers and the cloud provider's servers. Hybrid clouds are usually more expensive than public clouds because they are a combination of a private cloud and a public cloud. Hybrid clouds are usually less expensive than private clouds because they are accessible to a group of organizations.

![Imgur](https://i.imgur.com/17lcoyw.png)

### Access the Azure Portal

Go to [portal.azure.com](https://portal.azure.com/#home) and log in with your Microsoft account.

You should see the following page:

![Imgur](https://i.imgur.com/kocP6No.png)

Here as a user, you can view the Virtual Machines, Storage Accounts, and other resources that you have created.

Additionally, there is the Dashboard button at the bottom under the navigate section. There you can view metrics that report on the resources. This is an important section to get instant reports on the resources we are using.

#### Dashboard: NFS Share Slurm

NFS Share Slurm is the storage account that the scheduler, the nodes and the cyclecloud have access to. This is where the data is stored. Hence, it is important to monitor the usage of this storage account. We currently have a max of 1TB of storage.

![Imgur](https://i.imgur.com/P0XDtWo.png)

#### Dashboard: CycleCloud Availability

CycleCloud Availability reports on the availability of the CycleCloud VM. This is important to monitor because if the CycleCloud VM is not available, we will not be able to create new VMs or access the CycleCloud web interface. Furthermore, the Cyclecloud hosts the license manager for QChem (More on that later)

![Imgur](https://i.imgur.com/nJw8Z1M.png)

#### Dashboard: NFS Share Availability

Similar to the CycleCloud Availability, this reports on the availability of the NFS Share VM.

![Imgur](https://i.imgur.com/n7ZHdz3.png)

## CycleCloud

### Overview of CycleCloud

CycleCloud is a web-based HPC cluster management platform that allows users to create and manage clusters of VMs. There is no job scheduling functionality in CycleCloud. In other words, CycleCloud is not a scheduler, but rather a platform that enables users to deploy their own scheduler into Azure.

For more information on CycleCloud, visit [Azure CycleCloud](https://learn.microsoft.com/en-us/azure/cyclecloud/overview?view=cyclecloud-8).

### Rebooting CycleCloud

If the CycleCloud VM is not available, you can reboot it by following the steps below:

1. Go to the CycleCloud VM in the Azure Portal.

2. Click on the **Restart** button.

![Imgur](https://i.imgur.com/OhHB7yR.png)

Ensure you inform the group that you are rebooting the CycleCloud VM.

### Checking if FlextNet License Manager is Running

If you reboot the CycleCloud or no QChem jobs are able to run, you need to check if the FlexNet License Manager is running. This is because the FlexNet License Manager is responsible for managing the QChem license. If the FlexNet License Manager is not running, then the QChem license will not be available to the nodes. We have set the CycleCloud as the license server for QChem. To check if the FlexNet License Manager is running, follow the steps below:

1. SSH into the CycleCloud VM. The IP address of the CycleCloud VM can be found in the Azure Portal.

2. Run the following command in the terminal:

   ```bash
   lmutil lmstat
   ```

3. If you see a message that says "No license file found", then the FlexNet License Manager is not running. To start the FlexNet License Manager, run the following command:

    ```bash
    sudo lmgrd -l +/var/log/qchemlm.log -c /opt/flexnet/etc/
    ```

4. You can then re-run the `lmutil lmstat` command to check if the FlexNet License Manager is running.

### Creating or Updating an Image from a VM

Every node VM that is allocated during a job is created from an image. The image is a snapshot of a VM that contains the operating system and all the software that is needed to run the job. The image is stored in a storage account in Azure. The image is then used to create a VM that is used to run the job.

If the image needs to be updated, you can create a new VM from the current image version. Then, you can install the new software on the VM. Once the VM is ready, you can create a new image from the VM. Then, you can delete the old image and replace it with the new image.

1. Access Azure portal
2. In the search bar uptop, type in "VM image versions"
3. Select the result that says "VM image versions"
   ![Imgur](https://i.imgur.com/MLvHt63.png)
4. You will see a list of image versions. Select the latest image version.
5. Click on the "Create VM" button.
   ![Imgur](https://i.imgur.com/zHV0xuf.png)
6. You will be provided options to create the VM. You will need to fill in the following in:

    "Basics" tab:
   - `Subscription`: IUCC-DanaResearchGroup
   - `Resource group`: ubuntu_mage
   - `Virtual Machine name`: image-{version} (e.g. image-0.0.8)
   - `SSH public key source`: Use an existing key stored in Azure
   - `Stored Keys`: ubuntu-image_key
   - `Licensing type`: Other

    "Networking" tab:
    - `Virtual network`: slurm-rg-vnet

> **IMPORTANT**: It is incredibly important you change the virtual network to the slurm-rg-vnet. This is because the CycleCloud VM is in the slurm-rg-vnet. If you do not change the virtual network, the CycleCloud VM will not be able to access the VM that you are creating.

7. Click on the "Review + Create" button. Then, click on the "Create" button. This will begin the deployment of the VM. Once it is done, the screen should look like this:
   ![Imgur](https://i.imgur.com/p9ETiKG.png)
8. Click on 'Go to resource' to access the VM. There you will see the Public IP Address to use to SSH into the VM.
9. Once you have SSH'd into the VM, installed the new software, and tested that the software works, you can create a new image from the VM.
10. Return to the Azure Portal and click on the VM that you created. There, you will select `Capture`. 
11. The following details should be filled in:
    - `Resource Group`: ubuntu_mage
    - `Automatically delete this virtual machine after creating the image`: "Checked"
    - `Target Azure compute gallery`: AzureGallery
    - `Target VM image definition`: slurmimage
    - `Version number`: {version} (e.g. 0.0.8)
12. Click on the "Review + Create" button. This will begin the process of creating the image.
13. Now, once the image has been created, you will need to log into the CycleCloud web interface and update the image that is used to create the VMs. The CycleCloud web interface can be accessed via the Public IP Address of the CycleCloud VM. The CycleCloud VM can be found in the Azure Portal.
14. Once you have logged into the CycleCloud web interface, you will need to navigate to select "Edit". Then select "Advanced Configuration".
15. Under "Software" you will see two rows - "HPC OS" and "HTC OS". You will need to update the version number in each row. This is done by moving the 'text cursor' to the end and there you will see the current version number. You will need to delete the current version number and replace it with the new version number.
![Imgur](https://i.imgur.com/FQW3ICZ.png)
16. Once you have updated the version number, you will need to click on the "Save" button. This will update the image that is used to create the VMs.

> **IMPORTANT**: If you decide to update hardware configurations of the VM/Image, you will need to update Slurm in the Scheduler VM. To do this, you will need to SSH into the Scheduler VM and run the following commands:
> ```bash
>cd /opt/cycle/slurm
>sudo ./cyclecloud_slurm.sh remove_nodes
>```
> This will remove all the nodes from the scheduler. Then, you will need to wait a few seconds and run the following command:
> ```bash
>sudo ./cyclecloud_slurm.sh scale
>```

### Creating User accounts on CycleCloud

If you want to create your own user for both CycleCloud and the Scheduler VM (it will also show your username on SLURM), then you will need to access CycleCloud Web Interface and create a new user. The CycleCloud Web Interface can be accessed via the Public IP Address of the CycleCloud VM. The CycleCloud VM can be found in the Azure Portal.

1. Access the CycleCloud Web Interface via the Public IP Address of the CycleCloud VM.
2. At the top right, there is a cog icon. It is called "Settings". Click on it.
![Imgur](https://i.imgur.com/XodoI2W.png)
3. Click on "Users" from the drop down menu.
4. Then click "Create".
![Imgur](https://i.imgur.com/zbb5O6H.png)
5. Fill in the following details:
    - `User Name`: {username}
    - `Full Name`: {full name}
    - `Email Address`: {email}
    - `Password`: {password}
    - `Confirm Password`: {password}
    - `Email`: {email}
    - `Super User`: "Checked"
    - `Node Access`: "Checked"
    - `SSH Public Key`: Here you will need to paste the public key that you generated for the VMs. You can find the public key in the `ubuntu-image_key.pub` file.
6. Click on "Save".

You will now be able to access the CycleCloud Web Interface using your new username and password, and also access the Scheduler VM using your new username.

## Slurm Commands

### Overview of Slurm

Slurm is a job scheduler that is used to manage the allocation of resources to jobs. Slurm is a batch scheduler, meaning that jobs are submitted to Slurm and then Slurm allocates resources to the jobs. Slurm is not a workload manager, meaning that Slurm does not manage the execution of the jobs. The execution of the jobs is managed by the software that is installed on the VMs that are allocated to the jobs.

### Common Slurm Commands

The following are some of the most common Slurm commands that are used to manage jobs.

```bash
squeue # Shows the status of all jobs
squeue -u <username> # Shows the status of all jobs submitted by the user
```

The format of the output of the `squeue` command is as follows:

| Squeue Output | Description |
| --- | --- |
| JOBID | Unique number assigned to each job|
| PARTITION | The partition that the job is running on |
| NAME | The name of the job |
| USER | The user that submitted the job |
| ST | The status of the job |
| TIME | The amount of time that the job has been running |
| NODES | The number of nodes that the job is using |
| NODELIST(REASON) | If running, the list of the nodes the job is running on. If pending, the reason the job is waiting |

The various job statuses are as follows:

| Code | State | Description |
| --- | --- | --- |
| CA | CANCELLED | Job was explicitly cancelled by the user or system administrator. The job may or may not have been initiated. |
| CD | COMPLETED | Job has terminated all processes on all nodes with an exit code of zero. |
| CF | CONFIGURING | Job has been allocated resources, but are waiting for them to become ready for use (e.g. booting). **This can take up to 10 minutes**|
| CG | COMPLETING | Job is in the process of completing. Some processes on some nodes may still be active. |
| F | FAILED | Job terminated with non-zero exit code or other failure condition. |
| NF | NODE_FAIL | Job terminated due to failure of one or more allocated nodes. |
| PD | PENDING | Job is awaiting resource allocation. |
| R | RUNNING | Job currently has an allocation. |
| TO | TIMEOUT | Job terminated upon reaching its time limit. |

Another useful command is the `scontrol` command. This command can be used to show the details of a specific job or node.

```bash
scontrol show job <jobid> # Shows the details of a specific job
scontrol show node <nodeid> # Shows the details of a specific node
```

Finally, cancelling a job can be done with the `scancel` command.

```bash
scancel <jobid> # Cancels a specific job
scancel -u <username> # Cancels all jobs submitted by a specific user
```

### Submitting Jobs

Jobs can be submitted to Slurm in a variety of ways. The most common way is to submit a job script. A job script is a file that contains the commands that are to be executed by the job. The job script is submitted to Slurm using the `sbatch` command.

```bash
sbatch <jobscript> # Submits a job script to Slurm
```

The format of a job script is as follows:

```bash
#!/bin/bash
#SBATCH --partition=<partition> # The partition that the job will run on. This is not required as SLURM should be able to automatically determine the partition
#SBATCH --job-name=<jobname> # The name of the job
#BATCH --cpus-per-task=<cpus> # The number of CPUs that the job will use. This is not required as SLURM should be able to automatically determine the number of CPUs
#SBATCH --nodes=<nodes> # The number of nodes that the job will use
#SBATCH --ntasks=<tasks> # The number of tasks that job steps run within the allocation will launch a maximum of number tasks and to provide for sufficient resourcese. The default is one task per node, but note that the --cpus-per-task option will change this default.
#SBATCH --time=<time> # The amount of time that the job will run for
#SBATCH --output=<outputfile> # The file that the output of the job will be written to
#SBATCH --error=<errorfile> # The file that the error output of the job will be written to
```

#### Example Job Scripts

##### Job requesting one node and aditional memory

The default memory per allocated core is 1GB. If your calculations try to use more memory than what is allocated, Slurm automatically terminates your job. You should request a specific amount of memory in your job script if your calculations need more memory than the default. The example script below is requesting 100GB of memory (–mem=100G). Use one capital letter to abbreviate the unit of memory (K,M,G,T) with the --mem= option, as that is what Slurm expects to see.

```bash
#!/bin/bash
#SBATCH --nodes=1
#SBATCH --time=4:00:00
#SBATCH --job-name=MyJobName
#SBATCH --mem=100G
#SBATCH --partition=short
<commands to execute>
```

##### Job requesting one node with exclusive use of a node¶

If you need exclusive use of a node, such as when you have a job that has high I/O requirements, you can use the exclusive flag. The example script below specifies exclusive use of 1 node in the short partition for four hours.

```bash
#!/bin/bash
#SBATCH --nodes=1
#SBATCH --time=4:00:00
#SBATCH --job-name=MyJobName
#SBATCH --exclusive
#SBATCH --partition=short
<commands to execute>
```

##### Job requesting multiple nodes

If you need to use multiple nodes, you can specify the number of nodes in your job script. The example script below specifies 2 nodes in the short partition for four hours.

```bash
#!/bin/bash
#SBATCH --nodes=2
#SBATCH --time=4:00:00
#SBATCH --job-name=MyJobName
#SBATCH --partition=short
<commands to execute>
```


### To be added

For mounting the mount drive

```bash
#!/bin/sh
sudo sudo apt-get install nfs-common -y
sudo mkdir -p /mount/nfsshareslurm/nfs
sudo mount -t nfs nfsshareslurm.file.core.windows.net:/nfsshareslurm/nfs /mount/nfsshareslurm/nfs -o vers=4,minorversion=1,sec=sys
```
