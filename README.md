# Global Bot Error Handler

> Keeps the bot from crashing on unexpected errors, logs them, and replies to the member politely instead of leaving “The application did not respond” when a command fails.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/global-error-handler)

**Language:** JavaScript  
`Discord` `Discord.js` `Error Handling` `Stability` `Logs` `Bot` `Code`

## 🚀 Setup
1. Put the code in an `errors.js` file next to `index.js` and import it at the top of `index.js`: `const { safeReply } = require('./errors');`
2. In `interactionCreate` wrap running the command: `try { await command.execute(i); } catch (e) { console.error(e); await safeReply(i, 'Something went wrong, try again'); }`
3. Start with {{Run command}}

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `errors.js` بجانب `index.js` واستورده في أول `index.js`: `const { safeReply } = require('./errors');`
2. في `interactionCreate` لف تنفيذ الأمر بـ `try { await command.execute(i); } catch (e) { console.error(e); await safeReply(i, 'صار خطأ، حاول مرة ثانية'); }`
3. شغّل {{أمر التشغيل}}

## 💻 Code

See [`errors.js`](errors.js).

## 📝 بالعربي

**كود معالج الأخطاء العام للبوت**

يمنع البوت من التوقف عند أي خطأ غير متوقع، ويسجّل الأخطاء، ويرد على العضو برسالة مهذبة بدل ما يطلع (التطبيق لم يستجب) لو فشل أمر.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/global-error-handler/releases)
