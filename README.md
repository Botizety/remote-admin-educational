# Ethical Hacking Lab Exercise

**Author:** Watthanasak Jeamwatthanachai, PhD  
**Course:** SIIT Ethical Hacking, 2023-2024  
**Purpose:** Educational demonstration of remote administration techniques

## ⚠️ EDUCATIONAL PURPOSE ONLY ⚠️

This project is part of an academic ethical hacking course and is intended solely for educational purposes. It demonstrates various remote administration techniques that security professionals need to understand.

## Project Structure

- `backdoor.py` - Client-side remote administration tool
- `server.py` - Server-side control panel with GUI
- `requirements.txt` - Python dependencies

## Features Demonstrated

### Remote Administration
- Command execution on target systems
- File upload/download capabilities
- Screenshot capture
- Audio recording
- Live desktop streaming

### Privilege Escalation
- UAC bypass using fodhelper technique (Windows 10/11)
- Registry manipulation for privilege escalation
- Administrative command execution

### Surveillance Capabilities
- Real-time keylogger with GUI controls
- Network communication monitoring
- System information gathering

## Installation

1. Install required dependencies:
```bash
pip install -r requirements.txt
```

2. Configure connection details in both files:
   - Update `HOST` variable in `backdoor.py`
   - Update `STATIC_IP` variable in `server.py`

## Usage

**For Educational Testing Only:**

1. Start the server:
```bash
python server.py
```

2. Run the client on test machine:
```bash
python backdoor.py
```

## Security Considerations

This tool demonstrates techniques that could be misused. It is provided strictly for:
- Security education and awareness
- Authorized penetration testing
- Academic research purposes

## Legal Notice

🚨 **WARNING:** Use only on systems you own or have explicit written permission to test. Unauthorized use is illegal and unethical.

## Technical Details

### Communication Protocol
- JSON-based command/response system
- TCP socket communication
- Multi-client server architecture

### GUI Features
- Modern dark theme interface
- Real-time connection monitoring
- Tabbed interface for different operations
- Live status updates and logging

### Compatibility
- Windows 10/11 (primary target)
- Cross-platform Python support
- OpenCV for video streaming

## Learning Objectives

Students will understand:
- Network-based remote access techniques
- GUI development for security tools
- Windows privilege escalation methods
- Real-time data streaming protocols
- Defensive countermeasures

---

**Remember:** With great power comes great responsibility. Use this knowledge to build better defenses, not to cause harm.
