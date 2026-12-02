# windows-performance-recorder-investigation
## Overview
### 1. Introduction

Windows Performance Recorder (WPR) is a Windows performance diagnostic utility used to collect detailed system activity. It records telemetry through Event Tracing for Windows (ETW), allowing investigators and administrators to examine what was happening on a system during a specific period.

WPR is useful when investigating performance behavior such as high CPU utilization, unexpected disk activity, scheduling activity, and other operating-system operations.

In this lab, WPR is used to capture a controlled performance trace while a PowerShell workload generates CPU and disk activity.

### 2. Event Tracing for Windows (ETW)

Event Tracing for Windows is a Windows tracing framework that allows operating-system components and applications to generate event data.

ETW uses providers to generate events, sessions to collect them, and consumers or analysis tools to process the resulting information.

WPR uses ETW to collect performance telemetry and save it as a trace file.

An ETW trace can provide information about system activity that may not be apparent from ordinary application logs.

### 3. Windows Performance Recorder (WPR)

WPR is the collection component of the Windows Performance Toolkit.

It can use predefined recording profiles to collect specific categories of performance information.

Examples of areas that may be represented in a performance trace include:

- CPU activity
- Process and thread activity
- Context switches
- Disk I/O
- Memory-related activity
- Interrupts and Deferred Procedure Calls
- Other operating-system performance events

The actual information available depends on the profile, recording configuration, and activity captured.

For this lab, the selected profile is:

```text
GeneralProfile
```

The recording is started in file mode:

```powershell
wpr.exe -start GeneralProfile -filemode
```

### 4. Windows Performance Analyzer (WPA)

Windows Performance Analyzer is the analysis component used to open and examine ETW performance traces.

WPA provides graphs and tables that help an investigator examine system activity over time.

Relevant areas for this lab include:

- CPU Usage (Sampled)
- Process and thread activity
- Disk and storage activity
- Memory-related graphs
- Context switches
- DPC and interrupt activity, where available

WPA allows the analyst to select a time range, inspect available process information, and compare activity across different performance areas.

### 5. ETL Trace Files

WPR saves its collected trace data in an Event Trace Log (ETL) file.

The ETL file is the primary evidence artifact in this investigation.

It should be preserved in its original form, and its SHA-256 hash should be recorded to support integrity verification.

The ETL should be analyzed with WPA. Converting it into another format is not a prerequisite for normal WPA analysis.

### 6. Controlled Workload

A controlled workload provides a known activity pattern that can be compared with the recorded telemetry.

The Lab 152 PowerShell workload contains two principal phases.

#### CPU phase

A short mathematical loop runs for approximately 15 seconds.

This creates controlled CPU activity that can be examined in WPA.

#### Disk phase

The script creates 50 small test files.

This creates file-generation activity that can be compared with disk-related trace information.

The script logs its start, PID, phase completion, and end timestamps.

### 7. Process Identification in WPA

