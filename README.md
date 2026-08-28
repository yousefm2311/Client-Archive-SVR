<div align="center">
  <img src="public/icon-192.png" alt="Project Logo" width="120" />

  # Client Archive Server (ArchiveSVR) 🗄️

  **نظام حديث مبني بـ Next.js لإدارة أرشفة ملفات العملاء، يربط بين قواعد البيانات القديمة (MSSQL) ونظام الأرشفة الحديث (MongoDB & Archive Service) مع تحكم كامل بالصلاحيات.**

  [![Next.js](https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
  [![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
  [![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
  [![MSSQL](https://img.shields.io/badge/MSSQL-CC292B?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)](https://www.microsoft.com/en-us/sql-server/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
</div>

---

## 📖 نظرة عامة (Overview)

هذا المشروع هو عبارة عن **منصة أرشفة وإدارة مستندات العملاء** للشركات التي تمتلك فروعاً متعددة. 
يحل النظام مشكلة التعامل مع الملفات الورقية أو الأنظمة القديمة عبر نقلها إلى بيئة سحابية آمنة. حيث يقوم بالاتصال بقاعدة بيانات SQL Server لاسترجاع بيانات الفروع، ويعتمد على MongoDB لإدارة سجلات العملاء، المستندات، وسجلات التدقيق (Audit Logs). بالإضافة إلى ذلك، يقوم المشروع بلعب دور الـ API Gateway للاتصال بخدمة أرشفة خارجية Archive Service لرفع وتحميل الملفات بشكل آمن.

---

## ✨ المميزات الأساسية (Key Features)

*   **🛡️ مصادقة وحماية متقدمة (JWT Auth):** نظام تسجيل دخول آمن باستخدام (JOSE) للتعامل مع الـ Cookies، مع تحكم صارم بالصلاحيات بناءً على أدوار المستخدمين وفروعهم (RBAC).
*   **🏢 إدارة الفروع والعملاء:** دمج بيانات الفروع (Branches) من قاعدة بيانات MSSQL القديمة (Legacy System)، وإنشاء وإدارة ملفات العملاء داخلياً على MongoDB.
*   **📂 إدارة المستندات (Document Management):** رفع المستندات واستعراضها وحذفها، بالإضافة إلى تحميلها في شكل ملفات مضغوطة (ZIP) بالاعتماد على خادم أرشفة مخصص.
*   **📊 سجلات التدقيق (Audit Logs):** تتبع دقيق لكل حركة تتم على النظام (إنشاء عميل، رفع ملف، تحميل، أو حذف) مع تسجيل بيانات المستخدم وعنوان الـ IP ووقت العملية لضمان أعلى معايير الأمان.
*   **📈 التقارير والإحصائيات:** لوحات تحكم متقدمة تقدم تقارير عن عدد المستندات، ومساحات الأرشفة المستهلكة، وفلترة متقدمة حسب الفروع.

---

## 🏗 بنية النظام والتقنيات (Architecture & Tech Stack)

يعتمد النظام على **هيكلية الخدمات المصغرة جزئياً (Partial Microservices Architecture)** حيث تنفصل خدمة تخزين الملفات (Archive Service) عن واجهة العرض وإدارة البيانات (هذا المشروع).

*   **إطار العمل الأساسي (Framework):** [Next.js 15+ (App Router)](https://nextjs.org/)
*   **الواجهات الأمامية (Frontend):** React 19, Tailwind CSS, Zod, React Hook Form
*   **قواعد البيانات (Databases):** 
    *   MongoDB / Mongoose: لتخزين سجلات العملاء، الـ Audit Logs، وتفاصيل المستندات.
    *   MS SQL Server (mssql): للاتصال بنظام الحضور/الفروع القديم (Legacy System) لاستيراد أسماء وبيانات الفروع.
*   **إدارة الحالة والـ API:** يتم عبر Server Components و Server Actions و API Routes الخاصة بـ Next.js.

### 📁 هيكلة المشروع (Directory Structure)

`	ext
Client-Archive-SVR/
├── app/                  # مسارات النظام (Pages & API Routes)
│   ├── api/              # واجهات برمجة التطبيقات (Auth, Archives, Clients, Logs)
│   ├── clients/          # واجهات إدارة وعرض بيانات العملاء
│   ├── documents/        # واجهات استعراض المستندات
│   ├── owner-logs/       # سجلات النظام للمدراء
│   ├── reports/          # تقارير الأرشفة
│   └── transfer/         # أدوات نقل المستندات
├── components/           # المكونات المشتركة (UI Components, Cards, Rows)
├── lib/                  # مكتبات مساعدة (Auth, DB Connections, Validations)
│   ├── mongo.ts          # إعدادات الاتصال بـ MongoDB
│   ├── sql.ts            # إعدادات الاتصال بـ SQL Server
│   └── archive-*.ts      # وظائف التعامل مع سيرفر الأرشفة الخارجي
├── models/               # مخططات قاعدة البيانات (Mongoose Schemas)
│   ├── Archive.ts
│   ├── AuditLog.ts
│   ├── Client.ts
│   └── ClientDocument.ts
└── types/                # تعريفات الـ Typescript
`

---

## 🚀 دليل التشغيل (Getting Started)

### متطلبات التشغيل (Prerequisites)
*   [Node.js](https://nodejs.org/) (إصدار 20 أو أحدث)
*   [MongoDB](https://www.mongodb.com/) (محلية أو سحابية)
*   قاعدة بيانات SQL Server (للاتصال بجدول الفروع)
*   خادم الأرشفة (Archive Service) شغال ومربوط بالشبكة.

### خطوات التثبيت (Installation)

1. **نسخ المستودع:**
   `ash
   git clone https://github.com/your-org/Client-Archive-SVR.git
   cd Client-Archive-SVR
   `

2. **تثبيت الحزم البرمجية:**
   `ash
   npm install
   `

3. **إعداد متغيرات البيئة:**
   قم بإنشاء ملف .env أو .env.local وقم بملء البيانات التالية:
   `env
   # إعدادات التطبيق الأساسية
   NODE_ENV=development
   
   # JWT & Auth
   JWT_SECRET=your_super_secret_key_here
   JWT_COOKIE_NAME=auth_token
   JWT_EXPIRES_IN=12h
   JWT_MAX_AGE=43200
   
   # MongoDB Connection
   MONGO_URI=mongodb://localhost:27017/client_archive_db
   
   # MS SQL Server Connection
   SQL_SERVER=192.168.x.x
   SQL_DATABASE=YourDatabase
   SQL_USER=sa
   SQL_PASSWORD=your_password
   SQL_PORT=1433
   SQL_ENCRYPT=false
   
   # Archive External Service
   ARCHIVE_SERVICE_URL=http://localhost:5000
   NEXT_PUBLIC_ARCHIVE_SERVICE_URL=http://localhost:5000
   NEXT_PUBLIC_MAX_FILE_SIZE_MB=50
   `

4. **تشغيل خادم التطوير:**
   `ash
   npm run dev
   `
   سيتم تشغيل المشروع على الرابط: http://localhost:3000

---

## 🔒 الأمان والصلاحيات (Security & Roles)

يعتمد النظام على صلاحيات مبنية على أدوار المستخدمين والفروع (Branches).
*   لا يمكن للمستخدم العادي الإطلاع إلا على عملاء فرعه والمستندات الخاصة بهم.
*   هناك صلاحيات خاصة (Super Admins / Owners) يمكنهم استعراض Owner Logs لمراقبة حركات النظام والتدقيق على عمليات الرفع والحذف.
*   تتم حماية كافة مسارات الـ API للتحقق من صحة توقيع الـ JWT Cookie في كل طلب.

---

## 📄 الترخيص (License)
هذا المشروع مخصص للاستخدام الداخلي (Private & Confidential). غير مصرح بنشره ككود مفتوح المصدر دون الرجوع لإدارة النظام.
