# Cloud Services Provider (CSP) Management Portal

An Information Systems project at the Faculty of Computers and Information, Assiut University.

## Project Overview
Instead of a basic CRUD app, we simulated how a real data center operates—handling multi-tenant clients, physical servers, virtual machines, storage allocation, and automated disaster recovery using *Microsoft Access, SQL, and VBA*.

## Key Features

### 1. Database Architecture & Data Integrity (7 Tables)
- Normalized 3NF schema connecting Clients, Physical Servers, Virtual Machines, Storage Pools, Resource Allocations, Migration Logs, and Admins.
- Resolved two Many-to-Many (M:N) relationships via dedicated junction tables (linking VMs with Storage, and tracking VM migrations across hosts) alongside One-to-Many (1:M) relationships.
- Enforced strict Referential Integrity, Validation Rules, Input Masks, and Required constraints to prevent invalid data and orphan records.

### 2. 15 Dynamic & Action Queries (Zero Static SQL)
- *Select (3):* Runtime-parameterized queries to find available server capacity (by CPU, RAM, and safe temp), track emergency alerts, and pull per-client billing.
- *Insert (3):* Bound to unbound UI forms so admins onboard clients, provision VMs, and log failover events without touching raw tables.
- *Update (3):* Dynamic updates for live VM migration, thermal sensor readings, and emergency server status changes.
- *Delete (3):* Controlled decommissioning of expired VMs, detaching storage, and purging old logs.
- *Aggregate (3):* Using GROUP BY, SUM, AVG, and COUNT to calculate revenue per client, server load distribution, and average data center temperature.

### 3. Critical Thermal Auto-Failover Console (> 100°C)
- Built an automated emergency workflow: whenever a host crosses 100°C, the console identifies all running VMs on that node, logs the incident into a permanent migration audit trail, and migrates them to a healthy, cool server in two clicks.

### 4. Custom Admin Portal, Security & Reporting
- Built a unified multi-screen dashboard powered by VBA event handling and macros, displaying live KPIs (active servers, VMs, overheating alerts, and average temp).
- Secured access with a custom role-based login system using VBA DLookup verification against the Admins table, plus print-ready analytical reports for capacity, thermal health, and client billing<img width="623" height="616" alt="Screenshot 2026-12-19 031258" src="https://github.com/user-attachments/assets/bb52abb3-40c0-47a5-a76c-6a6f343059c8" />
<img width="1650" height="733" alt="Screenshot 2026-12-19 031715" src="https://github.com/user-attachments/assets/0ed246d0-f13c-4a2d-9d62-12628d07dfbb" />
<img width="1647" height="738" alt="Screenshot 2026-12-19 031802" src="https://github.com/user-attachments/assets/1bddeded-3061-4eb4-ac38-2b3fd977f256" />
<img width="1647" height="731" alt="Screenshot 2026-12-19 031839" src="https://github.com/user-attachments/assets/923dbc9c-9234-477d-a70d-6c9a9cf26797" />
<img width="1650" height="736" alt="Screenshot 2026-12-19 031911" src="https://github.com/user-attachments/assets/bbf9fc9e-9699-4246-8299-9c9ba431bf58" />
<img width="1650" height="740" alt="Screenshot 2026-12-19 031951" src="https://github.com/user-attachments/assets/3eea6afe-8cb1-4d06-9444-6ca702c658d7" />
<img width="1648" height="741" alt="Screenshot 2026-12-19 032021" src="https://github.com/user-attachments/assets/0bc89c69-51ee-4e16-a3d3-846674adada7" />
<img width="1648" height="738" alt="Screenshot 2026-12-19 032046" src="https://github.com/user-attachments/assets/30201884-78aa-4998-9b3e-3240eee84573" />
<img width="262" height="142" alt="Screenshot 2026-12-19 032200" src="https://github.com/user-attachments/assets/43b5b2de-f2c6-4f1a-9318-33e41646007e" />
<img width="1067" height="737" alt="Screenshot 2026-12-19 032234" src="https://github.com/user-attachments/assets/bbd1f3b2-c735-4f61-bf58-f9884890deb3" />
<img width="1057" height="740" alt="Screenshot 2026-12-19 032405" src="https://github.com/user-attachments/assets/10f729df-7ab6-4c48-a9ed-d86f984f7ac4" />
