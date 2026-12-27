# الفقيه فون

متجر الجوالات والإكسسوارات — إنشاء وتطوير: مازن النهاري.

## تنزيل التطبيق

[تنزيل APK لنظام Android](https://github.com/mazenalnhare-tech/faqih-phone/releases/latest/download/faqih-phone.apk)

امسح الباركود بالكاميرا لفتح رابط التنزيل:

![باركود تنزيل الفقيه فون](./download-qr.png)

## خدمة العملاء

- [776430171](tel:776430171)
- [775037430](tel:775037430)

## ملاحظة حول المنتجات

يدعم الإصدار المزامنة مع Firebase عند تفعيل Authentication وFirestore وStorage ونشر القواعد المرفقة مع المشروع.

إدارة المنتجات والأقسام متاحة لحساب المالك المصرّح به فقط عبر بريد وكلمة مرور Firebase.

لتفعيل مزامنة الكتابة، فعّل تسجيل الدخول بالبريد وكلمة المرور وأنشئ حساب المالك في Firebase Authentication، ثم شغّل من مجلد المشروع:

```bash
firebase login
firebase deploy --only firestore:rules,storage --project alfaqihphone
```
