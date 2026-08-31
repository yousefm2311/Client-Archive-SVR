<div align="center">
  <img src="public/icon-192.png" alt="Project Logo" width="120" />

  # Client Archive Server (ArchiveSVR) 🗄️

  **A modern Next.js 15+ platform for managing client document archives. It bridges legacy MSSQL databases with a modern MongoDB & external Archive Service ecosystem, featuring strict Role-Based Access Control (RBAC).**

  [![Next.js](https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
  [![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
  [![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
  [![MSSQL](https://img.shields.io/badge/MSSQL-CC292B?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)](https://www.microsoft.com/en-us/sql-server/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

  <br />

  [AR قراءة باللغة العربية (Read in Arabic)](README.ar.md)
</div>

---

## 📖 Comprehensive Overview

The **Client Archive Server** is an enterprise-grade document management and archiving system designed for organizations with distributed branches. It solves the challenge of migrating from physical or legacy file systems into a secure, cloud-ready environment.

Instead of operating as a monolith, this system acts as a **Frontend Interface and an API Gateway/Proxy**. 
- It maintains **Client Profiles, Audit Logs, and Document Metadata** internally using **MongoDB**.
- It integrates seamlessly with a **Legacy System (SQL Server)** to fetch and sync organizational branches and roles dynamically.
- It offloads heavy file processing by securely proxying upload and download streams to a dedicated external **Archive Service**.

---

## ✨ Deep-Dive Features

### 🛡️ 1. Advanced Authentication & RBAC
- **Stateless JWT Sessions:** Implemented using jose, storing encrypted payloads in secure httpOnly cookies.
- **Branch-Level Isolation:** Users are tied to specific organizational branches. Standard employees can only query, upload, and interact with clients belonging to their designated branch.
- **Special Permissions:** Super Admins / Owners can bypass branch restrictions to view system-wide data and monitor Owner Logs.

### 🗃️ 2. Distributed Architecture & Storage
- **Proxy Upload/Download Mechanism:** The server doesn't store physical documents locally. It streams multipart/form-data uploads directly to the external ARCHIVE_SERVICE_URL.
- **Resilient Network Handling:** The internal proxy (rchive-upload.ts) implements intelligent retry mechanisms, exponential backoff, and robust error handling for network timeouts or service unavailability.

### 📊 3. Extensive Audit Logging
- Every critical mutation in the system (e.g., client.create, file uploads, deletions, downloads) is explicitly logged via AuditLogModel.
- Logs capture the action, status, user ID, role, branch, client code, IP address, and browser User-Agent, making the system compliant with strict enterprise audit requirements.

### 🏢 4. Hybrid Database Ecosystem
- **Mongoose / MongoDB:** The source of truth for modern records (Clients, Counters, Archives, Audit Logs).
- **MSSQL Connection Pool:** A highly optimized connection pool (lib/sql.ts) specifically used to query the legacy [Attendance].[Code].[Branch] tables to keep branch data synchronized without data duplication.

---

## 🏗 System Architecture & Tech Stack

### Frontend
- **Framework:** React 19 + Next.js 15 (App Router)
- **Styling:** Tailwind CSS (v4) with Custom CSS variables for light/dark theming (globals.css).
- **State & Forms:** 
eact-hook-form paired with zod for robust schema validation.

### Backend & API
- **Route Handlers:** Next.js Serverless-style API Routes (/api/archives/*, /api/clients/*, /api/auth/*).
- **Database ORM:** Mongoose (MongoDB) + mssql (SQL Server).

### 📁 Detailed Directory Structure

\\\	ext
Client-Archive-SVR/
├── app/                      # Next.js App Router root
│   ├── api/                  # Backend API Gateway
│   │   ├── archives/         # Upload/Download proxy to external archive service
│   │   ├── auth/             # JWT Login, Logout, and Session endpoints
│   │   ├── clients/          # Client CRUD operations
│   │   ├── documents/        # Metadata fetching and physical file deletion
│   │   ├── owner-logs/       # Super-admin audit log fetching
│   │   └── stats/            # Dashboard statistics and reports API
│   ├── clients/              # UI: Client listing, creation, and profile view
│   ├── documents/            # UI: Global document search and viewing
│   ├── owner-logs/           # UI: System monitoring dashboard
│   ├── reports/              # UI: Branch and usage reporting
│   └── transfer/             # UI: Utilities for bulk document transferring
├── components/               # Reusable React UI Components (Headers, Modals, Tables)
├── lib/                      # Core Business Logic & Utilities
│   ├── auth.ts               # JWT signing and verification logic
│   ├── mongo.ts              # MongoDB connection caching
│   ├── sql.ts                # MSSQL Singleton Connection Pool
│   ├── archive-*.ts          # Resilient fetch/retry logic for external archive API
│   ├── audit-log.ts          # Centralized action logging utility
│   └── permissions*.ts       # Role and Branch based access validators
├── models/                   # Mongoose Database Schemas
│   ├── Archive.ts            # External Archive storage limits/usage
│   ├── AuditLog.ts           # System event logging schema
│   ├── Client.ts             # Client profiles
│   ├── ClientDocCounter.ts   # Sequential document numbering tracking
│   └── ClientDocument.ts     # Document metadata (Name, URL, Uploader)
└── public/                   # Static assets, manifests, and optimized Geist fonts
\\\

---

## 🚀 Environment Setup & Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) >= 20
- Running instance of **MongoDB**.
- Running instance of **SQL Server** (For branch mapping).
- The external **Archive Backend Service** running and accessible.

### Installation

1. **Clone the repository**
   \\\ash
   git clone https://github.com/your-org/Client-Archive-SVR.git
   cd Client-Archive-SVR
   \\\

2. **Install Dependencies**
   \\\ash
   npm install
   \\\

3. **Configure Environment Variables**
   Create a \.env\ file in the root directory:
   \\\env
   # Application
   NODE_ENV=development

   # Authentication (JWT)
   JWT_SECRET=your_secure_random_string
   JWT_COOKIE_NAME=auth_token
   JWT_EXPIRES_IN=12h
   JWT_MAX_AGE=43200
   AUTH_COOKIE_SECURE=false # Set to true in production with HTTPS

   # MongoDB Configuration
   MONGO_URI=mongodb://localhost:27017/client_archive_db

   # MSSQL Configuration (Legacy System)
   SQL_SERVER=192.168.1.100
   SQL_DATABASE=Attendance
   SQL_USER=sa
   SQL_PASSWORD=your_password
   SQL_PORT=1433
   SQL_ENCRYPT=false

   # External Archive Service Proxy
   ARCHIVE_SERVICE_URL=http://localhost:5000
   NEXT_PUBLIC_ARCHIVE_SERVICE_URL=http://localhost:5000
   NEXT_PUBLIC_MAX_FILE_SIZE_MB=50
   ARCHIVE_PROXY_MAX_RETRIES=2
   ARCHIVE_PROXY_TIMEOUT_MS=120000
   \\\

4. **Run the Development Server**
   \\\ash
   npm run dev
   \\\
   The application will be available at \http://localhost:3000\.

---

## 📜 License
This project is proprietary and confidential. Unauthorized copying, distribution, or usage of this codebase is strictly prohibited.
