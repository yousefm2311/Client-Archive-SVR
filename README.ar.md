<div align="center">
  <img src="public/icon-192.png" alt="Project Logo" width="120" />

  # Client Archive Server (ArchiveSVR) 🗄️

  **نظام حديث متكامل مبني بـ Next.js لإدارة أرشفة ملفات العملاء، يربط بين قواعد البيانات القديمة (MSSQL) ونظام الأرشفة الحديث (MongoDB & Archive Service) مع نظام أمان متقدم وتحكم صارم بالصلاحيات.**

  [![Next.js](https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
  [![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
  [![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
  [![MSSQL](https://img.shields.io/badge/MSSQL-CC292B?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)](https://www.microsoft.com/en-us/sql-server/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

  <br />

  [🇬🇧 Read in English](README.md)
</div>

---

## 📖 نظرة عامة شاملة (Comprehensive Overview)

مشروع **Client Archive Server** هو منصة احترافية على مستوى المؤسسات (Enterprise-grade) لإدارة وأرشفة مستندات العملاء للشركات التي تمتلك فروعاً جغرافية متعددة. تم تصميم النظام لحل مشكلة التحول الرقمي من الأنظمة الورقية أو القديمة إلى بيئة سحابية آمنة ومنظمة.

هذا النظام لا يعمل كبرنامج تقليدي (Monolith)، بل يعمل كـ **واجهة مستخدم (Frontend) وبوابة واجهات برمجية (API Gateway/Proxy)** في نفس الوقت:
- يقوم بإدارة **ملفات العملاء، سجلات التدقيق (Audit Logs)، والبيانات الوصفية للمستندات (Metadata)** داخلياً باستخدام **MongoDB**.
- يتصل بشكل مباشر بالـ **نظام القديم (Legacy System) عبر SQL Server** لجلب وتزامن بيانات الفروع والصلاحيات دون الحاجة لتكرار البيانات.
- يقوم بتخفيف الضغط على الخادم الأساسي من خلال تمرير (Proxying) عمليات الرفع والتحميل الكبيرة لتتم معالجتها عبر خادم أرشفة خارجي مخصص (**Archive Service**).

---

## ✨ تفاصيل الميزات الأساسية (Deep-Dive Features)

### 🛡️ 1. نظام المصادقة والصلاحيات (Auth & RBAC)
- **الجلسات الآمنة (Stateless JWT):** مبنية باستخدام مكتبة jose لتشفير بيانات المستخدم وتخزينها في ملفات تعريف ارتباط (Cookies) من نوع httpOnly للحماية من هجمات XSS.
- **العزل على مستوى الفروع (Branch-Level Isolation):** يتم ربط الموظفين بفروعهم، حيث لا يُمكّن النظام أي موظف من الاستعلام، أو التعديل، أو رفع الملفات إلا للعملاء التابعين لفرعه فقط.
- **صلاحيات الإدارة العُليا:** يمتلك المدراء (Super Admins) تجاوزاً لصلاحيات الفروع، مما يسمح لهم بمشاهدة كل البيانات ومراقبة سجلات النظام الخاصة عبر لوحة Owner Logs.

### 🗃️ 2. بنية تخزين موزعة (Distributed Storage)
- **آلية تمرير الملفات (Proxy Uploads):** لا يقوم النظام بحفظ المستندات فعلياً على السيرفر، بل يقوم بتمرير بيانات multipart/form-data مباشرة إلى رابط الـ ARCHIVE_SERVICE_URL.
- **التعامل مع انقطاع الشبكة:** يحتوي النظام (rchive-upload.ts) على خوارزميات ذكية لإعادة المحاولة (Retry Mechanism & Exponential Backoff) لضمان نجاح رفع الملفات حتى في حال حدوث ضعف بالشبكة أو تأخر استجابة الخادم.

### 📊 3. سجلات التدقيق الصارمة (Audit Logging)
- يتم تسجيل أي حركة أو تعديل جذري بالنظام (مثل: إنشاء عميل، رفع ملف، تحميل، أو مسح) من خلال AuditLogModel.
- يتم حفظ تفاصيل دقيقة تشمل (نوع الحركة، حالتها، رقم الموظف، الفرع، كود العميل، عنوان الـ IP، ونوع المتصفح) مما يجعل النظام جاهزاً للخضوع للرقابة والتدقيق (Compliance Ready).

### 🏢 4. بيئة قواعد البيانات الهجينة (Hybrid Database)
- **Mongoose / MongoDB:** قاعدة البيانات الأساسية الحديثة التي يتم فيها حفظ كافة بيانات التطبيق وسجلاته.
- **MSSQL Connection Pool:** بركة اتصالات مُحسّنة (Connection Pool) مخصصة فقط لعمل استعلامات (Queries) لجدول [Attendance].[Code].[Branch] في السيرفر القديم لجلب بيانات الفروع لحظياً وبكفاءة.

---

## 🏗 بنية النظام والتقنيات (Architecture & Tech Stack)

### الواجهة الأمامية (Frontend)
- **إطار العمل:** React 19 + Next.js 15 (App Router).
- **التصميم:** Tailwind CSS (v4) مع تصميم يعتمد على متغيرات CSS مخصصة (globals.css) لدعم الثيمات (Light/Dark).
- **النماذج والتحقق (Forms):** دمج بين eact-hook-form و zod لضمان صحة البيانات المدخلة قبل إرسالها.

### الواجهة الخلفية (Backend & API)
- **الـ Routes:** مبنية على نظام Serverless API Routes في Next.js.
- **الـ ORM:** مكتبة Mongoose للتخاطب مع MongoDB، ومكتبة mssql للتخاطب مع SQL Server.

### 📁 تفاصيل هيكل المشروع (Directory Structure)

\\\	ext
Client-Archive-SVR/
├── app/                      # المجلد الرئيسي لمسارات Next.js
│   ├── api/                  # الـ API Gateway الداخلي
│   │   ├── archives/         # تمرير عمليات الرفع والتحميل للسيرفر الخارجي
│   │   ├── auth/             # تسجيل الدخول وإنهاء الجلسات (JWT)
│   │   ├── clients/          # العمليات الخاصة بالعملاء
│   │   ├── documents/        # مسح المستندات وإدارة بياناتها
│   │   ├── owner-logs/       # جلب سجلات التدقيق للمدراء
│   │   └── stats/            # جلب تقارير وإحصائيات الاستخدام
│   ├── clients/              # واجهات استعراض وإنشاء العملاء
│   ├── documents/            # واجهات البحث واستعراض المستندات
│   ├── owner-logs/           # لوحة تحكم بمراقبة حركات النظام
│   ├── reports/              # تقارير الاستخدام مقسمة على الفروع
│   └── transfer/             # أدوات نقل الملفات بين العملاء والفروع
├── components/               # مكونات React القابلة لإعادة الاستخدام (جداول، أزرار، النوافذ المنبثقة)
├── lib/                      # منطق النظام والمكتبات المشتركة
│   ├── auth.ts               # وظائف التحقق وتشفير الـ JWT
│   ├── mongo.ts              # إدارة الاتصال بـ MongoDB
│   ├── sql.ts                # اتصال دائم ومُحسن بـ SQL Server
│   ├── archive-*.ts          # التعامل الذكي (Retry) مع سيرفر الأرشفة الخارجي
│   ├── audit-log.ts          # وحدة تسجيل الـ Audit Logs
│   └── permissions*.ts       # قواعد التحقق من صلاحيات الفروع
├── models/                   # مخططات Mongoose لقواعد البيانات
│   ├── Archive.ts            # بيانات مساحات الأرشفة والحدود
│   ├── AuditLog.ts           # سجلات الرقابة والتدقيق
│   ├── Client.ts             # ملفات العملاء الأساسية
│   ├── ClientDocCounter.ts   # تتبع تسلسل ترقيم المستندات
│   └── ClientDocument.ts     # تفاصيل وروابط الملفات המؤرشفة
└── public/                   # الأصول الثابتة، الخطوط (Geist)، والأيقونات
\\\

---

## 🚀 دليل التشغيل والإعداد (Environment Setup)

### المتطلبات الأساسية (Prerequisites)
- [Node.js](https://nodejs.org/) (إصدار 20 أو أحدث).
- قاعدة بيانات **MongoDB** شغالة (محلية أو سحابية).
- خادم **SQL Server** يعمل ومتاح للاتصال.
- **خادم الأرشفة الخارجي (Archive Service)** قيد التشغيل.

### خطوات التثبيت

1. **نسخ المستودع**
   \\\ash
   git clone https://github.com/your-org/Client-Archive-SVR.git
   cd Client-Archive-SVR
   \\\

2. **تثبيت الحزم (Dependencies)**
   \\\ash
   npm install
   \\\

3. **إعداد متغيرات البيئة (Environment Variables)**
   قم بإنشاء ملف \.env\ في المسار الرئيسي وأضف التالي:
   \\\env
   # Application
   NODE_ENV=development

   # Authentication (JWT)
   JWT_SECRET=your_secure_random_string
   JWT_COOKIE_NAME=auth_token
   JWT_EXPIRES_IN=12h
   JWT_MAX_AGE=43200
   AUTH_COOKIE_SECURE=false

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

4. **تشغيل النظام (Development Server)**
   \\\ash
   npm run dev
   \\\
   سيتم تشغيل المشروع على الرابط \http://localhost:3000\.

---

## 📜 الترخيص (License)
هذا المشروع ملكية خاصة وسرية (Proprietary). يُمنع تماماً نسخ الأكواد، توزيعها، أو استخدامها خارج إطار المؤسسة المصرح لها.
