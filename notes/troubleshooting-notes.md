# Troubleshooting Notes — Windows Performance Recorder Investigation

## 1. WPR Command Not Found

### Symptom

PowerShell reports that `wpr.exe` cannot be found or is not recognized.

### Checks

```powershell
Get-Command wpr.exe -ErrorAction SilentlyContinue
```

```powershell
where.exe wpr.exe
```

### Resolution approach

- Verify that the Windows Performance Recorder component is available on the system.
- Check whether the executable is accessible through the system PATH.
- Run the command from an elevated terminal where required.
- Do not assume that WPA is installed merely because WPR is available.

## 2. WPR Recording Does Not Start

### Command used

```powershell
wpr.exe -start GeneralProfile -filemode
```

### Checks

```powershell
wpr.exe -profiles
```

```powershell
wpr.exe -status
```

### Resolution approach

- Confirm that the requested profile exists.
- Verify that the terminal is running with appropriate privileges.
- Check whether another recording is already active.
- Review the exact error returned by WPR before retrying.
- Do not repeatedly start or cancel recordings without checking the current WPR status.

## 3. WPR Cannot Save the ETL File

### Command used

```powershell
wpr.exe -stop "C:\DFIR-Lab152\traces\lab152-general-trace.etl" "Lab 152 controlled CPU and disk activity investigation"
```

### Checks

```powershell
Test-Path "C:\DFIR-Lab152\traces"
```

```powershell
Get-ChildItem "C:\DFIR-Lab152\traces" -Force
```

### Resolution approach

- Confirm that the destination directory exists.
- Verify that the terminal has permission to write to the destination.
- Check for an existing WPR recording before attempting another stop.
- Preserve any existing ETL file rather than overwriting it without documentation.
- Confirm the resulting file exists and has a non-zero size.

## 4. Workload Process Name Not Visible as Expected

### Observation

The workload was launched with:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\DFIR-Lab152\workload\controlled-workload.ps1"
```

### Expected process name

```text
powershell.exe
```

The PowerShell script executes inside the PowerShell process. The script filename is not expected to appear as a separate process name.

### Resolution approach

- Search for `powershell.exe` in the WPA process column.
- Compare the displayed PID with the PID in `workload-log.txt`.
- Check the command line or process-lifetime information if available.
- Use the workload timestamps to distinguish the test process from other PowerShell instances.

Do not identify a process using its name alone.

## 5. Multiple PowerShell Processes in WPA

### Symptom

Several instances of `powershell.exe` appear in CPU Usage (Sampled).

### Cause

The system may have background PowerShell sessions, administrative shells, scheduled tasks, or other scripts running.

### Resolution approach

Use the PID recorded in:

```text
C:\DFIR-Lab152\logs\workload-log.txt
```

Correlate the PID with the relevant time interval and process-lifetime information.

A matching executable name without PID and timestamp correlation is insufficient to identify the workload instance.

## 6. CPU Usage (Sampled) Does Not Show the Workload Clearly

### Possible causes

- The graph is displaying a different time interval.
- The workload process is not selected or expanded.
- The recording began after the workload started.
- The recording ended before the workload completed.
- The process activity is too brief or sparse to be prominent in sampled data.
- The trace does not contain the expected information.

### Resolution approach

- Confirm the WPR start and stop times.
- Compare them with the workload log.
- Inspect the correct process and PID.
- Zoom into the workload execution interval.
- Confirm that the CPU graph contains usable data before drawing a conclusion.

## 7. Disk I/O Activity Is Not Clearly Attributed

### Symptom

Disk activity appears, but WPA does not clearly associate the activity with the test process or individual files.

### Resolution approach

- Check whether the selected graph provides process attribution.
- Examine the workload execution timestamps.
- Check whether the disk activity overlaps the file-generation phase.
- Review available storage-related tables and columns.
- Document what the trace actually exposes.

Do not assume that every file creation will be identifiable from every disk-related graph.

## 8. WPA Is Not Installed

### Symptom

The ETL file exists, but the system does not have Windows Performance Analyzer available.

### Resolution approach

Install the Windows Performance Toolkit component through the Windows ADK installation process.

After installation, locate WPA through Windows Search or its installation directory.

WPR and WPA are separate tools. Availability of one does not guarantee availability of the other.

## 9. ETL File Does Not Open in WPA

### Checks

```powershell
Get-Item "C:\DFIR-Lab152\traces\lab152-general-trace.etl" |
    Select-Object FullName, Length, CreationTime, LastWriteTime
```

### Resolution approach

- Confirm that the file exists and has a non-zero size.
- Confirm that the WPR recording was stopped normally.
- Check the error shown by WPA.
- Preserve the original trace before attempting additional analysis.
- Do not assume that converting the ETL to XML is required for WPA.

## 10. Wazuh Query Returns No Results

### Query attempted

```text
data.win.system.eventID: "1" AND data.win.eventdata.commandLine: *controlled-workload.ps1*
```

### Suggested index pattern

```text
wazuh-alerts-*
```

### Important distinction

The query targets a Sysmon process-creation event, but `wazuh-alerts-*` is an alert-oriented index. A Windows event may have been generated without producing a corresponding Wazuh alert.

### Checks

1. Confirm that Sysmon Event ID 1 exists on the Windows endpoint.
2. Verify that the Wazuh agent collects the relevant Sysmon event channel.
3. Check whether the event reached the Wazuh manager.
4. Check whether a Wazuh rule generated an alert.
5. Verify the Discover index pattern.
6. Set the time picker to the actual workload execution window.
7. Verify the field names using a known event from the same data source.
8. Check whether raw event archives are enabled and whether their index is available.

### Interpretation

An empty result does not prove that the PowerShell process did not execute.

The query's actual result must be documented after testing. Do not record a successful Wazuh detection unless a matching event is visible.

## 11. Timestamp Correlation Problems

### Possible causes

- Windows local time and trace timestamps use different time-zone representations.
- The workload log and WPA display different timestamp formats.
- The selected WPA time range does not include the workload.
- A timestamp was copied incorrectly.

### Resolution approach

- Record the time-zone offset with collection timestamps.
- Compare the WPR recording interval with the workload log.
- Use the same time reference when documenting the timeline.
- Avoid claiming exact event ordering when the timestamp precision does not support it.

## 12. Evidence Integrity

### Checks

```powershell
Get-FileHash "C:\DFIR-Lab152\traces\lab152-general-trace.etl" -Algorithm SHA256
```

### Resolution approach

- Preserve the original ETL file.
- Calculate and record its SHA-256 hash.
- Keep converted files separate from the original.
- Recalculate the hash if the original trace is copied to another location.
- Document any change in file size or hash.

## Troubleshooting Principle

Troubleshooting should begin with the exact error, command output, and current system state.

Avoid changing multiple variables at once. Validate the result of each corrective step before proceeding.
