# 🔧 Hunt for Unusual Service Installations - CTF Challenge

## 📋 Overview

**Hunt for Unusual Service Installations** is an interactive, browser-based Capture The Flag (CTF) challenge designed for cybersecurity training. This challenge focuses on detecting suspicious Windows service installations by analyzing Windows Event ID 4697 logs. Participants learn to identify malicious services, recognize anomalies, and respond to service-based attacks.

## 🎯 Learning Objectives

By completing this CTF, participants will learn:

- **Log Analysis**: Identify and analyze Windows Event ID 4697 (Security event for service installations)
- **Threat Detection**: Recognize suspicious service creation patterns (unusual paths, random names)
- **Baseline Comparison**: Match services against known-good baselines to spot anomalies
- **Incident Response**: Execute proper containment and evidence collection procedures
- **Security Operations**: Understand Service Control Manager (SCM) monitoring

## 🛠️ Challenge Tasks (6 Total)

| Task | Description | Skill Focus |
|------|-------------|-------------|
| **Task 1** | Identify the log source (Event 4697) | Log Analysis |
| **Task 2** | Find suspicious service (image path from `C:\Temp\mal.exe`) | Threat Hunting |
| **Task 3** | Detect service name anomalies (random name like `gH78sdf`) | Pattern Recognition |
| **Task 4** | Baseline matching against known good services | Baseline Analysis |
| **Task 5** | Response: Isolate affected host | Incident Response |
| **Task 6** | Retrieve malicious binary for analysis | Forensics |

## 🚀 Quick Start

### Prerequisites
- A modern web browser (Chrome, Firefox, Edge, Safari)
- No server required - runs entirely in the browser
- No installation needed

### Access the Challenge
1. Open the HTML file directly in your browser
2. Enter your name
3. Use the password: `45_2026`
4. Complete all 6 tasks to capture the flag

### Hosting on GitHub Pages
1. Fork or clone this repository
2. Go to repository Settings > Pages
3. Select the branch (usually `main`) and save
4. Access via `https://your-username.github.io/repository-name`

## 🎮 How to Play

### Login
```
Password: 45_2026
Name: Enter any name (progress is saved locally)
```

### Game Features

- **SCM Simulation Window**: Animated Service Control Manager showing live service monitoring
- **Service Installation Logs**: Simulated Event 4697 entries with suspicious indicators
- **Interactive Answer Validation**: Immediate feedback on submitted answers
- **Progress Tracking**: Local storage saves your progress across sessions
- **Toast Notifications**: Visual feedback for correct/incorrect answers

### Completing Tasks
1. Read the task description carefully
2. Analyze the provided logs and evidence
3. Type your answer in the input field
4. Click "Submit" to validate
5. Receive immediate feedback
6. Complete all 6 tasks to reveal the flag

## 🏆 Flag

```
FLAG{SUSPICIOUS_SERVICE}
```

The flag is revealed only after completing all 6 tasks successfully.

## 📊 Challenge Details

### Simulated Data Includes

**Service Installation Entries (Event 4697):**
```
- TrustedSvc: C:\Windows\System32\svchost.exe -k netsvcs (LEGITIMATE)
- gH78sdf: C:\Temp\mal.exe (SUSPICIOUS - Random name + Temp path)
- WinMgmt: C:\Windows\System32\wbem\WMIsvc.dll (LEGITIMATE)
```

**Service Name Anomalies:**
```
- gH78sdf (Random alphanumeric pattern - SUSPICIOUS)
- Dnscache (LEGITIMATE)
- EventLog (LEGITIMATE)
- PlugPlay (LEGITIMATE)
```

**Baseline Trusted Services:**
```
Dnscache, EventLog, PlugPlay, WinMgmt, TrustedSvc
```

## 🔍 Investigation Walkthrough

### Task 1: Identify Log Source
Windows Event ID **4697** records service installations in the Security log. This event is generated whenever a new service is installed on the system.

### Task 2: Suspicious Image Path
Among the three service entries, the one with image path `C:\Temp\mal.exe` is suspicious because:
- Located in a temporary directory (`C:\Temp`)
- The filename `mal.exe` suggests malicious intent
- Legitimate services typically reside in `C:\Windows\System32`

### Task 3: Service Name Anomaly
The service name `gH78sdf` appears randomly generated. Legitimate services typically have descriptive names like "Dnscache" or "EventLog".

### Task 4: Baseline Matching
`malicious_service` is not present in the trusted baseline. This indicates an unauthorized service installation.

### Task 5: Response Actions
The first containment step is to **isolate the host** - disconnect it from the network to prevent lateral movement or further damage.

### Task 6: Retrieve Binary
After isolation, **retrieve the binary** (`C:\Temp\mal.exe`) for forensic analysis to understand the malware's capabilities and impact.

## 🎨 Visual Features

- **Animated SCM Window**: Simulated Service Control Manager interface
- **Color-coded Logs**: Suspicious entries highlighted in red
- **Progress Indicators**: Visual completion status for each task
- **Glowing Flag Animation**: Celebratory flag reveal animation
- **Toast Notifications**: Non-intrusive success/error messages
- **Gradient UI**: Dark theme with cyan/blue accents

## 💾 Data Storage

- **Progress**: Saved in browser's `localStorage`
- **Persistence**: Progress survives page refreshes
- **Privacy**: All data stays on the user's device
- **Reset**: Clear browser data to reset progress

## 🛡️ Security Concepts Covered

1. **Windows Event Logging** (Event ID 4697)
2. **Service Control Manager (SCM)** monitoring
3. **Threat Hunting** methodologies
4. **Baseline Analysis** techniques
5. **Incident Response** procedures
6. **Digital Forensics** evidence collection
7. **Malware Analysis** triage

## 📁 File Structure

```
hunt-unusual-service-installations/
│
├── index.html          # Main CTF challenge file
├── README.md           # This documentation
└── (no other files required)
```

## 🔧 Technical Implementation

- **Pure Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **No Dependencies**: Zero external libraries
- **Responsive Design**: Works on desktop and mobile
- **Animations**: CSS keyframe animations
- **Storage**: Browser localStorage API
- **Gamification**: Progress tracking, badge system

## 🎓 Educational Use Cases

- **Cybersecurity Training Programs**
- **SOC Analyst Onboarding**
- **Blue Team Exercises**
- **Security Awareness Training**
- **Academic Courses** (Computer Security, Digital Forensics)
- **Self-paced Learning**
- **CTF Competitions**

## 🔄 Version History

- **v1.0** - Initial release
  - 6 tasks with validation
  - SCM window animation
  - Local storage progress tracking
  - Student login system

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Add more CTF challenges
- Improve documentation



## 👥 Target Audience

- Security Operations Center (SOC) Analysts
- Incident Response Team Members
- Threat Hunters
- Cybersecurity Students
- IT Security Professionals
- Blue Team Practitioners



---

**Happy Hunting! 🕵️‍♂️**
