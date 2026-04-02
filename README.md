# KLEEN System Utility

> A lightweight, automated system optimization utility engineered to minimize OS overhead and enhance I/O responsiveness for high-performance environments.

## Overview
In environments where system latency is critical, the continuous accumulation of temporary files and outdated caches can degrade disk I/O operations and overall responsiveness. KLEEN System Utility was developed to automate routine maintenance, preventing these bottlenecks and ensuring a streamlined operating system environment. 

**Note:** This repository serves as the official distribution hub for the compiled executable. 

## Key Features
* **Targeted Directory Purging:** Automatically clears local and system-level `Temp` and `%temp%` directories to reclaim disk space and reduce file-system overhead.
* **Automated GPU Subsystem Refresh:** Instantly resets the graphics driver stack (`Win+Ctrl+Shift+B` logic) to eliminate visual micro-delays and restore display responsiveness without requiring a full system reboot.
* **Advanced Shader Cache Management:** Features a dedicated, secondary execution mode to clear accumulated DirectX/OpenGL shader caches. Designed for periodic maintenance, this is highly effective for resolving graphical anomalies or optimizing the system post-driver updates.
* **Zero-Configuration Execution:** A standalone, portable executable requiring no installation.

## Getting Started

### Prerequisites
* Windows Operating System.
* **Administrator Privileges:** Required to successfully execute system-level directory purging.

### Installation & Usage
1. Download the latest `.exe` utility from the [Releases](../../releases) page.
2. Right-click the downloaded file and select **Run as Administrator**.
3. Follow the on-screen prompts to execute the standard cleanup or run the periodic Shader Cache wipe.

## Background & Methodology
Drawing on a solid foundation in IT support and system administration, the core logic of this utility was designed to translate manual, time-consuming optimization protocols into a single, automated process. The tool leverages AI-assisted logic translation to ensure efficient execution and system stability. 

## Security & Transparency
Because this utility automates system-level I/O operations and driver interactions, it may trigger heuristic flags (False Positives) in certain endpoint protection software. For transparency, users are encouraged to verify the executable via [VirusTotal](https://www.virustotal.com/).