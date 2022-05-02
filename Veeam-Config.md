https://calculator.veeam.com/vbr/ <br>
https://rps.dewin.me/
https://helpcenter.veeam.com/docs/backup/vsphere/users_roles.html?ver=110

## Veeam Backup Server
D:// 200 GB as QNAP with explicit connection to SCU-31

Orchestration of setup is performed by Veeam Backup Server.
After installation of VBS, SQL Database has to be connected (which user?) and connection to Veeam Agents + Veeam Backup Enterpise Manager.
If we wish to see backups status via Veeam backup Enterprise manager it has to bet up as physical PC
 
* Installation: `VeeamAvailabilitySuite_v11a_20220421`
* * download : [latest_version](https://www.veeam.com/download_add_packs/data-center-availability-suite/vas11/)
* File format: REFS, Allocation unit size: 64K (Windows)
* Initial setup:
* * 1 Full backup with 11 Incremental backups (store the delta only)
* * Possibility to restore to each backup point

### Steeps:
* Install Veeam Backup and Replication Console on appropriate Server.
This will act as orchestration for all solution. While installation is performed:
* add PC(Veeam Agent Computers) which has to backed up -> Inventory/Physical infrastructure/Individual computer/fill IP and credential to login
* * USER 

### Veeam Agent:
* Installation:
* * download [latest_version](https://www.veeam.com/windows-backup-download.html?ad=downloads)
* * centralized - is for the ones managed by Veeam backup Enterprise Manager / required license
* * decentralized - standalone - Free/No license required. Backup can be stored on local storage
Tips:
* Local PC (without connection to Veeam Backup Enterpise manager) can run on free version
