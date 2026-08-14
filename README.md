# CodeAlpha_Network_Packet_Sniffer
Network Packet Sniffer

Overview

A Python-based command-line network packet sniffer that captures and analyzes network traffic. It parses IP headers and identifies TCP and UDP protocols along with source and destination port numbers.

Features

- Captures network packets using a raw socket
- Parses source and destination IP addresses
- Identifies IP, TCP, UDP, and ICMP protocols
- Extracts TCP/UDP source and destination ports
- Logs captured packet information to a text file
- Displays packet information in the command line

Requirements

- Python 3.x
- Windows operating system
- Administrator privileges
- Raw socket support

How to Run

Run PowerShell as Administrator and navigate to the project folder:

cd "C:\Users\subam\OneDrive\Desktop\Network-packet-sniffer"

Run the program:

python packet_sniffer.py

Press "Ctrl+C" to stop packet capture.

Files

- "packet_sniffer.py" — Packet sniffer Python script
- "network_log.txt" — Sample captured network traffic log

Output

The program displays information such as:

- Source IP
- Destination IP
- Protocol
- Source Port
- Destination Port

Disclaimer

This project is intended for educational purposes and should only be used on networks and systems where you have permission to capture traffic.
