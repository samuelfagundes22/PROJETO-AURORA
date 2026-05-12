# 📖 Manual de Instalação e Uso — RestaurantOS

**Sistema completo de atendimento via WhatsApp com painel administrativo e impressora térmica**

---

## 📋 Índice

1. [Requisitos do sistema](#requisitos)
2. [Instalação local (desenvolvimento)](#instalacao-local)
3. [Instalação em produção com Docker](#producao-docker)
4. [Conectando o WhatsApp](#whatsapp)
5. [Configurando a impressora térmica](#impressora)
6. [Usando o painel administrativo](#painel)
7. [Fluxo completo do pedido](#fluxo)
8. [Solução de problemas](#problemas)
9. [Estrutura do projeto](#estrutura)

---

## 1. Requisitos do sistema <a name="requisitos"></a>

### Mínimo para desenvolvimento local
| Requisito     | Versão mínima | Observação                              |
|---------------|---------------|-----------------------------------------|
| Node.js       | 18 ou superior| `node --version` para verificar         |
| npm           | 9 ou superior | Incluso com o Node.js                   |
| MongoDB       | 6 ou superior | Pode ser local ou Atlas (nuvem)         |
| Git           | qualquer      | Para clonar o projeto                   |

### Para produção com Docker
| Requisito      | Versão |
|----------------|--------|
| Docker         | 24+    |
| Docker Compose | 2.20+  |

### Hardware recomendado (servidor)
- CPU: 2 cores
- RAM: 2 GB
- Armazenamento: 10 GB SSD
- Sistema: Ubuntu 22.04 LTS ou superior

---

## 2. Instalação local (desenvolvimento) <a name="instalacao-local"></a>

### Passo 1 — Clone o projeto

```bash
# Copie a pasta do projeto para o seu computador
# (ou baixe e extraia o ZIP)
cd restaurant-os
```

### Passo 2 — Instale o MongoDB

**macOS (via Homebrew):**
```bash
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community
```

**Ubuntu/Debian:**
```bash
# Adiciona repositório oficial
wget -qO - https://www.mongodb.org/static/pgp/server-7.0.asc | sudo apt-key add -
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" \
  | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
sudo systemctl start mongod
sudo systemctl enable mongod
```

**Windows:**
Baixe o instalador em: https://www.mongodb.com/try/download/community

**Alternativa gratuita na nuvem (MongoDB Atlas):**
1. Acesse https://cloud.mongodb.com
2. Crie uma conta gratuita
3. Crie um cluster (plano Free M0)
4. Clique em "Connect" → "Drivers" → copie a connection string
5. Use essa string no `.env` como `MONGO_URI`

---

### Passo 3 — Configure e instale o backend

```bash
cd backend

# Copia o arquivo de variáveis de ambiente
cp .env.example .env

# Edite o .env com seus valores:
# - MONGO_URI: string de conexão do MongoDB
# - PORT: porta do servidor (padrão 4000)
# - FRONTEND_URL: URL do painel (padrão http://localhost:3000)
nano .env   # ou use qualquer editor de texto

# Instala as dependências
npm install

# Popula o banco com dados iniciais (pratos, bebidas, configurações)
npm run seed
```

**Conteúdo do `.env` mínimo:**
```env
PORT=4000
MONGO_URI=mongodb://localhost:27017/restaurant-os
FRONTEND_URL=http://localhost:3000
```

---

### Passo 4 — Configure e instale o frontend

```bash
# Em outro terminal, na pasta raiz do projeto:
cd frontend

cp .env.example .env
# (Para desenvolvimento local, o .env pode ficar vazio — o proxy do package.json cuida do resto)

npm install
```

---

### Passo 5 — Inicie os servidores

**Terminal 1 — Backend:**
```bash
cd backend
npm run dev
# ✅ Você verá: "Server rodando na porta 4000"
# ✅ Você verá: "MongoDB conectado"
# 📱 Um QR Code do WhatsApp aparecerá no terminal
```

**Terminal 2 — Frontend:**
```bash
cd frontend
npm start
# ✅ Abre automaticamente http://localhost:3000
```

---

## 3. Instalação em produção com Docker <a name="producao-docker"></a>

Esta é a forma mais simples para colocar em produção em um servidor VPS.

### Passo 1 — Instale Docker e Docker Compose

```bash
# Ubuntu/Debian
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker

# Verifica instalação
docker --version
docker compose version
```

### Passo 2 — Configure o projeto

```bash
# Na pasta raiz do projeto:
cp backend/.env.example backend/.env
nano backend/.env
```

### Passo 3 — Suba todos os serviços

```bash
# Na pasta raiz (onde está o docker-compose.yml)
docker compose up -d --build

# Aguarde o build (primeira vez leva 2-5 minutos)
# Verifique os logs:
docker compose logs -f backend
```

### Passo 4 — Popule o banco de dados

```bash
docker compose exec backend node src/seed.js
```

### Passo 5 — Acesse o sistema

- **Painel admin:** http://ip-do-servidor:3000
- **API:** http://ip-do-servidor:4000

### Comandos úteis do Docker

```bash
# Ver logs em tempo real
docker compose logs -f

# Reiniciar somente o backend
docker compose restart backend

# Parar tudo
docker compose down

# Parar e remover volumes (⚠️ apaga dados!)
docker compose down -v
```

---

## 4. Conectando o WhatsApp <a name="whatsapp"></a>

### Primeira conexão

1. Inicie o backend (`npm run dev` ou `docker compose up`)
2. Um **QR Code** aparecerá no terminal
3. No seu celular, abra o **WhatsApp**
4. Vá em **Configurações** → **Aparelhos conectados** → **Conectar aparelho**
5. Escaneie o QR Code com a câmera do celular
6. Aguarde a mensagem `✅ WhatsApp conectado!` no terminal

### A sessão é salva automaticamente

A sessão fica salva na pasta `.baileys_auth/` dentro de `backend/`.
Você **não precisa** escanear o QR Code toda vez que reiniciar o servidor.

### Para reconectar (se desconectar)

```bash
# Delete a pasta de sessão e reinicie
rm -rf backend/.baileys_auth
npm run dev   # o QR Code aparecerá novamente
```

> ⚠️ **Importante:** Use um número de WhatsApp dedicado ao restaurante, não o seu pessoal. Recomendamos um chip separado para o sistema.

---

## 5. Configurando a impressora térmica <a name="impressora"></a>

### Impressoras compatíveis

| Modelo           | Tipo   | Testada |
|------------------|--------|---------|
| Epson TM-T20     | TCP/IP | ✅ Sim  |
| Epson TM-T88VI   | TCP/IP | ✅ Sim  |
| Tanca TP-550     | TCP/IP | ✅ Sim  |
| Star TSP100      | TCP/IP | ✅ Sim  |
| Qualquer ESC/POS | TCP/IP | ✅ Sim  |

### Configurando o IP da impressora

1. Conecte a impressora na rede Wi-Fi ou via cabo (na mesma rede do computador)
2. Imprima a **página de configuração** da impressora (geralmente segurando o botão FEED ao ligar)
3. Anote o **IP** e a **porta** (geralmente `9100`)
4. Acesse o painel: **⚙️ Configurações** → **Impressora térmica**
5. Preencha o IP e a porta
6. Clique em **"Imprimir página de teste"**

### Configurando IP fixo (recomendado)

Para evitar que o IP da impressora mude, configure um **IP fixo** no roteador (DHCP Reservation) usando o endereço MAC da impressora.

---

## 6. Usando o painel administrativo <a name="painel"></a>

### 📋 Aba Pedidos

- Visualiza todos os pedidos em **tempo real**
- Cada novo pedido via WhatsApp aparece automaticamente (sem precisar recarregar)
- **Botões por pedido:**
  - 👨‍🍳 — Envia para a cozinha
  - ✅ — Marca como pronto
  - 🎉 — Marca como entregue
  - 🖨️ — Reimprimir comanda
  - ✕ — Cancelar pedido
- Filtros por status: Novo, Confirmado, Cozinha, Pronto, Entregue, Cancelado

### 👨‍🍳 Aba Cozinha

- Display otimizado para telas da cozinha
- Mostra **timer** de cada pedido em minutos
- Pedidos **urgentes** (>20 min) ficam em vermelho piscando
- Avança o status com um clique: Confirmado → Preparando → Pronto → Entregue

### 🍽️ Aba Cardápio

- **Adicionar pratos:** botão "+ Novo prato"
- **Editar:** clique no ✏️ no card do prato
- **Ativar/desativar:** clique no toggle no canto do card
  - Prato desativado NÃO aparece no cardápio enviado ao cliente
- **Prato do dia:** clique no ⭐ para destacar (aparece no topo do cardápio)
- **Suco do dia:** edite no campo no topo da página (salva automaticamente ao sair do campo)
- **Bebidas:** seção abaixo dos pratos, com preços editáveis

### 💬 Aba Manual

- Exibe mensagens de clientes **não reconhecidas** pelo fluxo automático
- Para responder:
  1. Leia a mensagem do cliente
  2. Digite sua resposta na caixa de texto
  3. Use os botões de **template rápido** (💬 1, 💬 2, 💬 3) para mensagens frequentes
  4. Clique em **"📤 Enviar via WhatsApp"**
- A resposta é enviada diretamente ao cliente
- O contador de mensagens manuais aparece no ícone da aba

### ⚙️ Aba Configurações

- **Nome do restaurante:** aparece nas comandas impressas
- **Suco do dia:** sincronizado com a aba Cardápio
- **Tempo estimado:** exibido ao cliente após confirmar (ex: "15-20 minutos")
- **Impressora:** IP, porta, modelo e botão de teste
- **WhatsApp:** instruções de reconexão

---

## 7. Fluxo completo do pedido <a name="fluxo"></a>

### Como o cliente faz um pedido

```
Cliente envia "oi" (ou "cardápio", "menu")
         ↓
Sistema envia o cardápio completo com emojis e preços
         ↓
Cliente digita o número do prato (ex: "1")
         ↓
Sistema confirma o prato e pergunta sobre o suco:
  1 → Quer o suco do dia (grátis)
  2 → Não quer suco
  3 → Trocar por bebida paga (exibe lista)
         ↓
Sistema pergunta se quer bebidas extras
  (cliente pode adicionar várias, ou digitar "não")
         ↓
Sistema pergunta observações
  (ex: "sem cebola", ou "não" para continuar)
         ↓
Sistema exibe RESUMO com total e pede confirmação
  1 → Confirmar  |  2 → Cancelar
         ↓
Pedido confirmado!
  • Salvo no banco de dados
  • Aparece no painel admin em tempo real
  • Enviado para a aba Cozinha
  • Impresso automaticamente na impressora térmica
  • Cliente recebe mensagem de confirmação com tempo estimado
```

### Mensagens não reconhecidas (atendimento manual)

```
Cliente envia algo fora do fluxo
  (ex: "vocês têm opção sem glúten?")
         ↓
Sistema avisa o cliente que vai verificar
         ↓
Mensagem aparece na aba 💬 Manual do painel
         ↓
Atendente responde pelo painel
         ↓
Resposta enviada ao cliente via WhatsApp
```

---

## 8. Solução de problemas <a name="problemas"></a>

### WhatsApp não conecta

```bash
# 1. Verifique se o backend está rodando
curl http://localhost:4000/api/config

# 2. Delete a sessão e reconecte
rm -rf backend/.baileys_auth
npm run dev
# Escaneie o novo QR Code
```

### MongoDB não conecta

```bash
# Verifique se o MongoDB está rodando
sudo systemctl status mongod

# Se não estiver, inicie:
sudo systemctl start mongod

# Teste a conexão:
mongosh mongodb://localhost:27017/restaurant-os
```

### Impressora não imprime

1. Verifique se a impressora está ligada e na mesma rede
2. Teste o ping: `ping 192.168.1.100` (use o IP da sua impressora)
3. Teste a porta TCP: `nc -zv 192.168.1.100 9100`
4. Verifique se o IP no painel está correto
5. Alguns modelos usam porta `9100`, outros `8008` — consulte o manual da impressora

### Pedidos não aparecem em tempo real

1. Verifique se o painel está conectado ao Socket.IO (indicador verde no topo direito)
2. Recarregue a página
3. Verifique se o backend está rodando: `curl http://localhost:4000/api/orders`

### Erro ao iniciar o frontend

```bash
# Limpe o cache do npm e reinstale
cd frontend
rm -rf node_modules package-lock.json
npm install
npm start
```

### Reset completo do banco de dados

```bash
# ⚠️ ISSO APAGA TODOS OS PEDIDOS!
cd backend
npm run seed   # Recria os dados iniciais
```

---

## 9. Estrutura do projeto <a name="estrutura"></a>

```
restaurant-os/
│
├── backend/
│   ├── src/
│   │   ├── server.js              # Servidor Express + Socket.IO
│   │   ├── seed.js                # Dados iniciais do banco
│   │   ├── models/
│   │   │   ├── Order.js           # Modelo de pedido
│   │   │   └── index.js           # MenuItem, Drink, Config
│   │   ├── controllers/
│   │   │   ├── ordersController.js
│   │   │   └── menuController.js
│   │   ├── routes/
│   │   │   ├── orders.js
│   │   │   ├── menu.js
│   │   │   ├── drinks.js
│   │   │   └── config.js
│   │   └── services/
│   │       ├── whatsapp.js        # Baileys + fluxo de conversa
│   │       └── printer.js         # Impressão térmica
│   ├── .env.example
│   ├── Dockerfile
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── App.js                 # Rotas principais
│   │   ├── index.js
│   │   ├── index.css              # Design system
│   │   ├── context/
│   │   │   └── SocketContext.js   # WebSocket global
│   │   ├── services/
│   │   │   └── api.js             # Chamadas à API
│   │   ├── components/
│   │   │   └── Layout.js          # Topbar + Sidebar
│   │   └── pages/
│   │       ├── OrdersPage.js      # Pedidos em tempo real
│   │       ├── KitchenPage.js     # Painel da cozinha
│   │       ├── MenuPage.js        # Gestão do cardápio
│   │       ├── ManualPage.js      # Atendimento manual
│   │       └── ConfigPage.js      # Configurações
│   ├── .env.example
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
│
├── docker-compose.yml
└── MANUAL.md                      # Este arquivo
```

---

## 🚀 Checklist de instalação rápida

- [ ] Node.js 18+ instalado
- [ ] MongoDB instalado e rodando (ou Atlas configurado)
- [ ] `backend/.env` configurado com MONGO_URI
- [ ] `npm install` executado em `backend/` e `frontend/`
- [ ] `npm run seed` executado no backend (dados iniciais)
- [ ] Backend iniciado (`npm run dev`) — QR Code apareceu
- [ ] WhatsApp escaneado e conectado (`✅ WhatsApp conectado!`)
- [ ] Frontend iniciado (`npm start`) — painel abre em localhost:3000
- [ ] IP da impressora configurado no painel e testado
- [ ] Suco do dia e prato do dia configurados no painel
- [ ] Teste de pedido feito via WhatsApp ✅

---

**Suporte:** Consulte os logs do backend para diagnóstico (`npm run dev` mostra tudo em tempo real).

**Expansão:** O sistema foi construído de forma modular. Cada serviço (WhatsApp, impressora, banco) é independente e pode ser substituído ou expandido sem afetar o restante.
