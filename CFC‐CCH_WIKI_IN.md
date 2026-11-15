<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=128C7E&amp;height=180&amp;section=header&amp;text=CFC-CCH&amp;fontSize=48&amp;fontColor=ffffff&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=Create%20Custom%20History&amp;descAlignY=58&amp;descSize=16" alt="CFC-CCH बैनर" width="100%" />
</div>

<h1 align="center">CFC-CCH</h1>

<p align="center">
  <strong>Create Custom History</strong><br />
  Baileys के लिए सिंगल-फ़ाइल WhatsApp ग्रुप-हिस्ट्री बिल्डर।
</p>

<p align="center">
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_EN">English</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_ID">Bahasa Indonesia</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_EG">العربية (مصر)</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_BR">Português (Brasil)</a> |
  <b><a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_IN">हिन्दी (भारत)</a></b> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_MY">Bahasa Melayu (Malaysia)</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-20%2B-339933?style=for-the-badge&amp;logo=node.js&amp;logoColor=white" alt="Node.js 20+" />
  <img src="https://img.shields.io/badge/Baileys-7.x-25D366?style=for-the-badge" alt="Baileys 7.x" />
  <img src="https://img.shields.io/badge/JavaScript-ESM-F7DF1E?style=for-the-badge&amp;logo=javascript&amp;logoColor=black" alt="JavaScript ESM" />
  <img src="https://img.shields.io/badge/License-Personal%20Use-lightgrey?style=for-the-badge" alt="Personal Use लाइसेंस" />
</p>

**CFC-CCH (Create Custom History)** Baileys के ज़रिए WhatsApp ग्रुप-हिस्ट्री के कस्टम बंडल बनाने और भेजने के लिए एक सिंगल-फ़ाइल लाइब्रेरी है।

यह टेक्स्ट, इमेज, रॉ मैसेज और रिएक्शन को कस्टम सेंडर, टाइमस्टैम्प और कोटेड मैसेज के साथ सपोर्ट करती है।

