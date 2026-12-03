# STM32CubeIDE 2.3.0 — J-Link Target Remains Halted After Programming

## Overview

This document describes a workaround for an issue encountered when programming an STM32 microcontroller using SEGGER J-Link with STM32CubeIDE 2.3.0.

When using the **Run** command, firmware is successfully programmed and verified, but the target CPU remains halted after the GDB client disconnects. Normally, the firmware should execute without requiring a manual hardware reset.

The confirmed workaround is to launch the J-Link GDB server independently of STM32CubeIDE and configure the IDE to connect to it as a remote GDB server.

**Recommended solution:** Automatically launch the external GDB server using Windows Task Scheduler and a CubeIDE pre-build command. This has been verified by programming a blank NUCLEO-G491RE and confirming that the firmware runs afterward without a manual reset.

## Prerequisites

Before configuring the workaround:

- Install STM32CubeIDE 2.3.0.
- Download and install the [SEGGER J-Link Software and Documentation Pack](https://www.segger.com/downloads/jlink/) for Windows.
- Connect your SEGGER J-Link probe to the target and ensure that the probe is recognized by Windows.
- Ensure that Windows Task Scheduler is available and that you can create a scheduled task.

The standalone SEGGER installation is recommended as part of the setup. The confirmed workaround below uses `JLinkGDBServerCL.exe` bundled with STM32CubeIDE 2.3.0 (V9.78); a separate SEGGER installation has not been independently established as necessary. If you use the standalone GDB server instead, adjust the executable path in the commands accordingly and keep its matching DLLs together. That alternative executable has not been verified in this test.

## Tested environment

| Component | Version / Model |
| --- | --- |
| IDE | STM32CubeIDE 2.3.0 |
| GDB server | SEGGER J-Link GDB Server V9.78 |
| J-Link DLL | V9.78 |
| Debug probe | SEGGER J-Link Plus V13 |
| Development board | NUCLEO-G491RE |
| Target MCU | STM32G491RE |
| Interface | SWD |
| SWD speed | 4000 kHz |
| Operating system | Windows 11 |

Other STM32 devices and J-Link versions may be affected, but have not been verified by this test.

## Symptoms

- Firmware downloads and verifies successfully.
- The target CPU starts executing briefly.
- The debugger subsequently requests that the CPU halt.
- GDB disconnects, but the target remains halted.
- A manual reset is required to start the firmware.

An example of the problematic GDB server output is:

```text
Starting target CPU...
GDB closed TCP/IP connection (Socket 1560)
Debugger requested to halt target...
...Target halted
GDB closed TCP/IP connection (Socket 1596)
```

In unsuccessful tests, the following shutdown messages were missing or incomplete:

```text
Restoring target state and closing J-Link connection...
Shutting down...
```

The observed behavior suggests a problem with the GDB server shutdown or its interaction with the IDE's process lifecycle. The exact root cause has not been established.

## Configure STM32CubeIDE

Open **Run > Run Configurations**, select the applicable STM32 launch configuration, and open the **Debugger** tab.

| Setting | Value |
| --- | --- |
| Autostart local GDB server | Not selected |
| Connect to remote GDB server | Selected |
| Host | `127.0.0.1` |
| Port | `2331` |
| Enable live expressions | Checked |
| Use J-Link script file | Unchecked |
| Verify flash download | Checked |

Although the server runs on the same computer, it is treated as a remote server because the IDE does not launch it.

## Automatic startup using Windows Task Scheduler (confirmed working)

> **Status: Confirmed working.** Both manual startup and automatic startup using Windows Task Scheduler have been verified on the tested setup. A blank NUCLEO-G491RE was successfully programmed and the firmware ran automatically afterward.

Starting the GDB server directly from a CubeIDE pre-build batch file caused build blocking or connection failures in earlier tests. Windows Task Scheduler provides a way to launch the server independently of the IDE's build process.

### Step 1 — Create a scheduled task

Open Command Prompt as Administrator and execute the following one-time command:

```cmd
schtasks /create /tn "STM32_JLink_GDB" /tr "C:\ST\STM32CubeIDE_2.3.0\STM32CubeIDE\plugins\com.st.stm32cube.ide.mcu.externaltools.jlink.win32_2.5.500.202609210859\tools\bin\JLinkGDBServerCL.exe -port 2331 -s -device STM32G491RE -endian little -speed 4000 -if swd -vd" /sc ONCE /st 00:00 /it /f
```

Adjust the executable path and target MCU for your installation. The midnight trigger is a placeholder used by the tested command; the task is normally started on demand by the pre-build batch file. Note that the task has a time-based trigger, so it may also run at its scheduled time if that trigger is still pending. The `/f` option replaces an existing task with the same name.

### Step 2 — Create the pre-build batch file

Create `Start_JLink_GDB.bat` in the project root:

```bat
@echo off
setlocal

REM Check if GDB server is already listening
netstat -ano -p TCP | findstr /R /C:":2331 .*LISTENING" >nul

if not errorlevel 1 (
    echo J-Link GDB Server already running.
    exit /b 0
)

echo Starting external J-Link GDB Server...

schtasks /run /tn "STM32_JLink_GDB"

if errorlevel 1 exit /b 1

REM Wait for GDB server to become available
for /L %%i in (1,1,15) do (
    netstat -ano -p TCP | findstr /R /C:":2331 .*LISTENING" >nul

    if not errorlevel 1 (
        echo J-Link GDB Server ready.
        exit /b 0
    )

    ping 127.0.0.1 -n 2 >nul
)

echo ERROR: J-Link GDB Server failed to start.
exit /b 1
```

The port check avoids opening a TCP connection to the single-run GDB server. It does not verify the identity of the listening process or guarantee that target initialization is complete.

### Step 3 — Configure the pre-build command

Open **Project > Properties > C/C++ Build > Settings > Build Steps**.

Under **Pre-build steps > Command**, enter:

```bat
cmd.exe /c call "${ProjDirPath}/Start_JLink_GDB.bat"
```

Description:

```text
Starting external J-Link GDB Server
```

Keep the remote GDB configuration specified above. Do not enable local GDB server autostart.

### Expected sequence

```mermaid
flowchart TD
    A[Click Run in STM32CubeIDE] --> B[Pre-build batch file]
    B --> C[Windows Task Scheduler starts GDB server]
    C --> D[Build firmware]
    D --> E[IDE connects to external server]
    E --> F[Program and verify firmware]
    F --> G[GDB disconnects]
    G --> H[Server restores target state and shuts down]
    H --> I[Firmware running]
```

### Automation limitations

- The scheduled task is configured for one MCU and port. Adjust it for other projects.
- CubeIDE may skip pre-build steps when no build is needed. In that case, run the scheduled task manually before clicking Run.
- If another application owns port 2331, the batch file may incorrectly assume the server is ready.
- The server may briefly halt the target when it connects during pre-build, even before firmware compilation completes.
- This is a confirmed workaround on the tested setup, not an official fix. Other target devices and software versions have not been verified.

## Alternative: manually start the external J-Link GDB server

### Step 1 — Start the GDB server manually

Close any existing J-Link GDB server instances. Temporarily remove any pre-build command that starts the server.

Open a separate Windows Command Prompt and execute:

```bat
"C:\ST\STM32CubeIDE_2.3.0\STM32CubeIDE\plugins\com.st.stm32cube.ide.mcu.externaltools.jlink.win32_2.5.500.202609210859\tools\bin\JLinkGDBServerCL.exe" -port 2331 -s -device STM32G491RE -endian little -speed 4000 -if swd -vd
```

Adjust the executable path and device name for your installation and target. Keep the GDB server and its corresponding SEGGER DLLs together.

| Argument | Purpose |
| --- | --- |
| `-port 2331` | GDB TCP listening port |
| `-s` | Single-run mode; allows the server to exit after the GDB session |
| `-device STM32G491RE` | Target device |
| `-endian little` | Target byte order |
| `-speed 4000` | SWD speed in kHz |
| `-if swd` | Select SWD interface |
| `-vd` | Verify downloaded firmware |

Wait for:

```text
Listening on TCP/IP port 2331
Connecting to target...
Connected to target
Waiting for GDB connection...
```

Leave the command window open.

### Step 2 — Program the target

Click **Run** in STM32CubeIDE. The IDE connects to the external server and programs the firmware.

In the successful test, the GDB server still reported a debugger-requested halt, but subsequently completed its shutdown:

```text
GDB closed TCP/IP connection (Socket 1596)
Restoring target state and closing J-Link connection...
Shutting down...
```

**Result: the STM32 firmware continued running without a manual reset.**

## Troubleshooting

Check whether port 2331 is listening:

```bat
netstat -ano | findstr :2331
```

Check whether the GDB server process exists:

```bat
tasklist | findstr /I JLinkGDBServer
```

If the server fails to bind its port, identify the owning PID using `netstat` and close the conflicting application if appropriate.

If CubeIDE reports a connection error, verify that the external server is running, that the host is `127.0.0.1`, and that both sides use port 2331.

If the CPU remains halted, examine the final GDB server messages. A completed shutdown sequence was observed in the successful manual test. Automatic startup using Task Scheduler also resulted in running firmware.

## Other approaches tested

| Approach | Result |
| --- | --- |
| Disable live expressions | Did not resolve the issue |
| J-Link diagnostic script callbacks | Did not resolve the issue |
| Launch GDB server directly from pre-build | Build blocking or connection failure observed |
| Manually launch external server with `-s` | **Confirmed working** |
| Windows Task Scheduler | **Confirmed working, including a blank target** |

Disabling live expressions is not required for the confirmed workaround. The successful manual test had live expressions enabled.

## Related discussion

- [ST Community — STM32CubeIDE 2.3.0 GDB doesn't restore target and close J-Link connection when programming with J-Link](https://community.st.com/stm32cubeide-mcus-28/stm32cubeide-2-3-0-gdb-doesn-t-restore-target-and-close-j-link-connection-when-programming-with-j-link-169719)
- [SEGGER J-Link GDB Server documentation](https://kb.segger.com/J-Link_GDB_Server)

## Feedback

If you encounter this issue or successfully reproduce the workaround, please open a GitHub issue with your STM32CubeIDE version, J-Link software version, target MCU, probe model, and the final GDB server log messages. Remove probe serial numbers and personal filesystem paths before posting logs.

This is an independently documented workaround and is not an official STMicroelectronics or SEGGER fix.
