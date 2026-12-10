RIMA STORE FF — V14.6.7
======================

المشروع فيه جوج أجزاء منفصلين:
- PUBLIC/website: الموقع الذي ترسله للزبائن. ارفع محتويات هذا المجلد فقط إلى استضافة الموقع.
- PRIVATE_ADMIN: لوحة الإدارة الخاصة بك وملفات إعداد Supabase. لا ترفع هذا المجلد إلى الموقع العام.

إصلاحات V14.6.7:
- إضافة إعداد صلاحيات المسؤول: جدول public.admin_users ودالة public.is_admin().
- تجميع إعدادات المسؤول + ملفات الزبائن + الحظر + الصيانة + الخلفية + الإعلانات في ملف SQL واحد صحيح الفواصل والأسطر.
- إضافة تعليمات تفعيل حساب Admin الخاص بك بعد تشغيل SQL.

الخطوات المطلوبة مرة واحدة:
1) افتح Supabase الخاص بمشروع RIMA STORE FF.
2) افتح SQL Editor ثم New query.
3) افتح PRIVATE_ADMIN/supabase/00_INSTALL_ALL.sql في VS Code.
4) انسخ محتواه كاملاً والصقه في SQL Editor ثم اضغط Run.
5) بعد نجاحه، افتح Authentication ثم Users في Supabase وانسخ البريد الذي تستعمله لدخول لوحة Admin.
6) في SQL Editor افتح New query والصق هذا الأمر بعد استبدال YOUR_LOGIN_EMAIL ببريدك الحقيقي:

insert into public.admin_users (user_id)
select id from auth.users
where lower(email) = lower('YOUR_LOGIN_EMAIL')
on conflict (user_id) do nothing;

7) اضغط Run. يجب أن يظهر صف واحد مُضاف أو صفر إذا كان حسابك مضافاً من قبل. إذا ظهر صفر لأن البريد غير موجود، أنشئ/أكد حسابك أولاً في Authentication > Users.
8) شغّل لوحة Admin من PRIVATE_ADMIN حسب README_ADMIN.txt ثم افتح صفحة الحظر والصيانة والخلفية.

مهم جداً:
- لا تشغّل ملفات SQL الخمسة منفردة إذا شغّلت 00_INSTALL_ALL.sql؛ الملف الموحّد يحتوي عليها كلها.
- لا ترفع PRIVATE_ADMIN إلى Cloudflare Pages أو إلى ملفات الموقع العام.
- لا تضع SUPABASE_SERVICE_ROLE_KEY أو أي Secret Key داخل PUBLIC أو JavaScript أو ترسله في المحادثة.
- مفتاح Publishable الموجود في الموقع العام ليس هو Service Role Key.
- الحظر عبر معرّف المتصفح ليس معرّفاً دائماً للهاتف؛ حذف بيانات المتصفح أو استعمال متصفح آخر قد يغيّره.
- تم فحص سلامة ZIP وصياغة Python وJavaScript محلياً؛ لم يتم الاتصال بمشروع Supabase الحقيقي أو تنفيذ SQL عليه من هنا.
