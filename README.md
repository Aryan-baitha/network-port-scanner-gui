# Network Port Scanner

A lightweight and efficient network port scanner with a minimal Graphical User Interface (GUI) built using Python and Tkinter. This tool allows users to quickly scan a target IP or hostname for open ports and identify the associated services.

## Features

- **Minimalist GUI**: Clean and user-friendly interface built with Tkinter.
- **Multithreaded Scanning**: Fast port scanning using multithreading for enhanced performance.
- **Service Identification**: Automatically maps common open ports (e.g., FTP, SSH, HTTP) to their respective services.
- **Real-time Progress**: Displays scanning progress, elapsed time, and real-time open port discoveries.
- **Save Results**: Option to export the list of open ports to a text file for reporting or further analysis.
- **Cross-Platform**: Works on Windows, macOS, and Linux wherever Python and Tkinter are supported.

## Prerequisites

- Python 3.x installed on your system.
- `tkinter` module (usually comes pre-installed with the Python standard library).

## How to Run

1. Clone or download this repository.
2. Open a terminal or command prompt and navigate to the directory containing the file.
3. Run the script using Python:

```bash
python portscanergui.py
```

## Usage Instructions

1. **Target**: Enter the target IP address or hostname you wish to scan (e.g., `127.0.0.1` or `scanme.nmap.org`).
2. **Start Port / End Port**: Define the port range you want to scan. The default range is `1` to `1024` but can be set anywhere up to `65535`.
3. Click **Start Scan** to begin. The progress bar and status text will indicate the current status.
4. If you want to halt the process prematurely, click **Stop**.
5. Once the scan completes, you can clear the output using **Clear** or save your findings by clicking **Save Results**.

## Disclaimer

This tool is intended for educational purposes and authorized network testing only. Do not use this scanner against networks or hosts you do not own or have explicit permission to test.
