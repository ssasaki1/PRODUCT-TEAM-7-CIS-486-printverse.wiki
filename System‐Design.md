# Printverse – System Design

## Architecture
Web Client ↔ API Server ↔ MongoDB  
↑  
|  
Printer APIs (SNMP / Cloud)

## Components
**Web Client:** Dashboard, print job UI, analytics  
**API Server:** Auth, print routing, status polling  
**Database:** Users, printers, jobs, logs  
**Printer APIs:** Status, errors, device queue

## Key Endpoints
- POST /api/login  
- GET /api/printers  
- POST /api/printers/:id/jobs  
- GET /api/jobs  
- GET /api/usage-stats  

## Flow
User → API → DB → Printer → Status updates → Alerts
