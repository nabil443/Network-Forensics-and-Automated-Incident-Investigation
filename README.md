Network Forensics and Automated Incident Investigation
A Python-based network forensics project for capturing, processing,
storing, and examining network traffic through an interactive dashboard.
Project Information
- Institution: University of Frontier Technology, Bangladesh
- Department: Cyber Security Engineering
- Course: Network and Internet Security Sessional
- Course Code: CySE 228
- Project Title: Network Forensics and Automated Incident
  Investigation
Project Team
  Name                          Student ID
  Naziur Rahman Nabil              2304010
Md. Al-Kawsar Mollah Alif        2304023
Md Ratul Ryhan Rafi              2304036

Submitted to: Md Masud Rana, Lecturer, Department of Cyber Security
Engineering

Overview

Network forensics is used to investigate suspicious network activities
by examining captured network traffic. Packet captures contain useful
evidence about communication between devices, but manually examining
large PCAP files can be time-consuming.

This project provides a Python-based environment to capture live network
traffic, process previously captured PCAP files, extract important
packet details, store records in a database, and present the information
through an interactive dashboard.

Problem Statement

Network traffic contains a large amount of packet-level information.
Manually examining packets can be difficult and time-consuming.
Investigators need an organized way to inspect details such as source
and destination IP addresses, ports, timestamps, and protocols, as well
as a structured method for storing and reviewing captured traffic.

Main problem: How can network traffic be captured, processed,
stored, and presented in an organized way for forensic investigation?

Project Objectives

- Capture live network traffic.
- Process previously captured PCAP files.
- Extract packet information using Scapy.
- Examine source and destination IP addresses.
- Identify port information and basic protocol categories.
- Store packet records in an SQLite database.
- Present network information through an interactive dashboard.
- 
System Architecture

The project is organized into four main modules:
1. Capture Module -- Collects live network traffic from a selected
   network interface.
2. Processing Module -- Reads packets and extracts relevant
   information.
3. Database Module -- Stores capture information and extracted
   packet records.
4. Interface Module -- Displays collected network information
   through the dashboard.
   
Data Processing Workflow

Network Traffic
      |
      v
Packet Capture
      |
      v
PCAP File
      |
      v
Scapy Packet Processing
      |
      v
Data Extraction
      |
      v
Database / Dashboard

Tools and Technologies

  Technology   Purpose
  Python       Main programming language
Scapy        Packet processing and PCAP analysis
SQLite       Structured storage of extracted packet information
Streamlit    Interactive user interface
Pandas       Data handling and organization
Matplotlib   Data visualization
ReportLab    PDF report generation

Main Features

1. Live Network Capture
   
- Captures network packets from a selected network interface.
- Uses Scapy for packet collection.
- Saves captured traffic in PCAP format.
- Stores capture information in the database.
- Maintains packet counts and capture records.
  
2. Packet Processing and Analysis
   
The packet examination process extracts:
- Source IP address
- Destination IP address
- Source port
- Destination port
- Timestamp
- Basic protocol category
- 
The implemented protocol categories are:

- TCP
- UDP
- ARP
- OTHER
- 
3. Database Storage
  
The project uses SQLite to:

- Store capture information.
- Store extracted packet records.
- Organize packet information for retrieval and examination.
  
4. Interactive Dashboard

The Streamlit dashboard provides a graphical interface to display
captured network information and makes packet records easier to examine.
Practical Implementation
The project presentation demonstrates the practical implementation of
the network capture, packet processing, database, and dashboard
components.

Conclusion

This project demonstrates a practical approach to network forensic
examination. It captures live network traffic, processes PCAP files
using Scapy, extracts and categorizes important packet information,
stores packet records in SQLite, and presents network information
through a Streamlit dashboard.

It provides a foundation for organized examination of captured network
traffic during forensic investigations
