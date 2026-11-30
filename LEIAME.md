# Chá de Casa Nova da Vic

Página estática (`index.html`) no GitHub Pages; o "já comprado" fica num Firebase Realtime Database (plano gratuito Spark).

## Ligar o banco (uns 3 minutos)

1. https://console.firebase.google.com → **Adicionar projeto** (pode desligar o Analytics).
2. Menu **Build → Realtime Database → Criar banco de dados** → região `us-central1` → **modo bloqueado**.
3. Aba **Regras**, cole e publique:

```json
{
  "rules": {
    "comprados": {
      ".read": true,
      "$id": { ".write": true, ".validate": "newData.isBoolean() && newData.val() === true" }
    }
  }
}
```

4. Copie a URL que aparece no topo (ex.: `https://cha-vic-default-rtdb.firebaseio.com`) e cole em `DB_URL` no `index.html`.

As regras deixam qualquer pessoa ler e marcar/desmarcar itens, e nada além disso.

## Adicionar presentes

Acrescente um objeto na lista `ITEMS` do `index.html`. O `id` precisa ser único e não mudar depois.
