<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=128C7E&amp;height=180&amp;section=header&amp;text=CFC-CCH&amp;fontSize=48&amp;fontColor=ffffff&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=Create%20Custom%20History&amp;descAlignY=58&amp;descSize=16" alt="Banner CFC-CCH" width="100%" />
</div>

<h1 align="center">CFC-CCH</h1>

<p align="center">
  <strong>Create Custom History</strong><br />
  Um builder de histórico de grupo do WhatsApp em arquivo único para Baileys.
</p>

<p align="center">
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_EN">English</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_ID">Bahasa Indonesia</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_EG">العربية (مصر)</a> |
  <b><a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_BR">Português (Brasil)</a></b> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_IN">हिन्दी (भारत)</a> |
  <a href="https://github.com/MyPioGit/cfc-cch/wiki/CFC%E2%80%90CCH_WIKI_MY">Bahasa Melayu (Malaysia)</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-20%2B-339933?style=for-the-badge&amp;logo=node.js&amp;logoColor=white" alt="Node.js 20+" />
  <img src="https://img.shields.io/badge/Baileys-7.x-25D366?style=for-the-badge" alt="Baileys 7.x" />
  <img src="https://img.shields.io/badge/JavaScript-ESM-F7DF1E?style=for-the-badge&amp;logo=javascript&amp;logoColor=black" alt="JavaScript ESM" />
  <img src="https://img.shields.io/badge/License-Personal%20Use-lightgrey?style=for-the-badge" alt="Licença Personal Use" />
</p>

**CFC-CCH (Create Custom History)** é uma biblioteca de arquivo único para criar e enviar bundles personalizados de histórico de grupo do WhatsApp através do Baileys.

Ela suporta mensagens de texto, imagem, mensagens brutas e reações com remetentes, timestamps e mensagens citadas personalizados.

> **Importante:** Leia [Requisitos de histórico do grupo](#requisitos-de-histórico-do-grupo) antes de usar o CFC-CCH. A sessão de entrada do destino e os timestamps determinam se o histórico será exibido.

## Requisitos

- Node.js 20+
- `@whiskeysockets/baileys`

## Instalação

Copie `cFC.js` para o seu projeto.

```js
import { CFC } from './cFC.js'
```

## Início rápido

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

`send(groupJid, targetJid)` envia o bundle para o grupo e direciona o histórico ao destino.

## Campos da mensagem

Obrigatório:

```js
participant
timestamp
```

Opcional:

```js
fromMe
messageId
pushName
```

`fromMe`, `participant`, `messageId` e `timestamp` ficam fora de `message`.

## fromMe

`fromMe` fica em `key.fromMe`.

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

`participant` continua obrigatório quando `fromMe` é `true`.

A renderização do histórico de grupo pode posicionar `fromMe: true` e `fromMe: false` de forma diferente dependendo do cliente do destino. Teste a combinação desejada no dispositivo de destino.

## Texto

```js
const m1 = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860
})
```

Com campos opcionais:

```js
const m1 = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860,
  fromMe: false,
  messageId: '3EB0CUSTOMID123',
  pushName: 'Nama'
})
```

## Reação

Adicione uma reação a uma mensagem com `addReaction()`.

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

Reação por message ID:

```js
b.addReaction('3EB0CUSTOMID123', '👍', {
  participant: '6285899292940@s.whatsapp.net',
  timestamp: 1792914861
})
```

Estilo encadeado:

```js
const m = b.addText('halo', {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914860
}).addReaction('👍', {
  participant: '6285899292940@s.whatsapp.net',
  timestamp: 1792914861
})
```

Campos da reação:

```js
participant  // quem reagiu
timestamp    // horário da reação, Unix em segundos
fromMe       // opcional, padrão false
messageId    // opcional, ID da chave da reação
```

A mensagem de destino precisa já estar no builder.

## Imagem

O helper de imagem aceita caminho local, URL, Buffer ou `imageMessage` preparado.

### Caminho local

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

### imageMessage preparado

```js
const img = await b.addImage(imageMessage, {
  participant: '0@s.whatsapp.net',
  timestamp: 1792914865
})
```

## Mensagem bruta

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

`messageId` é opcional. Se omitido, o CFC-CCH gera um.

Um message ID personalizado pode ser usado como alvo de citação:

```js
b.addText('balas', {
  participant: '11111111@s.whatsapp.net',
  timestamp: 1792914861,
  quoted: '3EB0CUSTOMID123'
})
```

## Mensagens citadas

`quoted` aceita:

### Mensagem do builder

```js
const m1 = b.addText('halo', { ... })

b.addText('balas', {
  ...,
  quoted: m1
})
```

### Message ID do builder

```js
const m1 = b.addText('halo', { ... })

b.addText('balas', {
  ...,
  quoted: m1.key.id
})
```

Quando o ID pertence a uma mensagem no builder, o CFC-CCH resolve o participant e a mensagem citada automaticamente.

### WebMessageInfo bruto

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

### Mínimo bruto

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

Um objeto `m.quoted` do Baileys também pode ser passado diretamente.

## Uso fluente

Os métodos do builder podem ser encadeados.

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

Disponível em um objeto de mensagem:

```js
m1.addText()
m1.addImage()
m1.addRaw()
m1.addReaction()
m1.send()
m1.builder
```

## Requisitos de histórico do grupo

- O destino precisa estar no grupo quando o bundle for enviado.
- Os timestamps precisam estar em um período em que o destino não estava no grupo.
  - Novo membro: depois da criação do grupo, antes de entrar.
  - Reentrada: durante o período em que o destino estava fora.
  - Membro original: não há novo evento de entrada, então o histórico pode não aparecer.
- Uma sessão de entrada deve receber um bundle.
- Antes de reenviar para a mesma sessão de entrada, apague ou revogue o bundle anterior e o aviso.
- Se a deduplicação continuar, o destino precisa sair e entrar de novo, ou um novo grupo deve ser usado.

## Métodos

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

Obrigatório:

```js
participant
timestamp
```

Opcional:

```js
fromMe
messageId
pushName
quoted
```

## Observações

- Reações são tratadas com `addReaction()`.
- Helpers de sticker não estão incluídos; use `addRaw` com `stickerMessage`.
- Biblioteca não oficial. Mudanças no protocolo do WhatsApp podem quebrá-la.

## Aviso legal

Use o CFC-CCH apenas com contas, grupos e destinatários que você possui ou tem permissão para usar.

---

## Licença

Apenas para uso pessoal e educacional. Revenda, redistribuição paga ou distribuição comercial não são permitidas sem permissão prévia por escrito do autor.

<p align="center">Feito por <a href="https://github.com/MyPioGit">popioo</a></p>
