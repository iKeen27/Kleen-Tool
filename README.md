<img width="960" height="480" alt="image" src="https://github.com/user-attachments/assets/4cdf5d28-c571-48a1-8d88-acdf3b63342d" />
<img width="960" height="480" alt="image" src="https://github.com/user-attachments/assets/e4d80f9c-3fd0-43e5-a7a6-f8fc63c497cd" />
<img width="1920" height="951" alt="image" src="https://github.com/user-attachments/assets/081dec7e-5eeb-46ba-bb4f-517118f9dcef" />
# KLEEN System Utility

> A lightweight, automated system optimization utility engineered to minimize OS overhead, enhance I/O responsiveness, and optimize network routing for high-performance environments.

## Overview
In environments where system latency is critical, the continuous accumulation of temporary files, outdated caches, and stale network configurations can degrade overall responsiveness. KLEEN System Utility was developed to automate routine maintenance, preventing these bottlenecks and ensuring a streamlined operating system environment. 

**Note:** This repository serves as the official distribution hub for the compiled executable. 

## Key Features
* **Targeted Directory Purging:** Automatically clears local and system-level `Temp` and `%temp%` directories to reclaim disk space and reduce file-system overhead.
* **Network Stack & DNS Optimization:** Flushes the DNS resolver cache and resets the Windows Sockets (Winsock) API. This ensures optimal routing, reduces network latency, and resolves stale connection configurations for highly stable networking.
* **Automated GPU Subsystem Refresh:** Instantly resets the graphics driver stack to eliminate visual micro-delays and restore display responsiveness without requiring a full system reboot.
* **Advanced Shader Cache Management:** Features a dedicated execution mode to clear accumulated DirectX/OpenGL shader caches. Designed for periodic maintenance, this is highly effective for resolving graphical anomalies or optimizing post-driver updates.
* **Zero-Configuration Execution:** A standalone, portable executable requiring no installation.

## Getting Started

### Prerequisites
* Windows Operating System.
* **Administrator Privileges:** Required to successfully execute system-level directory purging and network resets.

### Installation & Usage
1. Download the latest `.exe` utility from the [Releases](../../releases) page.
2. Right-click the downloaded file and select **Run as Administrator**.
3. Follow the on-screen prompts to execute the standard cleanup or run the periodic Shader Cache wipe.

## Background & Methodology
Drawing on a solid foundation in IT support and system administration, the core logic of this utility was designed to translate manual, time-consuming optimization protocols into a single, automated process. The tool leverages AI-assisted logic translation to ensure efficient execution and system stability. 

## Security & Transparency
Because this utility automates system-level I/O operations and driver interactions, it may trigger heuristic flags (False Positives) in certain endpoint protection software. For transparency, users are encouraged to verify the executable via [VirusTotal](https://www.virustotal.com/).
