https://calculator.veeam.com/vbr/ <br>
https://rps.dewin.me/

## Veeam Backup Server
D:// 200 GB as QNAP with explicit connection to SCU-31

### 1st steep
* Installation: `VeeamAvailabilitySuite_v11a_20220421`
* * download : [latest_version](https://www.veeam.com/download_add_packs/data-center-availability-suite/vas11/)
* File format: REFS, Allocation unit size: 64K (Windows)
* Initial setup:
* * 1 Full backup with 11 Incremental backups (store the delta only)
* * Possibility to restore to each backup point

Veeam Agent:
* Installation:
* * download [latest_version](https://www.veeam.com/windows-backup-download.html?ad=downloads)
* * centralized - is for the ones managed by Veeam backup Enterprise Manager / required license
* * decentralized - standalone - Free/No license required. Backup can be stored on local storage
Tips:
* Local PC (without connection to Veeam Backup Enterpise manager) can run on free version
