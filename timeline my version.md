# Timeline 
## Collection and Investigation Timeline

| Sequence | Activity | Evidence source | Timestamp |
|---:|---|---|---|
| 1 | Lab workspace created | Directory structure | Record actual time |
| 2 | System baseline collected | Baseline files | Record actual time |
| 3 | WPR profiles inspected | `wpr-profiles.txt` | Record actual time |
| 4 | Controlled workload script created | `controlled-workload.ps1` | Record actual time |
| 5 | WPR recording started | WPR console / recording notes | Record actual time |
| 6 | PowerShell workload started | `workload-log.txt` | Record actual time |
| 7 | CPU workload phase completed | `workload-log.txt` | Record actual time |
| 8 | Disk file-generation phase completed | `workload-log.txt` | Record actual time |
| 9 | PowerShell workload finished | `workload-log.txt` | Record actual time |
| 10 | WPR recording stopped | WPR console / recording notes | Record actual time |
| 11 | ETL trace saved | Trace file metadata | Record actual time |
| 12 | ETL hash calculated | `trace-hash.txt` | Record actual time |
| 13 | Trace opened in WPA | WPA analysis screenshots | Record actual time |
| 14 | CPU Usage (Sampled) examined | WPA screenshots / notes | Record actual time |
| 15 | Process and thread activity examined | WPA screenshots / notes | Record actual time |
| 16 | Disk activity examined | WPA screenshots / notes | Record actual time |
| 17 | Wazuh search attempted | Wazuh Discover | Record actual time |
| 18 | Investigation notes prepared | `investigation-summary.txt` | Record actual time |

## Workload Execution Details

The workload script was designed to perform the following phases:

| Phase | Activity | Expected process |
|---|---|---|
| 1 | Workload initialization and PID logging | `powershell.exe` |
| 2 | Approximately 15-second CPU loop | `powershell.exe` |
| 3 | Creation of 50 test files | `powershell.exe` |
| 4 | Workload completion and logging | `powershell.exe` |

Use the exact timestamps from the workload log when constructing the final event timeline.

