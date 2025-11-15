# HoneyFile System – Insider Threat Detection using Deception Engineering

This project implements a deception-based **HoneyFile System** that detects insider threats by planting fake sensitive documents inside an enterprise environment. Any unauthorized access or modification to these decoy files generates a real-time alert and logs the incident with contextual metadata.

---

## 🔥 Problem Statement
Insider data theft often goes unnoticed until after the damage is done. Traditional monitoring tools focus on network boundaries but fail to catch employees or trusted users accessing confidential files maliciously.

There is a need for a **proactive, early-warning system** to detect unauthorized internal access.

---

## 🎯 Objective
To design a lightweight security tool using Python that:

- Creates **realistic-looking decoy documents** (HoneyFiles)
- Monitors them silently for access/modification
- Logs suspicious activity with:
  - Timestamp  
  - Username  
  - Machine details  
  - IP Address  
  - Geolocation  
  - Action taken  
- Sends **instant email alerts** to the administrator

---

## 🛠️ Features

### ✔ Automatic Decoy File Generation
Creates multiple fake sensitive files such as:
- Salary report  
- Board meeting minutes  
- Customer export data  
- Internal strategies  
- Password lists  

All files contain embedded **tracking tokens** and are added to a registry for monitoring.

---

### ✔ Monitoring & Detection
The system monitors Modifications / Deletions to the honeyfiles using:

- File hashing (SHA-256)
- Registry tracking
- Event-based monitoring

---

### ✔ Incident Logging
Every suspicious event is recorded in:

logs/incidents.log


With detailed metadata:
- File name
- Action (modified/deleted)
- Username
- Hostname  
- IP Address  
- Location   
- Timestamp  

---

### ✔ Email Alerts
On detection, the system sends a real-time alert to:

yourname@gmail.com

HoneyFileSystem/
├── honeyfile_system.py # Main Script

├── registry.json # HoneyFile registry

├── logs/

│ └── incidents.log # Logged events

├── decoys/ # Generated decoy documents

└── HoneyFileSystem.zip # Full project archive


---

## 🚀 How To Run

### 1. Run the Python script:

---

## 🖥️ Command Prompt Instructions

Below are the simple Command Prompt commands to run the HoneyFile System tool.

---

### ✓ 1. Open Command Prompt

```bash
cmd
```

---

### ✓ 2. Navigate to your project folder

If your project folder is on Desktop and the name is **HoneyFileSystem**:

```bash
cd Desktop\HoneyFileSystem
```

---

### ✓ 3. Check if Python is installed

```bash
python --version
```

Expected output:

```
Python 3.x.x
```

---

### ✓ 4. Run the main script

```bash
python honeyfile_system.py
```

You will now see the menu:

```
1. Generate HoneyFiles
2. Start Monitoring
3. View Incidents
4. Exit
```

---

### ✓ 5. Generate HoneyFiles

```bash
1
```

This will create decoy files inside the **decoys/** folder.

---

### ✓ 6. Start Monitoring

```bash
2
```

This starts the monitoring module.  
Any unauthorized access will:

- Log the incident  
- Send an email alert  
- Display a warning in CMD  

---

### ✓ 7. View logged incidents

```bash
3
```

This shows all suspicious activities stored in:

```
logs\incidents.log
```

---

### ✓ 8. Exit the program

```bash
4
```

This stops monitoring and safely exits the tool.

---

### ✓ 9. OPTIONAL: Clear logs

```bash
notepad logs\incidents.log
```

You can delete or clean the content.

---

### ⭐ TIP: Running the tool again

```bash
cd Desktop\HoneyFileSystem
python honeyfile_system.py
```

## 📧 Example Alert Email

```
🚨 HoneyFile Triggered!

File: Salary_Structure_2025_Confidential.txt
Action: Modified
User: VASUNDHARA
Host: DESKTOP-XXXX
IP Address: 192.168.x.x
Location: Coimbatore, Tamil Nadu
Time: 2025-11-15 01:34:22
```

---

## 🔮 Future Enhancements
- Cloud honeyfile deployment  
- SIEM integration (Splunk, QRadar)  
- Dashboard for incident visualization  
- Behavioral anomaly detection  

---

## 👩‍💻 Developed By
**Vasuntthara Dhayalan**  
AegisZ Research Internship – November 2025  
Project: *HoneyFile System for Insider Threat Detection* 
