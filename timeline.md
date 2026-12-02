# Timeline — Windows Performance Recorder Investigation

## Lab 152 — WPR and WPA Investigation

**Workspace:** `C:\DFIR-Lab152`

**Primary trace:** `lab152-general-trace.etl`

**Workload:** `controlled-workload.ps1`

**Expected workload process:** `powershell.exe`

This timeline describes the investigation sequence. Exact timestamps must be populated from the collection logs, WPR records, and trace evidence.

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

## Process Correlation

The expected process name in WPA's CPU Usage (Sampled) analysis is:

```text
powershell.exe
```

The PID recorded by the workload script should be used to identify the relevant PowerShell instance.

Other PowerShell processes may have existed during the recording. Do not merge their activity with the controlled workload without PID and timestamp correlation.

## Wazuh Search Timeline

A Wazuh Discover query was proposed to search for Sysmon Event ID 1 records containing the workload script name.

```text
data.win.system.eventID: "1" AND data.win.eventdata.commandLine: *controlled-workload.ps1*
```

The query result and its timestamp were not established in the available investigation notes. Add the actual result, query time, selected index pattern, and time range after verification.

## Timeline Interpretation

The timeline should be used to correlate:

- WPR recording boundaries
- Workload execution timestamps
- Process activity in WPA
- CPU activity during the controlled loop
- Disk activity during test-file creation
- Any relevant process-creation event found in Wazuh

A time overlap supports correlation but does not, by itself, establish causation.

## Final Timeline Status

The sequence of collection and investigation activities is documented. Exact timestamps, trace observations, and Wazuh results remain dependent on the original lab evidence.