> **ज़रूरी:** CFC-CCH इस्तेमाल करने से पहले [ग्रुप हिस्ट्री की शर्तें](#ग्रुप-हिस्ट्री-की-शर्तें) पढ़ें। टारगेट का जॉइन सेशन और टाइमस्टैम्प तय करते हैं कि हिस्ट्री दिखेगी या नहीं।

## आवश्यकताएँ

- Node.js 20+
- `@whiskeysockets/baileys`

## इंस्टॉलेशन

`cFC.js` को अपने प्रोजेक्ट में कॉपी करें।

```js
import { CFC } from './cFC.js'
```

## त्वरित शुरुआत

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

`send(groupJid, targetJid)` बंडल को ग्रुप में भेजता है और हिस्ट्री को टारगेट तक पहुँचाता है।

## मैसेज फ़ील्ड

ज़रूरी:

```js
participant
timestamp
```

वैकल्पिक:

```js
fromMe
messageId
pushName
```

`fromMe`, `participant`, `messageId` और `timestamp` `message` के बाहर स्टोर होते हैं।

## fromMe

`fromMe` `key.fromMe` में होता है।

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

`fromMe` के `true` होने पर भी `participant` ज़रूरी है।

ग्रुप-हिस्ट्री का रेंडरिंग टारगेट क्लाइंट के हिसाब से `fromMe: true` और `fromMe: false` को अलग जगह दिखा सकता है। मनचाहा कॉम्बिनेशन टारगेट डिवाइस पर टेस्ट करें।

## टेक्स्ट

```js
const m1 = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860
})
```

वैकल्पिक फ़ील्ड के साथ:

```js
const m1 = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860,
  fromMe: false,
  messageId: '3EB0CUSTOMID123',
  pushName: 'Nama'
})
```

## रिएक्शन

`addReaction()` से मैसेज पर रिएक्शन जोड़ें।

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

message ID से रिएक्शन:

```js
b.addReaction('3EB0CUSTOMID123', '👍', {
  participant: '6285899292940@s.whatsapp.net',
  timestamp: 1792914861
})
```

चेन स्टाइल:

```js
const m = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860
}).addReaction('👍', {
  participant: '6285899292940@s.whatsapp.net',
  timestamp: 1792914861
})
```

रिएक्शन फ़ील्ड:

```js
participant  // रिएक्ट करने वाला
timestamp    // रिएक्शन का समय, Unix सेकंड
fromMe       // वैकल्पिक, default false
messageId    // वैकल्पिक, रिएक्शन key ID
```

टारगेट मैसेज पहले से builder में होना चाहिए।

## इमेज

इमेज हेल्पर लोकल पाथ, URL, Buffer या तैयार `imageMessage` लेता है।

### लोकल पाथ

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

### तैयार imageMessage

```js
const img = await b.addImage(imageMessage, {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914865
})
```

## रॉ मैसेज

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

`messageId` वैकल्पिक है। अगर नहीं दिया, तो CFC-CCH एक बना देगा।

कस्टम message ID को कोट टारगेट की तरह इस्तेमाल किया जा सकता है:

```js
b.addText('balas', {
  participant: '11111111@s.whatsapp.net',
  timestamp: 1792914861,
  quoted: '3EB0CUSTOMID123'
})
```

## कोटेड मैसेज

`quoted` ये लेता है:

### Builder का मैसेज

```js
const m1 = b.addText('halo', { ... })

b.addText('balas', {
  ...,
  quoted: m1
})
```

### Builder का message ID

```js
const m1 = b.addText('halo', { ... })

b.addText('balas', {
  ...,
  quoted: m1.key.id
})
```

अगर ID builder की किसी मैसेज की है, तो CFC-CCH participant और कोटेड मैसेज अपने आप resolve कर देगा।

### रॉ WebMessageInfo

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

### न्यूनतम रॉ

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

Baileys का `m.quoted` ऑब्जेक्ट भी सीधे पास किया जा सकता है।

## Fluent उपयोग

Builder मेथड्स को चेन किया जा सकता है।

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

मैसेज ऑब्जेक्ट पर उपलब्ध:

```js
m1.addText()
m1.addImage()
m1.addRaw()
m1.addReaction()
m1.send()
m1.builder
```

## ग्रुप हिस्ट्री की शर्तें

- बंडल भेजते समय टारगेट ग्रुप में होना चाहिए।
- टाइमस्टैम्प उस अवधि में होना चाहिए जब टारगेट ग्रुप में नहीं था।
  - नया सदस्य: ग्रुप बनने के बाद, टारगेट के जॉइन करने से पहले।
  - फिर से जॉइन: उस पूरी अवधि में जब टारगेट ग्रुप से बाहर था।
  - मूल सदस्य: नया जॉइन इवेंट नहीं होता, इसलिए हिस्ट्री नहीं दिख सकती।
- एक जॉइन सेशन को एक ही बंडल मिलना चाहिए।
- उसी जॉइन सेशन के लिए फिर से भेजने से पहले पिछला बंडल और notice डिलीट या revoke करें।
- अगर फिर भी deduplication हो, तो टारगेट को ग्रुप छोड़कर फिर जॉइन करना होगा, या नया ग्रुप इस्तेमाल करना होगा।

## मेथड्स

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

ज़रूरी:

```js
participant
timestamp
```

वैकल्पिक:

```js
fromMe
messageId
pushName
quoted
```

## नोट्स

- रिएक्शन `addReaction()` से हैंडल होते हैं।
- Sticker helper शामिल नहीं है; `stickerMessage` के साथ `addRaw` इस्तेमाल करें।
- यह unofficial लाइब्रेरी है। WhatsApp प्रोटोकॉल बदलने पर यह टूट सकती है।

## डिस्क्लेमर

CFC-CCH का इस्तेमाल सिर्फ़ उन अकाउंट, ग्रुप और रिसीवर के साथ करें जो आपके हैं या जिनका इस्तेमाल करने की आपको अनुमति है।

---

## लाइसेंस

सिर्फ़ personal और educational उपयोग के लिए। लेखक की पहले से लिखित अनुमति के बिना resale, paid redistribution या commercial distribution की अनुमति नहीं है।

<p align="center"><a href="https://github.com/MyPioGit">popioo</a> द्वारा बनाया गया</p>
