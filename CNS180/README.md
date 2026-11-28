# CNS180 — The Digital Pulse of Enterprise Communication

### By Nova Smart Solutions

> In a fast-moving organization, information that arrives late has no value. CNS180 is more than a messaging tool: it is a command-and-control system that keeps sensitive information flowing between departments with strong security and full transparency.

<br>

<img src="../images/cns180-dashboard.png" alt="CNS180 dashboard" width="100%">

<br>

## 🚀 Key Features

### 📱 Accountability Tracking
* **No more "I didn't see the notice":** A dashboard shows exactly who read each notice, when, and who has not read it yet.
* **Live read log:** Follow every notice from publication to the last reader.

<br>

<img src="../images/cns180-audit-log.png" alt="Audit and accountability log" width="100%">

<br>

### 📊 Reports & Analytics
* **Notices turned into numbers:** A built-in reporting engine supports management decisions.
* **Periodic reports:** Daily, weekly and monthly views of department activity and response rates.
* **Statistics:** Published, pending and archived notices, and the most active departments.
* **Export:** Reports exported as PDF, ready for management meetings.

### 🛡️ Granular Permissions
* **Complex security, simple interface:** Roles follow the organization's structure.
* **Senior management:** Organization-wide publishing and access to reports.
* **Customer service:** Receives notices from technical departments to answer customers faster.

<br>

<img src="../images/cns180-user-management.png" alt="User management and roles" width="100%">

<br>

### ✅ Approval & Quality Control
* A dedicated review page: organization-wide notices are published only after approval, so official information goes out accurate and professional.

<br>

<img src="../images/cns180-pending-approvals.png" alt="Pending approvals" width="100%">

<br>

### 🗑️ Deleted Notices Log (Senior Management Only)
* Every deleted notice is kept with who deleted it and when, and can be restored or permanently removed by senior management only.

<br>

<img src="../images/cns180-deleted-log.png" alt="Deleted notices log" width="100%">

<br>

### 🔔 Real-Time Notifications
* Notices reach the browser and the Android app instantly (SignalR and Firebase) with no page refresh. Built for environments that need fast response, such as call centers and multi-department companies.

### 💬 Collaboration
* Comments on notices, pinning important notices, a Knowledge Base, a most-active-employees board and a built-in assistant for questions about notices.
* Light and dark themes.

<br>

<img src="../images/cns180-notification-radar-dark.png" alt="Notification radar, dark theme with assistant" width="100%">

<br>

### 🎯 Team-Based Targeting
* Team leaders can target notices to specific teams within a department, so instructions reach only the people concerned.

<br>

<img src="../images/cns180-notification-radar-light.png" alt="Notification radar" width="100%">

<br>

---

### 🛠️ Technical Overview
* **Platforms:** Web app (Blazor WebAssembly) and Android app (.NET MAUI).
* **Backend:** ASP.NET Core 9 with Clean Architecture (migration to .NET 10 in progress), EF Core, SQL Server.
* **Real-time delivery:** SignalR and Firebase Cloud Messaging.
* **Security:** TOTP and biometric authentication, role-based access, SHA-256 hash-chained audit log, rate limiting.
* **Penetration testing:** Internal assessment across 13 scenarios (Kali Linux, OWASP ZAP); findings fixed and re-verified.
* **Languages:** Arabic, English, Turkish and Kurdish.
