# تعليمات رفع موقع Tanmiya Finance على Firebase Hosting

## معلومات المشروع

- **اسم المشروع**: Tanmiya Finance
- **معرف المشروع**: tanmiya-finance
- **رابط الموقع**: https://tanmiya-finance.web.app
- **رابط بديل**: https://tanmiya-finance.firebaseapp.com

## الملفات الجاهزة

تم إنشاء جميع الملفات المطلوبة في المجلد `/home/ubuntu/tanmiya-finance/`:

1. **index.html** - الصفحة الرئيسية للموقع
2. **sitemap.xml** - خريطة الموقع لمحركات البحث
3. **firebase.json** - ملف إعدادات Firebase
4. **.firebaserc** - ملف ربط المشروع

## خطوات الرفع باستخدام Firebase CLI

### الطريقة 1: الرفع من جهازك المحلي

1. **تثبيت Firebase CLI** (إذا لم يكن مثبتاً):
```bash
npm install -g firebase-tools
```

2. **تسجيل الدخول إلى Firebase**:
```bash
firebase login
```

3. **الانتقال إلى مجلد المشروع**:
```bash
cd /home/ubuntu/tanmiya-finance
```

4. **رفع الموقع**:
```bash
firebase deploy --only hosting
```

### الطريقة 2: الرفع باستخدام GitHub Actions (موصى بها)

1. قم برفع الملفات إلى مستودع GitHub
2. أضف Firebase Token كـ Secret في GitHub:
   - انتقل إلى Settings > Secrets and variables > Actions
   - أضف Secret جديد باسم `FIREBASE_TOKEN`
   - احصل على Token باستخدام: `firebase login:ci`

3. أنشئ ملف `.github/workflows/deploy.yml`:
```yaml
name: Deploy to Firebase Hosting
on:
  push:
    branches:
      - main
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: '${{ secrets.GITHUB_TOKEN }}'
          firebaseServiceAccount: '${{ secrets.FIREBASE_TOKEN }}'
          channelId: live
          projectId: tanmiya-finance
```

### الطريقة 3: الرفع اليدوي عبر Firebase Console

**ملاحظة**: Firebase Hosting لا يدعم الرفع المباشر عبر الواجهة. يجب استخدام CLI أو GitHub Actions.

## إعدادات Firebase Configuration

تم تسجيل إعدادات Firebase في ملف `firebase-config.txt`:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyD0oqOB-y0ss8zLMyURbo1YPeqLScFpkWWc",
  authDomain: "tanmiya-finance.firebaseapp.com",
  projectId: "tanmiya-finance",
  storageBucket: "tanmiya-finance.firebasestorage.app",
  messagingSenderId: "844996804912",
  appId: "1:844996804912:web:31d5c03bd2e57cf0fdc8f5",
  measurementId: "G-L0GEB8B5YJ"
};
```

## المميزات المتاحة في الموقع

- ✅ حاسبة تمويل تفاعلية
- ✅ تحويل مباشر إلى واتساب
- ✅ تصميم متجاوب (Responsive)
- ✅ SEO محسّن
- ✅ Sitemap لمحركات البحث
- ✅ Google Analytics مفعّل

## استكشاف الأخطاء

### خطأ: "Failed to authenticate"
```bash
firebase logout
firebase login
```

### خطأ: "Permission denied"
تأكد من أنك مسجل دخول بالحساب الصحيح:
```bash
firebase projects:list
```

### خطأ: "Project not found"
تحقق من ملف `.firebaserc` وتأكد من أن `projectId` صحيح.

## الدعم

للمساعدة، راجع:
- [Firebase Hosting Documentation](https://firebase.google.com/docs/hosting)
- [Firebase CLI Reference](https://firebase.google.com/docs/cli)

---

**تم إنشاء هذا الملف تلقائياً بواسطة Manus AI**
