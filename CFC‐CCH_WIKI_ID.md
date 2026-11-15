<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=128C7E&amp;height=180&amp;section=header&amp;text=CFC-CCH&amp;fontSize=48&amp;fontColor=ffffff&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=Create%20Custom%20History&amp;descAlignY=58&amp;descSize=16" alt="Banner CFC-CCH" width="100%" />
</div>

<h1 align="center">CFC-CCH</h1>

<p align="center">
  <strong>Create Custom History</strong><br />
  Builder group-history WhatsApp dalam satu file untuk Baileys.
</p>

<p align="center">
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_EN">English</a> |
  <b><a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_ID">Bahasa Indonesia</a></b> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_EG">العربية (مصر)</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_BR">Português (Brasil)</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_IN">हिन्दी (भारत)</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_MY">Bahasa Melayu (Malaysia)</a>
</p>

> **Dokumentasi:** Dokumentasi lengkap tersedia lewat pemilih bahasa di atas.

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-20%2B-339933?style=for-the-badge&amp;logo=node.js&amp;logoColor=white" alt="Node.js 20+" />
  <img src="https://img.shields.io/badge/Baileys-7.x-25D366?style=for-the-badge" alt="Baileys 7.x" />
  <img src="https://img.shields.io/badge/JavaScript-ESM-F7DF1E?style=for-the-badge&amp;logo=javascript&amp;logoColor=black" alt="JavaScript ESM" />
  <img src="https://img.shields.io/badge/License-Personal%20Use-lightgrey?style=for-the-badge" alt="Lisensi Personal Use" />
</p>

**CFC-CCH (Create Custom History)** adalah library single-file untuk membuat dan mengirim bundle group history WhatsApp kustom melalui Baileys.

Library ini mendukung pesan teks, gambar, raw message, dan reaksi dengan pengirim, timestamp, serta quoted message kustom.

> **Penting:** Baca [Persyaratan group history](#persyaratan-group-history) sebelum memakai CFC-CCH. Join session target dan timestamp menentukan apakah history ditampilkan.

## Persyaratan

- Node.js 20+
- `@whiskeysockets/baileys`

## Instalasi

Copy `cFC.js` ke project kamu.

```js
import { CFC } from './cFC.js'
```

## Mulai cepat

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

`send(groupJid, targetJid)` mengirim bundle ke grup dan mengarahkan history ke target.

## Field pesan

Wajib:

```js
participant
timestamp
```

Opsional:

```js
fromMe
messageId
pushName
```

`fromMe`, `participant`, `messageId`, dan `timestamp` disimpan di luar `message`.

## fromMe

`fromMe` ada di `key.fromMe`.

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

`participant` tetap wajib walaupun `fromMe` bernilai `true`.

Tampilan group history bisa menempatkan `fromMe: true` dan `fromMe: false` secara berbeda tergantung client target. Uji kombinasi yang diinginkan di device target.

## Teks

```js
const m1 = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860
})
```

Dengan field opsional:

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

Tambahkan reaksi ke pesan dengan `addReaction()`.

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

Reaksi berdasarkan message ID:

```js
b.addReaction('3EB0CUSTOMID123', '👍', {
  participant: '6285899292940@s.whatsapp.net',
  timestamp: 1792914861
})
```

Gaya chain:

```js
const m = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860
}).addReaction('👍', {
  participant: '6285899292940@s.whatsapp.net',
  timestamp: 1792914861
})
```

Field reaksi:

```js
participant  // reaktor
timestamp    // waktu reaksi, Unix detik
fromMe       // opsional, default false
messageId    // opsional, ID key reaksi
```

Pesan target harus sudah ada di builder.

## Gambar

Helper gambar menerima path lokal, URL, Buffer, atau `imageMessage` yang sudah disiapkan.

### Path lokal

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

### imageMessage siap pakai

```js
const img = await b.addImage(imageMessage, {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914865
})
```

## Pesan mentah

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

`messageId` opsional. Kalau tidak diisi, CFC-CCH akan membuatnya.

Message ID kustom bisa dipakai sebagai target quote:

```js
b.addText('balas', {
  participant: '11111111@s.whatsapp.net',
  timestamp: 1792914861,
  quoted: '3EB0CUSTOMID123'
})
```

## Pesan quoted

`quoted` menerima:

### Pesan dari builder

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

Kalau ID tersebut milik pesan yang ada di builder, CFC-CCH otomatis me-resolve participant dan quoted message-nya.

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

### Minimal mentah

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

Object `m.quoted` dari Baileys juga bisa langsung dikirim.

## Penggunaan fluent

Method builder bisa di-chain.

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

Tersedia di object pesan:

```js
m1.addText()
m1.addImage()
m1.addRaw()
m1.addReaction()
m1.send()
m1.builder
```

## Persyaratan group history

- Target harus ada di grup saat bundle dikirim.
- Timestamp harus berada di periode saat target tidak ada di grup.
  - Member baru: setelah grup dibuat, sebelum target join.
  - Rejoin: selama periode target keluar dari grup.
  - Member asli: tidak ada event join baru, jadi history mungkin tidak muncul.
- Satu join session sebaiknya menerima satu bundle.
- Sebelum mengirim ulang untuk join session yang sama, hapus atau revoke bundle dan notice sebelumnya.
- Kalau deduplikasi masih terjadi, target harus keluar dan join ulang, atau gunakan grup baru.

## Method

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

Opsional:

```js
fromMe
messageId
pushName
quoted
```

## Catatan

- Reaksi ditangani dengan `addReaction()`.
- Helper sticker tidak disertakan; gunakan `addRaw` dengan `stickerMessage`.
- Library tidak resmi. Perubahan protokol WhatsApp bisa merusaknya.

## Disclaimer

Gunakan CFC-CCH hanya dengan akun, grup, dan penerima yang kamu miliki atau punya izin untuk digunakan.

---

## Lisensi

Hanya untuk penggunaan personal dan edukasi. Penjualan kembali, redistribusi berbayar, atau distribusi komersial tidak diizinkan tanpa izin tertulis dari author.

<p align="center">Dibuat oleh <a href="https://github.com/MyPioGit">popioo</a></p>
