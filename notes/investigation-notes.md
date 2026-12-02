# Investigation Notes — Windows Performance Recorder Investigation

## 1. Investigation Overview

**Lab:** 152 — Windows Performance Recorder Investigation

**Objective:** Capture Windows performance telemetry using WPR, investigate the resulting ETL trace in WPA, and correlate observed process activity with a controlled PowerShell workload.

**Host:** DESKTOP-9MMM37V

**Workspace:** `C:\DFIR-Lab152`

**Primary evidence source:** WPR ETL trace

**Supporting sources:** Workload log, system baseline, trace metadata, SHA-256 hash, WPA analysis screenshots, and Wazuh search results.

## 2. Collection Configuration

| Item | Value |
|---|---|
| WPR profile | GeneralProfile |
| Recording mode | File mode |
| Trace filename | lab152-general-trace.etl |
| Trace directory | C:\DFIR-Lab152\traces |
| Analysis tool | Windows Performance Analyzer |
| Workload script | controlled-workload.ps1 |
| Workload executable | powershell.exe |

The recording was designed to cover the controlled workload execution.

Record the actual WPR start and stop timestamps from the console or other collection records.

## 3. Controlled Workload

The workload script was created at:

```text
C:\DFIR-Lab152\workload\controlled-workload.ps1
```

It was launched using:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\DFIR-Lab152\workload\controlled-workload.ps1"
```

The workload contains two main activity phases.

### CPU activity

A short mathematical loop runs for approximately 15 seconds.

The purpose is to create controlled CPU activity that can be examined in WPA.

### Disk activity

The script creates 50 small test files in:

```text
C:\DFIR-Lab152\workload\disk-test
```

The purpose is to generate file-system and disk-related activity during the recording.

The workload log is located at:

```text
C:\DFIR-Lab152\logs\workload-log.txt
```

It records the workload start, PID, CPU phase completion, disk phase completion, and finish time.

## 4. Process Identification in WPA

### CPU Usage (Sampled)

The expected process name for the controlled workload is:

```text
powershell.exe
```

The workload was launched through `powershell.exe`. The `.ps1` file is executed within that process and does not normally appear as an independent process.

The investigation should correlate:

- Process name: `powershell.exe`
- PID: value recorded in `workload-log.txt`
- Process activity: visible in WPA, if captured in the relevant graph
- Execution interval: workload start and finish timestamps

Other PowerShell processes may be present. The process name alone is not sufficient to identify the test instance.

### Evidence interpretation

A matching process name and PID within the expected time window support the identification of the workload process.

The correlation should be based on the PID, timestamps, and available process-lifetime information.

## 5. WPA Areas Examined

Record the actual results from the ETL. Do not fill in a finding merely because a graph is available.

### CPU Usage (Sampled)

Questions:

- Is `powershell.exe` visible?
- Is the workload PID visible or identifiable?
- Does the process activity overlap the workload execution window?
- Is CPU activity visible during the controlled loop?
- Are other processes active during the same interval?

**Observed findings:**

- Process name:
- PID:
- Relevant time range:
- CPU observations:
- Screenshot reference:

### Process and Thread Activity

Questions:

- Is process-lifetime information available?
- Can the workload PID be correlated with the workload log?
- Are thread or scheduling observations available?
- Are there other processes with activity during the same interval?

**Observed findings:**

- Process observations:
- Thread observations:
- PID correlation:
- Screenshot reference:

### Disk I/O

Questions:

- Is disk activity visible during the file-generation phase?
- Can activity be associated with the workload process?
- Is the relevant time range identifiable?
- Does the graph provide sufficient detail to identify individual files or operations?

**Observed findings:**

- Disk activity:
- Relevant time range:
- Process correlation:
- Screenshot reference:

### Other Graphs

Record observations only for graphs that were available and useful.

| Area | Availability | Finding |
|---|---|---|
| Memory | To be recorded | To be recorded |
| DPC activity | To be recorded | To be recorded |
| Interrupts | To be recorded | To be recorded |
| Context switches | To be recorded | To be recorded |
| Power activity | To be recorded | To be recorded |

## 6. Trace Integrity

Original trace:

```text
C:\DFIR-Lab152\traces\lab152-general-trace.etl
```

Record:

- File size:
- Creation time:
- Last-write time:
- SHA-256:
- Hash calculation timestamp:

The hash should be calculated from the original ETL after collection.

Do not replace the original trace with a converted or exported copy.

## 7. Wazuh Correlation

A search was proposed for Sysmon Event ID 1 using the following query:

```text
data.win.system.eventID: "1" AND data.win.eventdata.commandLine: *controlled-workload.ps1*
```

Suggested index pattern:

```text
wazuh-alerts-*
```

### Investigation purpose

The search is intended to identify a process-creation event where the command line contains the workload script name.

### Current evidence status

The available notes establish that the query was proposed, but do not establish that it returned a matching event.

Record the following after checking Wazuh:

- Index pattern used:
- Time range:
- Query used:
- Result count:
- Event timestamp:
- Event ID:
- Process image:
- Process ID:
- Command line:
- Agent name:
- Screenshot or exported event reference:

### Interpretation considerations

A Sysmon event may exist on the endpoint without appearing in `wazuh-alerts-*`. That index contains alert records, not necessarily every collected event.

If no result is returned, investigate whether:

1. Sysmon generated the event.
2. The Wazuh agent collected the relevant event channel.
3. The event was ingested by the manager.
4. A matching Wazuh rule generated an alert.
5. Raw event archives are enabled and indexed.
6. The correct index pattern and time range are selected.

Do not interpret an empty search result as proof that the process did not execute.

## 8. Evidence and Interpretation

### Confirmed from the lab procedure

- The controlled workload was designed to execute through `powershell.exe`.
- The script includes a CPU activity phase and a disk file-generation phase.
- The expected WPA process name is `powershell.exe`.
- The workload log is intended to provide the PID and execution timestamps.
- A Wazuh query was proposed to search for Sysmon Event ID 1 containing the script name.

### Requires verification from collected evidence

- Whether the ETL was successfully saved.
- Actual ETL file size and SHA-256.
- Whether the workload PID is visible in WPA.
- Whether CPU activity overlaps the workload execution.
- Whether disk activity overlaps file generation.
- Whether Wazuh returned a matching process-creation event.
- Whether the trace contains sufficient detail for deeper process or I/O analysis.

### Unknown or not established

- Whether the workload caused any broader system performance degradation.
- Whether any unrelated process was responsible for observed activity.
- Whether a missing Wazuh result indicates collection, forwarding, indexing, or alert-rule limitations.

## 9. Conclusion

The lab demonstrates a performance-tracing workflow using WPR and WPA. The controlled PowerShell workload provides a known execution window for examining CPU and disk activity.

The expected process name in WPA is `powershell.exe`, and the workload PID should be used to distinguish the test process from unrelated PowerShell instances.

The Wazuh process-creation search is a separate telemetry-validation task. Its result must be documented independently of the WPR analysis.

Final conclusions should be based on the actual ETL, workload log, WPA observations, and Wazuh event data.
