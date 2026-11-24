# Financial Advisor SaaS

![Financial Advisor SaaS Banner](docs/banner.png)

Plataforma SaaS de consultoria financeira pessoal com inteligÃªncia artificial integrada.

## Sobre o Projeto

O **Financial Advisor SaaS** Ã© uma aplicaÃ§Ã£o web moderna que ajuda usuÃ¡rios a gerenciar suas finanÃ§as pessoais e investimentos. A plataforma oferece:

- **Dashboard Interativo** - VisÃ£o geral do portfÃ³lio, performance e metas financeiras
- **GestÃ£o de PortfÃ³lio** - Acompanhamento de aÃ§Ãµes e investimentos em tempo real
- **Consultor de IA** - Chat com inteligÃªncia artificial (Google Gemini) para dÃºvidas financeiras
- **NotÃ­cias do Mercado** - Feed de notÃ­cias financeiras via Finnhub API
- **InteligÃªncia de Empresas** - AnÃ¡lise detalhada de empresas e aÃ§Ãµes
- **Metas Financeiras** - DefiniÃ§Ã£o e acompanhamento de objetivos financeiros
- **Analytics** - GrÃ¡ficos e anÃ¡lises de performance do portfÃ³lio

## Tecnologias

### Frontend
- **React 19** - Biblioteca UI
- **TypeScript** - Tipagem estÃ¡tica
- **Vite** - Build tool e dev server
- **Tailwind CSS** - EstilizaÃ§Ã£o
- **React Router** - NavegaÃ§Ã£o SPA
- **Chart.js** - GrÃ¡ficos interativos
- **Lucide React** - Ãcones

### Backend & ServiÃ§os
- **Supabase** - AutenticaÃ§Ã£o e banco de dados PostgreSQL
- **Google Gemini AI** - Consultor financeiro com IA
- **Finnhub API** - Dados de mercado e cotaÃ§Ãµes em tempo real

## Estrutura do Projeto

```
src/
â”œâ”€â”€ components/
â”‚   â”œâ”€â”€ ai/                 # Chat com IA
â”‚   â”œâ”€â”€ auth/               # AutenticaÃ§Ã£o
â”‚   â”œâ”€â”€ dashboard/          # Cards do dashboard
â”‚   â”œâ”€â”€ layout/             # Sidebar e navegaÃ§Ã£o
â”‚   â”œâ”€â”€ portfolio/          # GestÃ£o de portfÃ³lio
â”‚   â””â”€â”€ ui/                 # Componentes reutilizÃ¡veis
â”œâ”€â”€ contexts/               # Context API (Auth)
â”œâ”€â”€ layouts/                # Layouts de pÃ¡gina
â”œâ”€â”€ pages/                  # PÃ¡ginas da aplicaÃ§Ã£o
â”œâ”€â”€ services/               # IntegraÃ§Ãµes com APIs
â””â”€â”€ lib/                    # ConfiguraÃ§Ãµes (Supabase)
```

## InstalaÃ§Ã£o

### PrÃ©-requisitos
- Node.js 18+
- Conta no Supabase
- API Key do Finnhub
- API Key do Google Gemini

### Setup

1. Clone o repositÃ³rio:
```bash
git clone https://github.com/linnoff88-dev/FinancialSaaS.git
cd FinancialSaaS
```

2. Instale as dependÃªncias:
```bash
npm install
```

3. Configure as variÃ¡veis de ambiente:
```bash
cp .env.example .env
```

Edite o arquivo `.env` com suas credenciais:
```env
VITE_SUPABASE_URL=sua_url_supabase
VITE_SUPABASE_ANON_KEY=sua_chave_supabase
VITE_FINNHUB_API_KEY=sua_chave_finnhub
VITE_GEMINI_API_KEY=sua_chave_gemini
```

4. Configure o banco de dados no Supabase:
   - Execute o script `supabase/schema.sql`
   - Execute o script `supabase/seed_stocks.sql` para dados iniciais

5. Inicie o servidor de desenvolvimento:
```bash
npm run dev
```

## Scripts DisponÃ­veis

| Comando | DescriÃ§Ã£o |
|---------|-----------|
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Gera build de produÃ§Ã£o |
| `npm run preview` | Preview do build de produÃ§Ã£o |
| `npm run lint` | Executa o ESLint |

## Funcionalidades Principais

### Dashboard
VisÃ£o consolidada com cards de:
- Valor total do portfÃ³lio
- Performance diÃ¡ria/mensal
- AlocaÃ§Ã£o de ativos
- Metas financeiras
- Ãšltimas transaÃ§Ãµes
- Pulso do mercado

### PortfÃ³lio
- Adicionar/remover aÃ§Ãµes
- Visualizar holdings
- CotaÃ§Ãµes em tempo real
- HistÃ³rico de transaÃ§Ãµes

### Consultor IA
Chat integrado com Google Gemini para:
- Tirar dÃºvidas sobre investimentos
- AnÃ¡lise de portfÃ³lio
- RecomendaÃ§Ãµes personalizadas
- EducaÃ§Ã£o financeira

### NotÃ­cias
Feed de notÃ­cias financeiras filtradas por:
- Mercado geral
- AÃ§Ãµes especÃ­ficas do portfÃ³lio

## LicenÃ§a

Este projeto Ã© privado e de uso restrito.

---

Desenvolvido com React + TypeScript + Vite

---

Projeto adaptado da comunidade ARCKHÉ TDS - Marca Arckhe