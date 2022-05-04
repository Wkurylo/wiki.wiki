# Backup and disaster recovery - PoC

## General
* Veeam Backup/VBS is an orchestration tool for all of the components. <br>
* License : same license file for VBS and VB Enterprise Manager <br>
* Installation of VBS and VBEM on C:// <br>
* Installation of SQL Express on C:// <br>
  * on SQL we save datalogs of job performed and config file (with all VBS installation data)

![image](https://user-images.githubusercontent.com/24981564/166416410-186adc65-147f-4d53-b2eb-13bd0e0b9486.png)

## How to deploy (steps)

First steep is installation of VBS , ALWAYS.
From that point following components has to be connected:

* SQL Database
  * If standalone : prepare user with privilege's
  * use SQL Express which is going to be created while installation of the VBS.
* Veeam Agents - as Protection Group
* Veeam Backup Enterprise Manager with SQL (stand alone or express) - Webservice with metadata of all backups done (not storing actual restore points)

## Veeam Backup/VBS

* Installation: `VeeamAvailabilitySuite_v11a_20220421`
  * download : [latest_version](https://www.veeam.com/download_add_packs/data-center-availability-suite/vas11/)
* Repo for backups (D:// 200GB) with data format:  REFS, Allocation unit size: 64K (Windows)
* Mount unziped file, than navigate to Setup
* Initial setup:

## Short term retention policy vs Long term retention policy (GFS)
* ST: max storage <2 - 999> retention points/days
* GFS will create Full Synthetic or Active Backup with flag GFS - independent backup chain.

## Short-Term Retention Policy
[Short-Term Retention Policy](https://helpcenter.veeam.com/docs/backup/vsphere/backup_copy_simple_retention.html?ver=110)

   * 1 Full backup with 11 Incremental backups (store the delta only)
   * Full backup - first backup after job being activated & fist Sunday of January
   * Incremental - Every first Sunday of Month
NOTE : If new Full backup has been created, all previous ones are going to be deleted.
  * Possibility to restore to each backup point

**Full backup**: backup is being performed on actual PC utilizing RAM and CPU of Veeam Agent.

**Incremental backup**: backing up ONLY the files which has been modified or added after Full backup being done. Less RAM and CPU is being utilized of Veeam Agent.

**Synthetic backup**: Backup is done by VBS with merging LAST Full backup with incremental backups(delta's) OR last synthetic with incremental backups(deltas). Synthetic do not utilize RAM or CPU of Veeam Agent but ... as is done by merging file ... the file corruption can happen.  

![image](https://user-images.githubusercontent.com/24981564/166637510-974231a5-d106-4a61-af17-c16d8a199308.png)

## Long-Term Retention Policy (GFS)
[Long-Term Retention Policy (GFS)](https://helpcenter.veeam.com/docs/backup/vsphere/backup_copy_gfs.html?ver=110)

![image](https://user-images.githubusercontent.com/24981564/166637668-4e061f85-b4e2-49a7-a006-81310c3443be.png)
![image](https://user-images.githubusercontent.com/24981564/166637706-dfcfa136-5992-47f8-b441-51ea9d4acbb6.png)

To set this up, navigate to Advanced and select of GPS shall be Synthetic or Active and select when shall it be done.
This is going to create additional backup chain with flag GFS (without incremental - just standalone Full Backup)

![image](https://user-images.githubusercontent.com/24981564/166642695-9d2d849c-905e-4ab8-9037-03c59deffdc8.png)


## Adding additional Backup Repository for repos

We are going to use Linux Repository

> Setup Linux server (Ubuntu)
  * as per external PDF instruction "Linux Hardened Repo".  DONOT disable SSH before attaching repo in VBS
> Backup Infrastructure > Backup Repositories > Add Repository (Left - Top icon)

# **?? How to Add backup Job / backup Disk**

![image](https://user-images.githubusercontent.com/24981564/166433545-23841d58-db25-4aca-ab8f-ded86247ec24.png)


## Redundancy and restore

* Backups and restore points are being saved in "Backup Repositories" specified in VBS

![image](https://user-images.githubusercontent.com/24981564/166429475-8240d943-38aa-443b-b4af-0a9a700db8fa.png)

* Configuration of VBS is stored in configfile in "Backup Repositories" specified in VBS with password for encryption of the file
* Select top left icon and select "Configuration backup"

![image](https://user-images.githubusercontent.com/24981564/166429621-b1fc807b-e251-4d15-bf56-64d58f92dfcd.png)
![image](https://user-images.githubusercontent.com/24981564/166429653-53877486-bd03-4aaa-8f4a-5cbf59e5404f.png)

* If you wish to store config file in other location (for restore). You have to take the file manually and save it somewhere <br>
NOTE! No posibility to save this file automatically on OneDrive, etc (for time being...)

![image](https://user-images.githubusercontent.com/24981564/166429747-87e43054-7bc4-437a-9f65-ccad34bf24af.png)

**Path to file**: D:\Backup\VeeamConfigBackup\SRV-SH-SCU-31

### Restoring configuration of VBS (all passwords, protection groups, jobs:
* Install VBS on new Boat
* attach SQL (SQL Express)
* go to Configuration backup (top left icon) and select "**Restore the configuration backup to this Server**". Specify the path to configfile and put password  you setup while creating configfile

![image](https://user-images.githubusercontent.com/24981564/166429621-b1fc807b-e251-4d15-bf56-64d58f92dfcd.png)
![image](https://user-images.githubusercontent.com/24981564/166429653-53877486-bd03-4aaa-8f4a-5cbf59e5404f.png)


## Veeam Agents (Windows)

* add PC(Veeam Agent Computers) which has to backed up -> Inventory/Physical infrastructure/Individual computer/fill IP and credential to login

![image](https://user-images.githubusercontent.com/24981564/166246619-438f34bb-ddd8-46c8-b010-e07644dbffa1.png)

<br> **Installation via VBS** <br>
* Type > Individual computers
* Computers > add by IP with username/passwords -> with Administrator privilege's // USER
* Options > rescan protection group (ping....) // Distribution server (out VBS) // Advanced and set "Limit bandwidth to 50 MB/s")

<br> **Installation manually on PC's** <br>
* Inventory > select the group in Physical Infrastructure

![image](https://user-images.githubusercontent.com/24981564/166426258-9ae96b8a-2f7e-4571-b332-b1a183a79611.png)

* Right click > Properties
* Type > Computers with pre-installed agents

![image](https://user-images.githubusercontent.com/24981564/166426369-03857976-fd5f-43cc-9e21-4deddbdd6ca1.png)

* Packages > select "Microsoft Windows package" and destination folder to save installation file (e.g C://temp)

![image](https://user-images.githubusercontent.com/24981564/166426599-7f07e204-c35a-415b-975b-93c574cd2c6e.png)

* Advcanced > Limit bandwidth consumption to 50 Mb/s

![image](https://user-images.githubusercontent.com/24981564/166426708-04c3f8a0-8107-4801-82a3-3befdaa06fbd.png)

* Files are being generated and saved in C://temp
* Install generated files on host as per readme (generated with exe files)

<br> **Installation standalone version:** <br>
* download [latest_version](https://www.veeam.com/windows-endpoint-server-backup-free.html?ad=downloads)
* This is decentralized/standalone version - No license required. Backup can be stored on local storage, only.

## Jobs setup in VBS

![image](https://user-images.githubusercontent.com/24981564/166248422-acc08a1f-5f25-425c-a288-b167d56e8df8.png)

* Job Mode > Server // managed by backup server
* Computers > choose Group created before of "Add" with IP/username/password (Administrator privilege's of the user)
* backup Mode > Entire Computer
* storage > retention: 12 / restore point
  * Advanced: backup: create active full backup automatically : 1 per year

![image](https://user-images.githubusercontent.com/24981564/166250043-915f6c44-8de4-4657-abd9-2e02c2165661.png)
![image](https://user-images.githubusercontent.com/24981564/166250125-77d9df11-e711-4518-a545-27773d42d36c.png)
![image](https://user-images.githubusercontent.com/24981564/166250191-8de5744b-6163-42aa-8a79-d9a0219253ac.png)
![image](https://user-images.githubusercontent.com/24981564/166250293-0953e2e1-82fb-4867-8d9a-d4a013332fc8.png)
![image](https://user-images.githubusercontent.com/24981564/166250359-ec9bc5f7-ecdd-496c-8470-a2b25ff2e16f.png)

* Schedule > Monthly, first Sunday of Month -> for one of these 12

![image](https://user-images.githubusercontent.com/24981564/166250427-24732eb3-0bc4-4971-bf81-8983cfe2de4f.png)

## Veeam Backup Enterprise Manager (Windows)

* Installation: `VeeamAvailabilitySuite_v11a_20220421`
  * download : [latest_version](https://www.veeam.com/download_add_packs/data-center-availability-suite/vas11/)
* File format of storage: REFS, Allocation unit size: 64K (Windows)
* Mount unzipped file, than navigate to Setup

### Setting up
https://host_name:9443/!configuration

1. Add Backup Server with IP of VBS and username of Windows account

![image](https://user-images.githubusercontent.com/24981564/166444715-aef9a1de-db42-479e-ab75-4b3a4eaed129.png)

### Troubleshooting
* netstat -a | findstr LISTENING // check port which the PC is listening to
* ncat -l 9392 // to check the traffic coming on port 9392



## **Tips:**

* Local PC (without connection to Veeam Backup Enterpise Manager) can run on free version of Veeam
* VBS -> can push installation of Veeam Agents or generate Veem Agents installation packages with instruction
* IF you run Veeam Agent on standalone PC (without connection to VBEManager) have to use exe file form veeam webside
* logs check of firewall `Get-Content "C:\Windows\System32\LogFiles\Firewall\pfirewall.log" -Wait | Select-String 10.204.6.1`
* **LOGS**: C:\ProgramData\Veeam\Backup\Agent_Backup_Job_OT <br>
  * logs check in CMD `Get-Content "C:\ProgramData\Veeam\Backup\Agent_Backup_Job_OT\10.204.6.1\Task.10.204.6.1.log" -Wait`

## **Boat installation:**

* Have on stick `VeeamAvailabilitySuite_v11a_20220421` available (10GB)
* Have on stick Veeam Agent for standalone PC's
* license file generated

## **TODO:**

* Create Backups of set protection Group (10005)
* Install Veeam on Veeam Backup Enterprise manager (2166)
 * check backup status
* Install Veeam Linux Repository Server
* **SIMULATION**: Install Veeam Backup and Replication Console on my PC and connect with VBR with ETO (Veeam Backup Operator) user name
 * Roles : https://helpcenter.veeam.com/docs/backup/vsphere/users_roles.html?ver=110
* How to restore PC with Veeam
* Copy of JOB to Linux repo
@ What is that settings:
![image](https://user-images.githubusercontent.com/24981564/166468693-9374ed66-a286-4628-aa50-23f4630023bd.png)


## **Performed:**

* Installation and setup of VBS
  * Protection Group with connection test -> port 10005 from Veeam Agents to VBS blocked
* Setup of SQL Express database with VBS

## **Resources:**
https://calculator.veeam.com/vbr/ <br>
https://rps.dewin.me/ <br>
https://helpcenter.veeam.com/docs/backup/vsphere/users_roles.html?ver=110 <br>
https://www.veeam.com/kb1932 <br>
