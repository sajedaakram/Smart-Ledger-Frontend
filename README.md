# Smart Ledger — Frontend

واجهة لوحة تحكّم مالية ذكية (HTML/CSS/JavaScript + Chart.js) تتصل بـ Smart Ledger Backend.

Financial dashboard frontend (vanilla HTML/CSS/JS + Chart.js) that connects to the Smart Ledger Backend.

## التشغيل / Setup
الواجهة ملفات ثابتة، شغّلها بأي خادم ثابت:
```bash
# باستخدام Python
python -m http.server 3000

# أو npm
npm start
```
ثم افتح: http://localhost:3000

## الاتصال بالـ Backend / API Connection
الواجهة تستدعي الـ API عبر مسار نسبي معرّف في `app.js`:
```js
const API_BASE = '/api';
```
لذلك يجب تقديم الواجهة من نفس أصل (origin) الـ backend، أو عبر بروكسي يحوّل `/api` إلى الخادم.
لتطوير محلي على منفذين مختلفين، يمكن تعديل `API_BASE` إلى `http://localhost:5001/api`.

## الملفات / Files
- `index.html`  الصفحة الرئيسية
- `app.js`      كل منطق الواجهة
- `styles.css`  التنسيقات

## بيانات الدخول التجريبية / Demo Login
```
Email:    demo@smartledger.gr
Password: demo123
```
