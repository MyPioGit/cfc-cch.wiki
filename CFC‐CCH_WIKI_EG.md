<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=128C7E&amp;height=180&amp;section=header&amp;text=CFC-CCH&amp;fontSize=48&amp;fontColor=ffffff&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=Create%20Custom%20History&amp;descAlignY=58&amp;descSize=16" alt="بانر CFC-CCH" width="100%" />
</div>

<h1 align="center">CFC-CCH</h1>

<p align="center">
  <strong>Create Custom History</strong><br />
  مكتبة ملف واحد لبناء تاريخ جروبات واتساب في بايليز.
</p>

<p align="center">
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_EN">English</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_ID">Bahasa Indonesia</a> |
  <b><a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_EG">العربية (مصر)</a></b> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_BR">Português (Brasil)</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_IN">हिन्दी (भारत)</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_MY">Bahasa Melayu (Malaysia)</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-20%2B-339933?style=for-the-badge&amp;logo=node.js&amp;logoColor=white" alt="Node.js 20+" />
  <img src="https://img.shields.io/badge/Baileys-7.x-25D366?style=for-the-badge" alt="Baileys 7.x" />
  <img src="https://img.shields.io/badge/JavaScript-ESM-F7DF1E?style=for-the-badge&amp;logo=javascript&amp;logoColor=black" alt="JavaScript ESM" />
  <img src="https://img.shields.io/badge/License-Personal%20Use-lightgrey?style=for-the-badge" alt="رخصة Personal Use" />
</p>

**CFC-CCH (Create Custom History)** مكتبة ملف واحد عشان تعمل وتبعت باندل تاريخ جروب واتساب مخصص عن طريق Baileys.

المكتبة بتدعم الرسائل النصية، الصور، الرسائل الخام، والرياكشنز مع مرسل ووقت ورسائل مقتبسة مخصصة.