The workload is launched through the PowerShell executable:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\DFIR-Lab152\workload\controlled-workload.ps1"
```

For that reason, the process name expected in WPA is:

```text
powershell.exe
```

The `.ps1` file is executed inside the PowerShell process. It is not expected to appear as a separate process.

The workload PID should be correlated with WPA's process information and the workload log.

Other PowerShell sessions may be running at the same time, so process name alone is not sufficient for identification.

### 8. WPR and Security Monitoring

WPR and WPA are performance investigation tools. They are not substitutes for endpoint security monitoring.

Their roles differ:

| Source | Primary purpose |
|---|---|
| WPR | Capture detailed performance and system activity |
| WPA | Analyze ETW performance traces |
| Sysmon | Generate security-relevant Windows telemetry |
| Windows Event Logs | Record operating-system and application events |
| Wazuh | Collect, analyze, and alert on configured endpoint telemetry |

WPR can help explain system behavior, while Sysmon and Wazuh can provide complementary security-event context.

### 9. Wazuh Correlation

A process-creation search may be used to look for the PowerShell execution in Wazuh.

The Lab 152 search attempt was:

```text
data.win.system.eventID: "1" AND data.win.eventdata.commandLine: *controlled-workload.ps1*
```

The proposed index pattern was:

```text
wazuh-alerts-*
```

A missing result must be interpreted carefully. An event can be generated on the endpoint without creating a record in the alert index. Collection, forwarding, event filtering, rule matching, and indexing all affect what is available in Wazuh.

### 10. Forensic Interpretation

Performance traces provide evidence of activity during a recorded time window. They do not automatically explain why an activity occurred.

For example:

- CPU usage indicates recorded processor activity.
- A process name identifies an executable, but not its intent.
- Disk activity indicates storage operations, but does not automatically establish suspicious file behavior.
- A matching timestamp supports temporal correlation, but does not independently prove causation.

The investigator must correlate process identity, timestamps, trace observations, and supporting evidence before reaching a conclusion.

### 11. Lab Takeaway

WPR captures ETW-based performance telemetry, ETL preserves the recorded trace, and WPA provides the interface for examining the collected activity.

In Lab 152, the controlled PowerShell workload provides a known execution window. The expected process name in WPA is `powershell.exe`, and the workload PID and timestamps are essential for identifying the correct process instance.

The central lesson is to collect performance evidence systematically, preserve the original trace, and distinguish observed activity from conclusions about its cause.

This repository documents a hands-on Windows DFIR lab focused on collecting and examining system performance telemetry using Windows Performance Recorder (WPR) and Windows Performance Analyzer (WPA).

The investigation uses Event Tracing for Windows (ETW) to capture a time-bounded view of system activity. A controlled PowerShell workload is used to generate CPU and disk activity during the recording. The resulting ETL trace is then examined in WPA.

The lab also explores whether relevant process-creation telemetry can be located in Wazuh and how to distinguish performance-trace evidence from security-event evidence.

## Lab Objectives

### Primary Objectives

By completing Lab 152, the investigator should be able to:

1. **Understand Windows Performance Recorder**

   Explain the purpose of WPR and how it uses Event Tracing for Windows (ETW) to collect system performance telemetry.

2. **Understand WPR Recording Profiles**

   Identify available recording profiles and understand how the selected profile influences the information collected.

3. **Capture a Performance Trace**

   Start a WPR recording using `GeneralProfile` in file mode, execute controlled activity during the recording, and save the resulting ETL file.

4. **Generate Controlled System Activity**

   Execute a PowerShell workload that produces a short CPU-intensive phase and a controlled file-generation phase.

5. **Investigate CPU Activity**

   Use WPA's CPU Usage (Sampled) analysis to examine process-level CPU activity and investigate whether the controlled workload is visible during its execution window.

6. **Identify the Workload Process**

   Recognize that the workload script executes within `powershell.exe`. Use its recorded PID and timestamps to distinguish the test process from other PowerShell instances.

7. **Examine Process and Thread Activity**

   Investigate available process-lifetime, thread, and scheduling information in WPA and correlate it with the workload log.

8. **Examine Disk Activity**

   Review available disk or storage-related graphs and determine whether recorded activity overlaps with the controlled file-generation phase.

9. **Preserve Trace Evidence**

   Record ETL metadata, calculate the SHA-256 hash, and maintain the original trace separately from any exported or converted data.

10. **Correlate Independent Evidence Sources**

    Compare WPR recording boundaries, workload timestamps, WPA observations, and relevant Wazuh telemetry where available.

11. **Evaluate Wazuh Visibility**

    Investigate whether the PowerShell process-creation activity is visible in Wazuh and understand the difference between endpoint-generated events and alert-index records.

12. **Document Findings and Limitations**

    Prepare an investigation record that distinguishes confirmed observations, plausible interpretations, and unknown or unverified details.

### Expected Competencies

At the end of the exercise, the investigator should be able to explain the collection-to-analysis workflow, identify the expected PowerShell workload process in WPA, perform basic timestamp correlation, preserve the ETL artifact, and explain why performance activity alone does not establish malicious behavior.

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

