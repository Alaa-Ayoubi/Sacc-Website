# قاعدة البيانات: محليًا على جهازك ثم على Neon

هذا الدليل يجهّز قاعدة بيانات PostgreSQL على حاسوبك، تملؤها وتراجع محتواها
من لوحة التحكم، ثم تنقلها كما هي إلى مشروع جديد على [Neon](https://neon.tech)
يتصل به الخادم المنشور على Render.

الأوامر مكتوبة لـ **PowerShell على Windows**. على macOS أو Linux هي نفسها،
باستثناء ما هو مذكور بجانبه.

---

## ما تحتاجينه مرة واحدة

- **Docker Desktop**: لتشغيل PostgreSQL دون تثبيته على الجهاز.
- **Python 3.12**.
- **Git**، ونسخة من المستودع على جهازك.

---

## الجزء الأول: قاعدة بيانات محلية على جهازك

### 1. شغّلي PostgreSQL

```powershell
cd backend
docker compose up -d
```

يشغّل هذا PostgreSQL 18 على المنفذ `5433`، وهو إصدار مشروع Neon نفسه. يقبل الاتصال من
جهازك وحده، لا من الأجهزة الأخرى على الشبكة. البيانات محفوظة في مجلد Docker
اسمه `sacc_pgdata`، فلا تضيع عند إطفاء الجهاز. لإيقافه: `docker compose stop`.

### 2. ملف الإعدادات

انسخي `.env.example` إلى ملف جديد اسمه `.env` داخل `backend`، وعدّلي فيه ثلاث
قيم:

- **DEBUG**: اجعليها `True`.
- **SECRET_KEY**: أي نص طويل عشوائي من اختيارك.
- **DATABASE_URL**: العنوان المكتوب في أول ملف `docker-compose.yml`، وهو عنوان
  قاعدة Docker المحلية.

ملف `.env` لا يُرفع إلى GitHub أبدًا، فالمستودع يتجاهله تلقائيًا.

### 3. بيئة Python والجداول والمحتوى

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python manage.py migrate
.venv\Scripts\python manage.py seed_content
.venv\Scripts\python manage.py createsuperuser
```

على macOS أو Linux استبدلي `.venv\Scripts\python` بـ `.venv/bin/python`.

- `seed_content` يملأ المحتوى الحقيقي باللغتين: الخدمات والمشاريع والقيادة،
  وساعات العمل الصحيحة (السبت – الخميس، والجمعة مغلق).
- `createsuperuser` يُنشئ حساب المدير. احفظي اسمه وكلمة مروره، فهو نفسه
  الحساب الذي ستدخلين به على الخادم المنشور بعد النقل.

### 4. شغّلي الخادم وراجعي المحتوى

```powershell
.venv\Scripts\python manage.py runserver
```

- لوحة التحكم: http://localhost:8000/admin
- فحص الاتصال بالقاعدة: http://localhost:8000/api/v1/health/
  يجب أن يظهر `"database":"ok"`.

لرؤية الموقع نفسه متصلًا بهذه القاعدة، افتحي نافذة ثانية:

```powershell
cd frontend
npm install
npm run dev
```

ثم افتحي http://localhost:5173

---

## الجزء الثاني: النقل إلى Neon

### 1. مشروع Neon

المشروع المنشور هو `sacc-oregon` (`misty-night-84791837`، الفرع `main`). يعمل
بـ PostgreSQL 18 في منطقة AWS US West 2 (Oregon)، وهي منطقة خادم Render نفسها،
فلا يعبر كل طلب أمريكا ذهاباً وإياباً. قاعدة Docker المحلية على الإصدار 18
أيضًا، فتعمل أوامر النسخ الاحتياطي بينهما دون تعارض.

إذا أنشأتِ مشروع Neon جديداً يوماً ما، فاختاري المنطقة نفسها التي فيها خادم
Render (`oregon` في `render.yaml`)، وإلا عاد البطء.

المشروع القديم `square-violet-63544729` في Ohio نُقلت بياناته كاملة إلى
`sacc-oregon` في 25 نوفمبر 2026، وبقي احتياطاً. يمكن حذفه بعد التأكد من أن كل
شيء يعمل.

من صفحة المشروع في console.neon.tech انسخي **Connection string** بهذه الشروط:

- اختاري الاتصال **المباشر**، أي غير المفعّل عليه **Connection pooling**،
  فيكون العنوان بدون كلمة `-pooler`.
- يجب أن ينتهي الرابط بـ `?sslmode=require`، وانسخيه كما هو دون تعديل.

لا تلصقي هذا الرابط في أي محادثة أو ملف داخل المستودع، فهو يحتوي كلمة
المرور.

### 2. انسخي القاعدة المحلية إلى Neon

من داخل مجلد `backend`، والقاعدة المحلية تعمل:

```powershell
docker compose exec db pg_dump -U sacc -Fc -f /tmp/sacc.dump sacc
docker compose exec db pg_restore --no-owner --no-acl -d "ضعي-هنا-رابط-Neon" /tmp/sacc.dump
```

- الأمر الأول يأخذ نسخة كاملة من قاعدتك المحلية: الجداول والمحتوى وحساب
  المدير.
- الأمر الثاني يكتبها في Neon.

يعمل الأمران داخل حاوية Docker، فلا حاجة لتثبيت أدوات PostgreSQL على جهازك.
ضعي رابط Neon بين علامتي التنصيص `" "`.

### 3. اربطي الخادم المنشور بالقاعدة الجديدة

1. في لوحة Render افتحي خدمة **sacc-backend** ثم **Environment**.
2. ضعي رابط Neon في **DATABASE_URL** ثم **Save Changes**.
3. من صفحة الخدمة اختاري **Manual Deploy** ثم **Deploy latest commit**.

أثناء النشر يتحقق الخادم من الجداول، ويرى أن المحتوى موجود فلا يكتب فوقه.

### 4. تحققي

- افتحي `https://sacc-backend-894t.onrender.com/api/v1/health/`: يجب أن يظهر
  `"database":"ok"`. الخدمة المجانية تنام عند عدم الاستخدام، فقد تستغرق أول
  مرة دقيقة.
- ادخلي `/admin` على الخادم نفسه بحساب المدير الذي أنشأتِه محليًا.
- أرسلي طلبًا تجريبيًا من نموذج «اطلب عرض سعر» في الموقع، وتأكدي أنه ظهر في
  لوحة التحكم.

---

## رابطا Neon: المجمَّع والمباشر

يعطي Neon رابطين للقاعدة نفسها، ويكتبهما الأمر `neon env pull` (أو
`neon deploy`) في ملف `.env.local` في جذر المشروع:

- **`DATABASE_URL`**: الرابط المجمَّع (pooled)، وعنوانه ينتهي بـ `-pooler`. هو
  لاستخدام الموقع العادي.
- **`DATABASE_URL_UNPOOLED`**: الرابط المباشر. هو لترحيل الجداول، والنسخ
  الاحتياطي واستعادته، وتشغيل الاختبارات.

الخادم مهيأ للتعامل مع الرابطين:
- يقرأ `.env.local` تلقائيًا عند التشغيل على جهازك.
- يتعرّف على الرابط المجمَّع من كلمة `-pooler` في عنوانه، فيضبط إعداداته له
  تلقائيًا.
- ملف البناء على Render (`build.sh`) يرحّل الجداول عبر الرابط المباشر متى
  وُجد.

لذلك ضعي في لوحة Render **المتغيّرين معًا**: `DATABASE_URL` و
`DATABASE_URL_UNPOOLED`.

لتشغيل الترحيل أو الاختبارات على جهازك مقابل Neon، فعّلي الرابط المباشر بهذا
الإعداد:

```powershell
$env:DB_USE_DIRECT="True"; .venv\Scripts\python manage.py migrate
```

(على macOS أو Linux: `DB_USE_DIRECT=True .venv/bin/python manage.py migrate`)

ولنسخ قاعدتك المحلية إلى Neon بأمر `pg_restore` في الجزء الثاني، استخدمي
**الرابط المباشر** أيضًا.

---

## النسخ الاحتياطي اليومي

خطة Neon المجانية تحتفظ بتاريخ ست ساعات فقط. لذلك تأخذ مهمة GitHub Actions
(`.github/workflows/backup.yml`) نسخة كاملة من القاعدة كل ليلة، الساعة 02:17
بتوقيت السعودية، وتشفّرها، وتحفظها 90 يوماً.

### الإعداد مرة واحدة

في GitHub: Settings ثم Secrets and variables ثم Actions، أضيفي سرّين:

- `BACKUP_DATABASE_URL`: رابط Neon **المباشر** (الذي لا يحتوي `-pooler`).
- `BACKUP_PASSPHRASE`: كلمة سر طويلة عشوائية. احفظيها أيضاً خارج GitHub، في
  مدير كلمات السر مثلاً: بدونها لا يمكن فتح أي نسخة.

ثم من تبويب Actions شغّلي «Database backup» يدوياً مرة (Run workflow) وتأكدي
أنه نجح.

لماذا التشفير؟ المستودع عام، وملفات المهام قابلة للتنزيل لأي مستخدم GitHub.
النسخة فيها الطلبات والسير الذاتية وحساب المدير، فلا تُرفع إلا مشفّرة.

### الاستعادة

تحتاجين برنامج `gpg` (من Gpg4win، أو الموجود مع Git Bash)، و`pg_restore`
بالإصدار 18 أو أحدث: الإصدارات الأقدم لا تقرأ نسخة صنعها `pg_dump` 18. إن لم
يكن عندك، استخدمي `pg_restore` من حاوية Docker المحلية كما في التجربة أدناه.

1. من تبويب Actions افتحي «Database backup» ثم التشغيل الذي تريدينه، ونزّلي
   الملف من قسم Artifacts، وفكّي ضغط ملف zip لتجدي داخله ملف `.dump.gpg`.
2. فكّي التشفير، وسيطلب gpg كلمة السر `BACKUP_PASSPHRASE`:

   ```powershell
   gpg --output sacc.dump --decrypt sacc-YYYY-MM-DDTHHMMZ.dump.gpg
   ```

   استخدمي `--output` لا `>`: في PowerShell 5 يغيّر `>` ترميز ما يكتبه
   فيتلف ملف النسخة.
3. اكتبيها في القاعدة:

   ```powershell
   pg_restore --no-owner --no-privileges --clean --if-exists -d "رابط-القاعدة-المباشر" sacc.dump
   ```

جرّبي الاستعادة أولاً على فرع Neon جديد أو على قاعدة مؤقتة، لا على القاعدة
المنشورة. احذفي `sacc.dump` بعد الانتهاء: المستودع يتجاهل ملفات `.dump`، لكنها
بيانات خاصة.

### تجربة الاستعادة على قاعدة مؤقتة

للتأكد أن نسخة ما سليمة دون لمس Neon ولا قاعدتك المحلية `sacc`، استعيديها في
قاعدة مؤقتة داخل PostgreSQL 18 المحلي. من داخل مجلد `backend`، بعد الخطوة 2:

```powershell
docker compose up -d --wait
docker compose cp sacc.dump db:/tmp/sacc.dump
docker compose exec db dropdb -U sacc --if-exists sacc_restore_test
docker compose exec db createdb -U sacc sacc_restore_test
docker compose exec db pg_restore -U sacc --no-owner --no-privileges --exit-on-error -d sacc_restore_test /tmp/sacc.dump
docker compose exec db psql -U sacc -d sacc_restore_test -c "\dt"
docker compose exec db psql -U sacc -d sacc_restore_test -c "select count(*) from auth_user;"
```

- `--wait` ينتظر حتى يصبح PostgreSQL جاهزاً، فلا يفشل `createdb` بعده.
- `dropdb --if-exists` يحذف قاعدة مؤقتة بقيت من محاولة سابقة، فتعمل إعادة
  المحاولة.

النسخة سليمة إذا انتهى `pg_restore` دون خطأ، وظهرت جداول الموقع، وكان عدد
المستخدمين 1 على الأقل (حساب المدير).

**بعد التجربة، نجحت أو فشلت أو توقفتِ في منتصفها**، احذفي القاعدة المؤقتة ونسختَي
`sacc.dump` غير المشفّرتين، في الحاوية وعلى جهازك. هذه الأوامر لا تفشل إن كان
شيء منها محذوفاً من قبل:

```powershell
docker compose exec db dropdb -U sacc --if-exists sacc_restore_test
docker compose exec db rm -f /tmp/sacc.dump
Remove-Item sacc.dump -ErrorAction SilentlyContinue
```

---

## بعد تعديل المحتوى من لوحة التحكم

لا شيء تفعلينه. كل حفظ أو حذف لمحتوى في لوحة التحكم يطلب من Render إعادة بناء
الموقع، والبناء يأخذ المحتوى من الخادم، فيظهر التعديل خلال دقائق.

يعمل هذا حين يكون `RENDER_DEPLOY_HOOK_URL` مضبوطاً في إعدادات خدمة
`sacc-backend` على Render: انسخيه من خدمة `sacc-site` ثم Settings ثم Deploy
Hook. هذا الرابط سرّ، فلا تضعيه في المستودع.

الملف `frontend/src/data/site-content.json` يبقى نسخة احتياطية: يُبنى منها
الموقع فقط إذا تعذّر الوصول إلى الخادم أثناء البناء. لتحديثه:

```powershell
.venv\Scripts\python manage.py export_site_data --frontend
```
