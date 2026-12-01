# Linux System Information and Resource Monitoring Tool

A Linux system monitoring tool built in **C** for our Operating Systems and Systems Programming course (Team 7).

It reads live system information directly from Linux — from `/proc` and `/sys` — instead of using made-up sample data.

## What it monitors

- CPU usage, model, core count and load averages (from `/proc/stat`, `/proc/cpuinfo`)
- RAM and swap usage (from `/proc/meminfo`)
- Disk usage, uptime, hostname and kernel information
- Network interfaces, link state and RX/TX counters (from `/sys/class/net`)
- Running processes: PID, parent PID, user, state, CPU %, memory, thread count and start time
- A per-process inspector: executable, working directory, memory details, I/O counters and open file count
- Process lifecycle: when processes start, stay active and exit, tracked by PID + start time so reused PIDs are not mixed up

## How it is built

- **Terminal version** — `system_monitor`, a command-line monitor using the same core
- **Web version** — `monitor_web`, a small HTTP server written in C that serves a dashboard (plain HTML, CSS and JavaScript, no frameworks) and JSON APIs such as `/api/system`, `/api/processes` and `/api/network`
- Uses POSIX threads and a mutex to share monitor snapshots safely
- Includes a process/IPC demo using `pipe()`, `fork()` and `waitpid()`
- Can also monitor a second, authorised Linux machine over SSH — only after normal SSH key setup on that machine. No password or key is asked for in the browser.

## How to run it

The full source code is in `Project/Linux_System_Information_and_Resource_Monitoring_Tool_SOURCE.zip`. Unzip it first, then inside that folder:

```bash
make
./monitor_web
```

Open http://localhost:8080 in a browser.

Terminal version:

```bash
./system_monitor
./system_monitor --once
./system_monitor --interval 2
./system_monitor --process-demo
```

Works on native Linux/Ubuntu and on Ubuntu under WSL2. Full project documentation is in `Project/` as a PDF.

## Repository structure

- `Project/` — the monitoring tool: source code (zip), Makefile, licence and project documentation PDF
- `SKILLS/` — team members' skill lab work for the course
- `PRACTICAL/` — team members' practical lab work for the course

## Team project

This is a Team 7 course project, not a solo project. It is a learning project built for the Operating Systems and Systems Programming course, and it is not a finished commercial product.
