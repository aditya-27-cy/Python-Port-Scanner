# Python Port Scanner

A Python-based network port scanner that detects open ports and running 
services on a target host using the python-nmap library.

## Features
- Scans a target host for open ports
- Detects service names running on each port
- Identifies host state (up/down)
- Displays protocol information (TCP/UDP)
- Uses Nmap scripting engine for detailed service version detection

## Tech Used
- Python 3
- `python-nmap` library
- Nmap (must be installed separately)

## Requirements

1. Install Nmap from https://nmap.org/download.html
2. Install python-nmap:
   pip install python-nmap
<img width="1920" height="1080" alt="Screenshot (47)" src="https://github.com/user-attachments/assets/554fc96f-d155-456d-8862-ccbb07622d77" />

## How to Run

1. Clone the repository
   git clone https://github.com/aditya-27-cy/python-port-scanner

2. Navigate to the folder
   cd python-port-scanner

3. Run the script
   python python_nmap.py

## Sample Output

Host: 45.33.32.156 (scanme.nmap.org)
State: up
Protocol: tcp
Port: 22    State: open
Port: 80    State: open
Port: 9929  State: open
Port: 31337 State: open

## Ethical Note
This tool is intended for educational purposes only. Only scan hosts 
you own or have explicit permission to scan. The target used in this 
project is scanme.nmap.org — a server legally provided by the Nmap 
project for practice scanning.

## Author
Aditya Ramesh Warrier — Dayananda Sagar University, B.Tech Cyber Security
