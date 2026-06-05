# 🎛️ Astra — نظام الغرف الصوتية المؤقتة

بوت Discord احترافي لإدارة الغرف الصوتية المؤقتة مع لوحة تحكم تفاعلية كاملة.

---

## المتطلبات

- Node.js v18 أو أحدث
- Discord Bot Token
- صلاحيات البوت: `Manage Channels`, `Move Members`, `View Channels`, `Send Messages`, `Manage Messages`

---

## التثبيت المحلي

```bash
# 1. استنساخ المشروع
git clone <رابط المشروع>
cd Astra

# 2. تثبيت الحزم
npm install

# 3. إعداد متغيرات البيئة
cp .env.example .env
# ثم عدّل ملف .env بالقيم الصحيحة

# 4. تشغيل البوت
npm start
```

---

## متغيرات البيئة

| المتغير | الوصف |
|---|---|
| `TOKEN` | توكن البوت من Discord Developer Portal |
| `CLIENT_ID` | ID التطبيق (Application ID) |
| `GUILD_ID` | ID السيرفر |
| `JOIN_TO_CREATE_CHANNEL` | ID قناة "Join To Create" الصوتية |
| `CATEGORY_ID` | ID الفئة (Category) التي ستُنشأ فيها الغرف |

---

## إعداد السيرفر في Discord

1. **أنشئ فئة (Category)** خاصة بالغرف المؤقتة وانسخ ID الفئة.
2. **أنشئ قناة صوتية** باسم مثل `➕ إنشاء غرفة` داخل الفئة وانسخ ID القناة.
3. تأكد من أن البوت لديه صلاحيات **Manage Channels** و**Move Members** على الفئة.
4. ضع القيم في ملف `.env`.

---

## النشر على Railway

1. **ارفع المشروع على GitHub** (تأكد أن `.env` في `.gitignore`).
2. اذهب إلى [railway.app](https://railway.app) وأنشئ مشروعًا جديدًا.
3. اختر **Deploy from GitHub repo** واختر مستودعك.
4. اذهب إلى **Variables** وأضف جميع متغيرات البيئة من `.env.example`.
5. Railway سيكتشف `package.json` تلقائيًا ويشغّل `npm start`.
6. تأكد أن خيار **Restart Policy** مضبوط على `Always` لضمان الاستمرارية.

---

## هيكل المشروع

```
Astra/
├── src/
│   ├── index.js                  # نقطة الدخول الرئيسية
│   ├── events/
│   │   ├── ready.js              # حدث استعداد البوت
│   │   ├── voiceStateUpdate.js   # إنشاء وحذف الغرف ونقل الملكية
│   │   └── interactionCreate.js  # معالجة الأزرار والمودالز
│   ├── handlers/
│   │   ├── eventHandler.js       # تحميل الأحداث تلقائيًا
│   │   └── startupHandler.js     # تنظيف البيانات عند إعادة التشغيل
│   ├── utils/
│   │   ├── database.js           # قراءة وكتابة rooms.json
│   │   ├── embeds.js             # بناء Embeds
│   │   └── buttons.js            # بناء أزرار لوحة التحكم
│   └── database/
│       └── rooms.json            # قاعدة البيانات (JSON)
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

---

## الميزات

- ✅ إنشاء غرف صوتية مؤقتة فور دخول المستخدم لقناة JTC
- ✅ قناة نصية خاصة بكل غرفة مع لوحة تحكم تفاعلية
- ✅ قفل / فتح / إخفاء / إظهار الغرفة
- ✅ تغيير الاسم والحد الأقصى للأعضاء عبر Modal
- ✅ نقل الملكية لعضو داخل الغرفة
- ✅ حذف الغرفة يدويًا أو تلقائيًا عند إفراغها
- ✅ نقل الملكية تلقائيًا عند خروج المالك
- ✅ استعادة النظام عند إعادة تشغيل البوت
- ✅ حماية الأزرار: فقط المالك يمكنه التحكم

---

## الترخيص

MIT
