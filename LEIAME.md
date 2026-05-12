# Restaurant OS — Guia de Instalação

## Pré-requisitos
- Node.js 18+
- MongoDB rodando localmente
- Docker Desktop (para a Evolution API / WhatsApp)

---

## 1. Subir a Evolution API (WhatsApp)

Na pasta raiz do projeto:

```bash
docker compose up -d
```

Confirme: `docker ps` deve mostrar `evolution-api` rodando na porta 8080.

---

## 2. Backend

```bash
cd backend
npm install
npm run dev
```

Console deve mostrar:
```
✅ MongoDB conectado
🚀 Server rodando na porta 4000
✅ Instância "restaurant" criada.
```

---

## 3. Frontend

```bash
cd frontend
npm install
npm start
```

Acesse http://localhost:3000

---

## 4. Conectar o WhatsApp

1. No painel, acesse a página **WhatsApp**
2. Digite o número do restaurante com DDD (ex: `11999998888`)
3. Clique em **Receber código no WhatsApp**
4. No celular: WhatsApp → ⋮ → Aparelhos conectados → Conectar → Conectar com número → Digite o código

---

## Variáveis de ambiente

Edite `backend/.env` conforme necessário.  
**Importante:** Se estiver no Linux, troque `host.docker.internal` no `WEBHOOK_URL` pelo IP local da máquina (`ip route get 1 | awk '{print $7}'`).

---

## Estrutura

```
restaurant-is/
├── docker-compose.yml     ← Evolution API
├── backend/
│   ├── .env               ← configurações
│   ├── src/
│   │   ├── server.js
│   │   ├── services/whatsapp.js   ← integração Evolution API
│   │   └── routes/whatsapp.js    ← endpoints + webhook
└── frontend/
    └── src/
        └── context/SocketContext.js
```
