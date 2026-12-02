# Windows Performance Recorder Investigation

## Overview

This repository documents a hands-on Windows DFIR lab focused on collecting and examining system performance telemetry using Windows Performance Recorder (WPR) and Windows Performance Analyzer (WPA).

The investigation uses Event Tracing for Windows (ETW) to capture a time-bounded view of system activity. A controlled PowerShell workload is used to generate CPU and disk activity during the recording. The resulting ETL trace is then examined in WPA.

The lab also explores whether relevant process-creation telemetry can be located in Wazuh and how to distinguish performance-trace evidence from security-event evidence.

## Objectives

- Understand the role of WPR and WPA in Windows performance investigations.
- Capture an ETW-based performance trace using WPR.
- Generate controlled CPU and disk activity during the recording.
- Examine CPU usage, process activity, and disk I/O in WPA.
- Correlate the workload process with its PID and execution timestamps.
- Preserve the ETL trace and calculate its SHA-256 hash.
- Explore Wazuh visibility for the workload's process-creation event.
- Document evidence, observations, limitations, and unresolved questions.

## Lab Environment

| Component | Details |
|---|---|
| Operating system | Windows 11 Pro |
| Host | DESKTOP-9MMM37V |
| Shell | PowerShell 7 |
| Recording utility | Windows Performance Recorder |
| Analysis utility | Windows Performance Analyzer |
| Trace format | ETL |
| WPR profile | GeneralProfile |
| Recording mode | File mode |
| Lab directory | `C:\DFIR-Lab152` |

The actual WPR version, WPA version, Windows build, trace size, and trace hash should be recorded from the lab system rather than assumed.

## Investigation Scenario

A Windows workstation experiences a period of noticeable resource activity. The investigator wants to understand what was happening during a controlled test window.

A PowerShell workload is executed while WPR records system activity. The workload performs a short CPU-intensive loop and creates a set of test files. The resulting trace is examined in WPA to identify activity during the known execution window.

The investigation also considers whether the PowerShell process-creation event is visible through the configured Wazuh data sources.

## Lab Workflow

1. Create the investigation workspace.
2. Record system and process baseline information.
3. Verify WPR availability and inspect installed recording profiles.
4. Create a controlled PowerShell workload.
5. Start WPR using `GeneralProfile` in file mode.
6. Execute the workload while recording is active.
7. Stop the recording and save the ETL file.
8. Verify the trace file and calculate its SHA-256 hash.
9. Open the ETL file in WPA.
10. Examine CPU Usage (Sampled), process/thread activity, and disk I/O graphs where available.
11. Correlate WPA observations with the workload log and PID.
12. Check Wazuh for relevant process-creation telemetry.
13. Document findings and limitations.

## Important Process Identification Finding

The controlled workload was launched using `powershell.exe`:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\DFIR-Lab152\workload\controlled-workload.ps1"
```

Therefore, in WPA's **CPU Usage (Sampled)** view, the expected process name is:

```text
powershell.exe
```

The script name is not expected to appear as a separate process. The script executes within the PowerShell process.

The PID recorded by the workload log should be used to distinguish the test process from other PowerShell instances.

## Wazuh Investigation

The following Discover query was proposed to search for a Sysmon process-creation event whose command line contains the workload script name:

```text
data.win.system.eventID: "1" AND data.win.eventdata.commandLine: *controlled-workload.ps1*
```

Suggested index pattern:

```text
wazuh-alerts-*
```

This query is a search attempt, not a confirmed detection result. A matching event was not established in the available lab notes.

A Sysmon event may not appear in the alerts index if it does not generate a Wazuh alert. Archive visibility also depends on archive collection, indexing, and the availability of the relevant index.

## Local Evidence Structure

```text
C:\DFIR-Lab152
│
├── baseline
├── traces
│   └── lab152-general-trace.etl
│
├── workload
│   ├── controlled-workload.ps1
│   └── disk-test
│
├── parsed
│
├── evidence
│   ├── trace-hash.txt
│   ├── workload-script-hash.txt
│   └── screenshots
│
├── reports
│   └── investigation-summary.txt
│
└── logs
    ├── workload-log.txt
    └── trace-metadata.txt
```

## Evidence Handling

The original ETL trace should be preserved without modification.

Record the following:

- Original trace path
- File size
- Creation and last-write timestamps
- SHA-256 hash
- WPR profile and recording mode
- Recording start and stop times
- Workload PID and execution timestamps
- WPA screenshots and relevant observations

Any converted or exported data should be stored separately from the original trace.

## Investigation Principles

- A process appearing in a CPU graph is evidence of recorded activity, not proof of malicious behavior.
- A PID should be correlated with process lifetime and timestamps.
- CPU or disk activity should be interpreted within the recording window.
- A missing Wazuh alert does not by itself prove that the underlying Windows event was never generated.
- Conclusions must distinguish confirmed observations from assumptions and unresolved questions.

## Status

The lab procedure and expected process identification are documented. Exact trace measurements, timestamps, hash values, WPA observations, and Wazuh query results must be populated from the collected evidence.

## Disclaimer

This lab is intended for controlled learning and defensive investigation in an authorized environment. The workload is designed to generate limited test activity and should not be used to create artificial system instability.
