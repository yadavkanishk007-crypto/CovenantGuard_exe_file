# CovenantGuard_exe_file

## Overview

CovenantGuard+ is a desktop-based covenant risk assessment and portfolio compliance monitoring system.  
It enables financial institutions, analysts, and administrators to evaluate covenant health, detect breaches, and generate professional compliance reports.

This repository contains the **production-ready desktop installer** for CovenantGuard+.

---

## System Architecture

CovenantGuard+ is a self-contained desktop application built using:

- Electron (Desktop Shell)
- React (Frontend UI)
- FastAPI (Embedded Backend API)
- SQLite (Local Persistent Storage)

The backend service runs locally and is automatically started when the application launches.

---

## Installation

### Windows Installation

1. Download `CovenantGuard+ Setup.exe`
2. Double-click the installer
3. Follow the installation wizard
4. Launch CovenantGuard+ from the Start Menu or Desktop shortcut

No external dependencies are required.

---

## First-Time Login

Default credentials (for initial setup only): 
Username: admin
Password: admin123
Role: admin 
set these by going to http://127.0.0.1:8000/docs then going to register/ then click on try then change json by using above credentials and then clicking execute.

---

## Core Features

- Covenant Risk Dashboard
- Risk Distribution (Donut Chart)
- Risk Trend Analysis
- Role-Based Access Control
- Evaluation History
- PDF & Excel Report Generation
- Offline-First Local Execution

---

## Supported Roles

| Role     | Access Level |
|----------|--------------|
| Admin    | Full access, Admin KPIs |
| Analyst  | Create & view evaluations |
| Viewer   | Read-only access |

---

## Data & Privacy

- All data is stored locally
- No cloud dependency
- No external telemetry
- Fully offline operation

---

## System Requirements

- Windows 10 or later (64-bit)
- Minimum 4 GB RAM
- 500 MB free disk space

---

## Support

For technical support or feature requests, please contact the repository owner.
or mail on this email address kanishkyadav.7007@gmail.com
---

## License

This software is provided for internal and evaluation use only.  
Redistribution or reverse engineering without permission is prohibited.


