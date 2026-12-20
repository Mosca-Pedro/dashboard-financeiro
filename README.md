# Dashboard Financeiro Inteligente (Crypto & Wealth)

Plataforma web para acompanhar carteira de ativos e investimentos, com gráficos de alocação e um agente de IA que analisa os dados do usuário e emite relatórios de risco, dicas de diversificação e alertas.

## Arquitetura

```
[ Front-end: React + Tailwind (Glassmorphism) ]  ->  Vercel
                    |
                    v  REST API + WebSockets
[ Back-end: Java 17 + Spring Boot 4 ]            ->  Render
        |-- Banco de dados: PostgreSQL (Spring Data JPA)  ->  Raff
        |-- Agente de IA: Groq (API compatível com OpenAI)
        |-- Notificações: Spring Mail (SMTP)
```

## Stack

**Front-end**
- React.js
- Tailwind CSS (design system Glassmorphism)
- Recharts
- Lucide Icons

**Back-end**
- Java 17 e Spring Boot 4.1
- Spring Security com autenticação JWT
- Spring Data JPA e PostgreSQL
- Spring WebSocket
- Spring Mail
- OpenPDF para exportação de relatórios
- Integração com a API da Groq (modelo `llama-3.3-70b-versatile`)

## Funcionalidades

- Cadastro, login e proteção de rotas por token JWT
- Carteira financeira com registro e listagem de transações
- Gráficos de alocação de ativos
- Agente de IA (analista financeiro) com relatórios de risco, dicas de diversificação e alertas
- Exportação de relatórios em PDF
- Notificações por e-mail

## Entidades principais

| Entidade | Campos |
|---|---|
| `User` | id, name, email, password_hash, base_currency, created_at |
| `Transaction` | id, user_id, type (BUY, SELL, DEPOSIT, WITHDRAW), asset_symbol, amount, price_per_unit, created_at |
| `AIInsight` | id, user_id, agent_name, insight_text, status (UNREAD, READ), created_at |

## Variáveis de ambiente (back-end)

| Variável | Descrição |
|---|---|
| `DB_URL` | URL JDBC do PostgreSQL, por exemplo `jdbc:postgresql://HOST:PORTA/NOME_DO_BANCO?sslmode=require` |
| `DB_USER` | Usuário do banco |
| `DB_PASSWORD` | Senha do banco |
| `JWT_SECRET` | Segredo usado para assinar os tokens JWT (use um valor longo e aleatório) |
| `GROQ_API_KEY` | Chave da API da Groq |
| `MAIL_USERNAME` | Conta SMTP usada para enviar e-mails |
| `MAIL_PASSWORD` | Senha de app da conta SMTP |
| `FRONTEND_URL` | URL do front-end, usada no CORS (sem barra no final) |
| `PORT` | Porta do servidor (padrão `8080`) |

Nunca versione valores reais dessas variáveis.

## Como rodar localmente

### Pré-requisitos

- Java 17 ou superior
- Maven
- Node.js 18 ou superior
- PostgreSQL rodando localmente, com um banco chamado `dashboard_financeiro`

### Back-end

```bash
cd backend/dashboard-financeiro
export DB_URL=jdbc:postgresql://localhost:5432/dashboard_financeiro
export DB_USER=postgres
export DB_PASSWORD=sua_senha
export JWT_SECRET=um_segredo_longo_e_aleatorio
mvn spring-boot:run
```

No Windows (PowerShell), use `$env:DB_URL="..."` no lugar de `export`.

A API sobe em `http://localhost:8080`.

### Front-end

```bash
cd frontend
npm install
npm run dev
```

Crie um arquivo `.env` na pasta `frontend` apontando para a API (por exemplo `VITE_API_URL=http://localhost:8080`). A aplicação abre em `http://localhost:5173`.

## Deploy

| Parte | Plataforma |
|---|---|
| Front-end | Vercel |
| Back-end | Render |
| Banco de dados | PostgreSQL gerenciado na Raff |

- API em produção: https://dashboard-financeiro-1u2l.onrender.com
- Front-end em produção: https://dashboard-financeiro-two-psi.vercel.app/

Observações sobre os planos gratuitos:
- O banco da Raff pausa após 7 dias sem conexões e volta em cerca de um minuto na primeira requisição.
- O banco gratuito aceita até 20 conexões, por isso o pool do back-end está limitado a 5.
- No plano gratuito do Render, o serviço pode demorar para responder após um período sem uso.

## Autor

Desenvolvido por [Mosca-Pedro](https://github.com/Mosca-Pedro).
