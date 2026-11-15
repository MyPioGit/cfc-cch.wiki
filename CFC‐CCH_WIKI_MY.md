<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=128C7E&amp;height=180&amp;section=header&amp;text=CFC-CCH&amp;fontSize=48&amp;fontColor=ffffff&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=Create%20Custom%20History&amp;descAlignY=58&amp;descSize=16" alt="Banner CFC-CCH" width="100%" />
</div>

<h1 align="center">CFC-CCH</h1>

<p align="center">
  <strong>Create Custom History</strong><br />
  Builder sejarah kumpulan WhatsApp dalam satu fail untuk Baileys.
</p>

<p align="center">
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_EN">English</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_ID">Bahasa Indonesia</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_EG">العربية (مصر)</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_BR">Português (Brasil)</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_IN">हिन्दी (भारत)</a> |
  <b><a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_MY">Bahasa Melayu (Malaysia)</a></b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-20%2B-339933?style=for-the-badge&amp;logo=node.js&amp;logoColor=white" alt="Node.js 20+" />
  <img src="https://img.shields.io/badge/Baileys-7.x-25D366?style=for-the-badge" alt="Baileys 7.x" />
  <img src="https://img.shields.io/badge/JavaScript-ESM-F7DF1E?style=for-the-badge&amp;logo=javascript&amp;logoColor=black" alt="JavaScript ESM" />
  <img src="https://img.shields.io/badge/License-Personal%20Use-lightgrey?style=for-the-badge" alt="Lesen Personal Use" />
</p>

**CFC-CCH (Create Custom History)** ialah library satu fail untuk mencipta dan menghantar bundle sejarah kumpulan WhatsApp tersuai melalui Baileys.

Ia menyokong mesej teks, imej, mesej mentah dan reaksi dengan penghantar, timestamp serta mesej dipetik tersuai.

> **Penting:** Baca [Keperluan sejarah kumpulan](#keperluan-sejarah-kumpulan) sebelum menggunakan CFC-CCH. Sesi sertai target dan timestamp menentukan sama ada sejarah akan dipaparkan.

## Keperluan

- Node.js 20+
- `@whiskeysockets/baileys`

## Pemasangan

Salin `cFC.js` ke dalam projek anda.

```js
import { CFC } from './cFC.js'
```

## Mula pantas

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

`send(groupJid, targetJid)` menghantar bundle ke kumpulan dan mengarahkan sejarah kepada target.

## Medan mesej

Wajib:

```js
participant
timestamp
```

Pilihan:

```js
fromMe
messageId
pushName
```

`fromMe`, `participant`, `messageId` dan `timestamp` disimpan di luar `message`.

## fromMe

`fromMe` berada dalam `key.fromMe`.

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

`participant` masih wajib apabila `fromMe` ialah `true`.

Paparan sejarah kumpulan mungkin meletakkan `fromMe: true` dan `fromMe: false` secara berbeza bergantung pada klien target. Uji kombinasi yang dikehendaki pada peranti target.

## Teks

```js
const m1 = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860
})
```

Dengan medan pilihan:

```js
const m1 = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860,
  fromMe: false,
  messageId: '3EB0CUSTOMID123',
  pushName: 'Nama'
})
```

## Reaksi

Tambah reaksi pada mesej dengan `addReaction()`.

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

Reaksi melalui message ID:

```js
b.addReaction('3EB0CUSTOMID123', '👍', {
  participant: '6285899292940@s.whatsapp.net',
  timestamp: 1792914861
})
```

Gaya rantai:

```js
const m = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860
}).addReaction('👍', {
  participant: '6285899292940@s.whatsapp.net',
  timestamp: 1792914861
})
```

Medan reaksi:

```js
participant  // pemberi reaksi
timestamp    // masa reaksi, Unix saat
fromMe       // pilihan, default false
messageId    // pilihan, ID key reaksi
```

Mesej target mesti sudah ada dalam builder.

## Imej

Helper imej menerima laluan tempatan, URL, Buffer atau `imageMessage` yang telah disediakan.

### Laluan tempatan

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

### imageMessage sedia ada

```js
const img = await b.addImage(imageMessage, {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914865
})
```

## Mesej mentah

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

`messageId` adalah pilihan. Jika tidak diisi, CFC-CCH akan menjana satu.

Message ID tersuai boleh digunakan sebagai sasaran petikan:

```js
b.addText('balas', {
  participant: '11111111@s.whatsapp.net',
  timestamp: 1792914861,
  quoted: '3EB0CUSTOMID123'
})
```

## Mesej dipetik

`quoted` menerima:

### Mesej dari builder

```js
const m1 = b.addText('halo', { ... })

b.addText('balas', {
  ...,
  quoted: m1
})
```

### Message ID dari builder

```js
const m1 = b.addText('halo', { ... })

b.addText('balas', {
  ...,
  quoted: m1.key.id
})
```

Jika ID itu milik mesej dalam builder, CFC-CCH akan me-resolve participant dan mesej dipetik secara automatik.

### WebMessageInfo mentah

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

### Minimum mentah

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

Objek `m.quoted` daripada Baileys juga boleh dihantar terus.

## Penggunaan fluent

Kaedah builder boleh dirantai.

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

Tersedia pada objek mesej:

```js
m1.addText()
m1.addImage()
m1.addRaw()
m1.addReaction()
m1.send()
m1.builder
```

## Keperluan sejarah kumpulan

- Target mesti berada dalam kumpulan semasa bundle dihantar.
- Timestamp mesti berada dalam tempoh target tiada dalam kumpulan.
  - Ahli baharu: selepas kumpulan dicipta, sebelum target menyertai.
  - Sertai semula: sepanjang tempoh target keluar dari kumpulan.
  - Ahli asal: tiada peristiwa sertai baharu, jadi sejarah mungkin tidak muncul.
- Satu sesi sertai sepatutnya menerima satu bundle.
- Sebelum menghantar semula untuk sesi sertai yang sama, padam atau revoke bundle dan notice sebelumnya.
- Jika deduplikasi masih berlaku, target perlu keluar dan sertai semula, atau gunakan kumpulan baharu.

## Kaedah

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

Wajib:

```js
participant
timestamp
```

Pilihan:

```js
fromMe
messageId
pushName
quoted
```

## Nota

- Reaksi dikendalikan dengan `addReaction()`.
- Helper sticker tidak disertakan; gunakan `addRaw` dengan `stickerMessage`.
- Library tidak rasmi. Perubahan protokol WhatsApp boleh merosakkannya.

## Penafian

Gunakan CFC-CCH hanya dengan akaun, kumpulan dan penerima yang anda miliki atau mempunyai kebenaran untuk digunakan.

---

## Lesen

Hanya untuk penggunaan peribadi dan pendidikan. Penjualan semula, pengedaran berbayar atau pengedaran komersial tidak dibenarkan tanpa kebenaran bertulis terlebih dahulu daripada penulis.

<p align="center">Dibuat oleh <a href="https://github.com/MyPioGit">popioo</a></p>
