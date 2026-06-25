# WebSockets avec Socket.IO dans AdonisJS v6/v7

> AdonisJS v6+ n'a plus de support WebSocket natif. L'approche recommandée est d'intégrer **Socket.IO** via un service singleton.
>
> **Alternative :** `@adonisjs/transmit` (SSE) est plus simple mais uniquement **server → client**. Pour un chat bidirectionnel, Socket.IO est le bon choix.

---

## Étape 1 — Installation

```bash
# Côté serveur
npm install socket.io

# Côté client (React, Vue, etc.)
npm install socket.io-client
```

---

## Étape 2 — Créer le service `Ws`

Crée le fichier `app/services/ws.ts` :

```ts
import { Server } from 'socket.io'
import server from '@adonisjs/core/services/server'

class Ws {
  io: Server | undefined
  private booted = false

  boot() {
    // Évite les appels multiples
    if (this.booted) return
    this.booted = true

    this.io = new Server(server.getNodeServer(), {
      cors: {
        origin: '*', // ⚠️ À restreindre en production !
      },
    })
  }
}

export default new Ws()
```

---

## Étape 3 — Créer le preload `start/ws.ts`

### Générer le fichier preload et l'enregistrer automatiquement

```bash
node ace make:preload ws --register
```

### Contenu de `start/ws.ts`

```ts
import app from '@adonisjs/core/services/app'
import Ws from '#services/ws'

app.ready(() => {
  Ws.boot()
  const io = Ws.io

  io?.on('connection', (socket) => {
    console.log('Nouvelle connexion :', socket.id)

    // Rejoindre une room (ex: room de chat)
    socket.on('join_room', (room: string) => {
      socket.join(room)
      console.log(`${socket.id} a rejoint la room: ${room}`)
    })

    // Recevoir et diffuser un message de chat
    socket.on('chat_message', (data: { room: string; message: string; username: string }) => {
      // Envoie à tous les membres de la room (sauf l'émetteur)
      socket.to(data.room).emit('chat_message', data)
    })

    // Déconnexion
    socket.on('disconnect', () => {
      console.log('Déconnexion :', socket.id)
    })
  })
})
```

---

## Étape 4 — Émettre depuis un Controller HTTP

Grâce au singleton, `Ws.io` est utilisable partout, y compris dans les controllers.

Fichier `app/controllers/messages_controller.ts` :

```ts
import Ws from '#services/ws'
import type { HttpContext } from '@adonisjs/core/http'

export default class MessagesController {
  async store({ request, response }: HttpContext) {
    const { room, message, username } = request.body()

    // Sauvegarder en BDD ici si besoin...

    // Broadcaster à tous les clients de la room
    Ws.io?.to(room).emit('chat_message', { room, message, username })

    return response.ok({ success: true })
  }
}
```

---

## Étape 5 — Client (exemple React)

```tsx
import { useEffect, useState } from 'react'
import { io, Socket } from 'socket.io-client'

const socket: Socket = io('http://localhost:3333')

export default function Chat() {
  const [messages, setMessages] = useState<string[]>([])
  const [input, setInput] = useState('')

  useEffect(() => {
    socket.emit('join_room', 'general')

    socket.on('chat_message', (data) => {
      setMessages((prev) => [...prev, `${data.username}: ${data.message}`])
    })

    return () => {
      socket.disconnect()
    }
  }, [])

  const sendMessage = () => {
    socket.emit('chat_message', {
      room: 'general',
      message: input,
      username: 'Moi',
    })
    setInput('')
  }

  return (
    <div>
      <ul>{messages.map((m, i) => <li key={i}>{m}</li>)}</ul>
      <input value={input} onChange={(e) => setInput(e.target.value)} />
      <button onClick={sendMessage}>Envoyer</button>
    </div>
  )
}
```

---

## Architecture globale

```
Client (socket.io-client)
    ↕️ WebSocket
AdonisJS Server
  ├── start/ws.ts        ← point d'entrée Socket.IO (preload)
  ├── app/services/ws.ts ← singleton Ws (réutilisable partout)
  └── app/controllers/   ← peuvent émettre via Ws.io
```

---

## Points importants

| Sujet | À retenir |
|---|---|
| **CORS** | Remplacer `origin: '*'` par le vrai domaine front en production |
| **Auth** | Utiliser `io.use(...)` pour vérifier le token à la connexion |
| **Rooms** | `socket.join('room')` / `io.to('room').emit(...)` pour les salles |
| **Scaling** | Ajouter `socket.io-redis` pour synchroniser entre plusieurs instances |