> **مهم:** اقرأ [متطلبات سجل المجموعة](#متطلبات-سجل-المجموعة) قبل ما تستخدم CFC-CCH. جلسة انضمام الهدف والتوقيتات هما اللي بيحددوا إذا كان السجل هيظهر ولا لأ.

## المتطلبات

- Node.js 20+
- `@whiskeysockets/baileys`

## التثبيت

انقل `cFC.js` لمشروعك.

```js
import { CFC } from './cFC.js'
```

## البدء السريع

```js
const cfc = new CFC(sock)
const b = cfc.builder()

const m1 = b.addText('selamat datang', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860
})

const m2 = b.addText('omaga sepuh', {
  participant: '11111111@s.whatsapp.net',
  timestamp: 1792914861,
  quoted: m1
})

await b.send(m.chat, targetJid)
```

`send(groupJid, targetJid)` بيبعت الباندل للجروب وبيوجه السجل للهدف.

## حقول الرسالة

مطلوب:

```js
participant
timestamp
```

اختياري:

```js
fromMe
messageId
pushName
```

`fromMe` و`participant` و`messageId` و`timestamp` بيتخزنوا بره `message`.

## fromMe

`fromMe` موجود في `key.fromMe`.

```js
b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860,
  fromMe: false
})
```

```js
b.addText('gw juga', {
  participant: targetJid,
  timestamp: 1792914861,
  fromMe: true
})
```

`participant` لسه مطلوب حتى لو `fromMe` بيساوي `true`.

طريقة عرض سجل الجروب ممكن تحط `fromMe: true` و`fromMe: false` بشكل مختلف حسب جهاز الهدف. جرّب التركيبة اللي عايزها على جهاز الهدف.

## نص

```js
const m1 = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860
})
```

مع حقول اختيارية:

```js
const m1 = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860,
  fromMe: false,
  messageId: '3EB0CUSTOMID123',
  pushName: 'Nama'
})
```

## رياكشن

ضيف رياكشن لرسالة باستخدام `addReaction()`.

```js
const m = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860
})

b.addReaction(m, '👍', {
  participant: '6285899292940@s.whatsapp.net',
  timestamp: 1792914861
})
```

رياكشن عن طريق message ID:

```js
b.addReaction('3EB0CUSTOMID123', '👍', {
  participant: '6285899292940@s.whatsapp.net',
  timestamp: 1792914861
})
```

طريقة السلسلة:

```js
const m = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860
}).addReaction('👍', {
  participant: '6285899292940@s.whatsapp.net',
  timestamp: 1792914861
})
```

حقول الرياكشن:

```js
participant  // اللي عمل رياكشن
timestamp    // وقت الرياكشن، Unix بالثواني
fromMe       // اختياري، الافتراضي false
messageId    // اختياري، ID key الرياكشن
```

الرسالة الهدف لازم تكون موجودة في الباني بالفعل.

## صورة

هيلبر الصورة بيقبل مسار محلي، URL، Buffer، أو `imageMessage` جاهز.

### مسار محلي

```js
const img = await b.addImage('C:/images/foto.jpg', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914862,
  caption: 'nih fotonya'
})
```

### URL

```js
const img = await b.addImage('https://example.com/foto.jpg', {
  participant: '6285899292940@s.whatsapp.net',
  timestamp: 1792914863,
  caption: 'foto dari internet'
})
```

### Buffer

```js
const img = await b.addImage(buffer, {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914864
})
```

### imageMessage جاهز

```js
const img = await b.addImage(imageMessage, {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914865
})
```

## رسالة خام

```js
const m1 = b.addRaw({
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860,
  fromMe: false,
  messageId: '3EB0CUSTOMID123',
  pushName: 'Nama',
  message: {
    conversation: 'halo'
  }
})
```

`messageId` اختياري. لو مش موجود، CFC-CCH هيعمل واحد.

ممكن تستخدم message ID مخصص كهدف اقتباس:

```js
b.addText('balas', {
  participant: '11111111@s.whatsapp.net',
  timestamp: 1792914861,
  quoted: '3EB0CUSTOMID123'
})
```

## الرسائل المقتبسة

`quoted` بيقبل:

### رسالة من الباني

```js
const m1 = b.addText('halo', { ... })

b.addText('balas', {
  ...,
  quoted: m1
})
```

### Message ID من الباني

```js
const m1 = b.addText('halo', { ... })

b.addText('balas', {
  ...,
  quoted: m1.key.id
})
```

لو الـ ID بتاع رسالة موجودة في الباني، CFC-CCH بيجيب participant والرسالة المقتبسة أوتوماتيك.

### WebMessageInfo خام

```js
b.addText('balas', {
  ...,
  quoted: {
    key: {
      remoteJid: m.chat,
      fromMe: false,
      id: '3EB0ABC...',
      participant: '0@s.whatsapp.net'
    },
    message: {
      conversation: 'halo'
    }
  }
})
```

### الحد الأدنى الخام

```js
b.addText('balas', {
  ...,
  quoted: {
    id: '3EB0ABC...',
    participant: '0@s.whatsapp.net',
    message: {
      conversation: 'halo'
    }
  }
})
```

كمان ممكن تبعت object `m.quoted` من Baileys على طول.

## الاستخدام المتسلسل

ميثودز الباني ممكن تتسلسل.

```js
const m1 = new CFC(sock)
  .builder()
  .addText('halo', {
    participant: '0@s.whatsapp.net',
    timestamp: 1792914860
  })

await m1
  .addText('balas', {
    participant: '11111111@s.whatsapp.net',
    timestamp: 1792914861,
    quoted: m1.key.id
  })
  .send(m.chat, targetJid)
```

متاح على object الرسالة:

```js
m1.addText()
m1.addImage()
m1.addRaw()
m1.addReaction()
m1.send()
m1.builder
```

## متطلبات سجل المجموعة

- الهدف لازم يكون في الجروب وقت إرسال الباندل.
- التوقيتات لازم تكون في فترة الهدف ما كانش موجود في الجروب.
  - عضو جديد: بعد إنشاء الجروب، قبل ما الهدف ينضم.
  - إعادة انضمام: خلال الفترة اللي الهدف كان خارج الجروب.
  - عضو أصلي: مفيش حدث انضمام جديد، فالسجل ممكن مايظهرش.
- جلسة الانضمام الواحدة يفضل تستقبل باندل واحد.
- قبل ما تبعت تاني لنفس جلسة الانضمام، امسح أو اعمل revoke للباندل والإشعار اللي قبلها.
- لو التكرار لسه بيحصل، الهدف لازم يخرج وينضم تاني، أو تستخدم جروب جديد.

## الدوال

```js
const cfc = new CFC(sock)
const b = cfc.builder()

b.addText(text, options)
await b.addImage(source, options)
b.addRaw(options)
b.addReaction(target, emoji, options)

b.build()
await b.send(groupJid, targetJid)
```

مطلوب:

```js
participant
timestamp
```

اختياري:

```js
fromMe
messageId
pushName
quoted
```

## ملاحظات

- الرياكشنز بتتعامل بـ `addReaction()`.
- مفيش هيلبر للستيكر؛ استخدم `addRaw` مع `stickerMessage`.
- المكتبة مش رسمية. تغييرات بروتوكول واتساب ممكن تكسرها.

## إخلاء المسؤولية

استخدم CFC-CCH بس مع حسابات وجروبات ومستلمين انت مالكهم أو عندك إذن تستخدمهم.

---

## الترخيص

للاستخدام الشخصي والتعليمي بس. إعادة البيع أو التوزيع المدفوع أو التوزيع التجاري ممنوع من غير إذن كتابي مسبق من المؤلف.

<p align="center">اتعمل بواسطة <a href="https://github.com/MyPioGit">popioo</a></p>
