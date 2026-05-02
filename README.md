# ECLORIA — Historical Costumes & Collectibles

> متجر أردني جديد 2026 متخصص في الأزياء التاريخية الأصلية والمقتنيات النادرة

---

## نشر تلقائي على GitHub Pages — خطوات بسيطة

### الخطوة 1: رفع المشروع على GitHub

1. أنشئ **repo جديد** على github.com باسم `ecloria` (أو أي اسم تريد)
2. ارفع محتوى هذا ZIP كاملاً إلى الـ repo

### الخطوة 2: أضف مفتاح Groq كـ Secret

1. في الـ repo اذهب إلى: **Settings → Secrets and variables → Actions**
2. اضغط **New repository secret**
3. اسم السر: `VITE_GROQ_API_KEY`
4. القيمة: مفتاحك من [console.groq.com](https://console.groq.com) (مجاني)

### الخطوة 3: فعّل GitHub Pages

1. اذهب إلى: **Settings → Pages**
2. تحت **Source** اختر: **GitHub Actions**
3. خلاص! ✓

### الخطوة 4: انشر

- ادفع أي تعديل على branch `main` → الموقع ينشر تلقائياً
- أو اضغط **Actions → Deploy to GitHub Pages → Run workflow**

🌐 موقعك سيكون على: `https://YOUR_USERNAME.github.io/REPO_NAME/`

---

## Tech Stack

- React 18 + TypeScript + Vite
- Tailwind CSS + Lucide Icons
- Groq AI (Llama 4) — مباشر من المتصفح
- GitHub Pages + GitHub Actions

---

## تطوير محلي

```bash
cp .env.example .env
# أضف VITE_GROQ_API_KEY في ملف .env
pnpm install
pnpm dev
```

---

*Designed by هاشم (Hashim)*
