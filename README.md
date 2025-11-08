# SysMon — System Monitor Tool (Assignment 3)

## Overview
A simple `top`-like system monitor written in C++ for Linux. It shows CPU and memory usage and lists processes with %CPU, %MEM, RSS and command. Supports sorting and killing processes.

This project implements the requirements of Assignment 3 from the Capstone Project brief.

## Features
- Real-time CPU usage and memory usage display.
- Process listing with PID, USER, %CPU, %MEM, RSS(kB), CMD.
- Sort by CPU or MEM (press `s`).
- Kill process by PID (press `k` then enter PID) — sends SIGTERM.
- Auto-refresh (default 2 seconds).
- Quit with `q`.

## Build & Run
```bash
sudo apt install -y libncurses5-dev libncursesw5-dev build-essential
make
./sysmon
```

## Controls
- `q` — quit
- `s` — toggle sort (CPU / MEM)
- `k` — kill a process (enter PID)
- `r` — refresh manually

## Files
- `sysmon.cpp` — source code
- `Makefile` — build instructions

## Notes
- Tested on Ubuntu.
- Uses `/proc` filesystem to obtain stats.
