
# SaaS de Inscrição para Eventos - Igreja Adventista do Sétimo Dia

Sistema completo para gerenciamento de eventos e inscrições da IASD, com integração Mercado Pago e gestão de usuários por perfis.

## 🚀 Tecnologias

**Backend:**
- Node.js + Express
- PostgreSQL
- JWT Authentication
- Mercado Pago Integration
- SMTP Gmail
- AWS S3 (uploads)

**Frontend:**
- Vue.js 3 (Composition API)
- TailwindCSS
- Chart.js
- Lucide Icons

## 📋 Funcionalidades

- ✅ Autenticação JWT com perfis (Admin, Tesouraria, Diretor, Participante)
- ✅ Cadastro completo de usuários, ministérios, cargos, igrejas
- ✅ Gestão de eventos com sistema de lotes
- ✅ Inscrições com busca por CPF
- ✅ Pagamentos via Pix e Cartão (Mercado Pago)
- ✅ Geração de comprovantes PDF com QR Code
- ✅ Dashboard personalizado por perfil
- ✅ Tema claro/escuro
- ✅ Upload de imagens
- ✅ Envio de emails automático

## 🏃 Como executar

### 🪟 Executando no Windows (Desenvolvimento Local)

Se você está rodando no **Windows** pela primeira vez, siga nossos guias específicos:

#### 🚀 Início Rápido (5 minutos)
1. Instale o PostgreSQL
2. Dê duplo clique em `init-db-windows.bat`
3. Configure o arquivo `.env` quando solicitado
4. Dê duplo clique em `start-servers-windows.bat`

📖 **Guia Detalhado:** [WINDOWS_QUICKSTART.md](./WINDOWS_QUICKSTART.md)

📖 **Configuração Completa:** [LOCAL_SETUP_GUIDE.md](./LOCAL_SETUP_GUIDE.md)

🔧 **Problemas?** [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)

#### Scripts Windows Disponíveis
- **`init-db-windows.bat`** - Configura o banco de dados local
- **`start-servers-windows.bat`** - Inicia backend e frontend
- **`stop-servers-windows.bat`** - Para os servidores

---

### 🐧 Executando no Linux/Mac

#### Opção 1: Usando scripts automatizados (Recomendado)

##### Iniciar servidores
```bash
./start-servers.sh
```

Este script irá:
- Verificar se os servidores já estão rodando
- Iniciar o backend na porta 3001
- Iniciar o frontend na porta 3000
- Exibir informações sobre os servidores e credenciais de teste
- Salvar os PIDs dos processos para parada posterior

##### Parar servidores
```bash
./stop-servers.sh
```

Este script irá:
- Encerrar o backend e frontend usando os PIDs salvos
- Limpar processos órfãos
- Liberar as portas 3000 e 3001

#### Opção 2: Executando manualmente

##### Backend
```bash
cd backend
npm install
npm run dev
```

##### Frontend
```bash
cd frontend
npm install
npm run dev
```

### URLs de Acesso

- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:3001/api

### Credenciais de Teste

- **Email:** admin@iasd.com
- **Senha:** admin123

## 👥 Perfis de Usuário

- **Administrador**: Acesso completo ao sistema
- **Tesouraria**: Métricas financeiras e confirmação de pagamentos
- **Diretor**: Eventos e inscrições do seu ministério/igreja
- **Participante**: Visualização das próprias inscrições

## 💳 Integração Mercado Pago

- Pagamentos via Pix (QR Code e copia-e-cola)
- Pagamentos via Cartão de Crédito
- Webhook automático para confirmação
- Geração de comprovantes PDF

## 📧 Sistema de E-mails

- Envio automático de credenciais
- Confirmações de pagamento
- Notificações de eventos

## 🌐 Deploy em Produção

O sistema está pronto para deploy em produção usando:
- **Railway**: Backend + PostgreSQL (gratuito até 500h/mês)
- **Vercel**: Frontend (gratuito com domínios ilimitados)

### Quick Start

```bash
# Backend (Railway)
cd backend
npx railway login && npx railway init
npx railway add  # PostgreSQL
npx railway up

# Frontend (Vercel)
cd frontend
npx vercel login && npx vercel --prod
```

### Documentação Completa

📚 **[DEPLOY.md](./DEPLOY.md)** - Guia completo passo a passo  
⚡ **[QUICK_START_DEPLOY.md](./QUICK_START_DEPLOY.md)** - Deploy rápido em 5 minutos

Ou use os scripts automáticos:
```bash
./deploy-railway.sh   # Deploy do backend
./deploy-vercel.sh    # Deploy do frontend
```

---

**Desenvolvido para a Igreja Adventista do Sétimo Dia**
# saas-distrito
