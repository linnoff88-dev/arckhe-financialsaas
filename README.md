# Financial Advisor SaaS

![Financial Advisor SaaS Banner](docs/banner.png)

Plataforma SaaS de consultoria financeira pessoal com inteligêÂªncia artificial integrada.

## Sobre o Projeto

O **Financial Advisor SaaS** êÂ© uma aplicaêÂ§êÂ£o web moderna que ajuda usuêÂ¡rios a gerenciar suas finanêÂ§as pessoais e investimentos. A plataforma oferece:

- **Dashboard Interativo** - VisêÂ£o geral do portfêÂ³lio, performance e metas financeiras
- **GestêÂ£o de PortfêÂ³lio** - Acompanhamento de aêÂ§êÂµes e investimentos em tempo real
- **Consultor de IA** - Chat com inteligêÂªncia artificial (Google Gemini) para dêÂºvidas financeiras
- **NotêÂ­cias do Mercado** - Feed de notêÂ­cias financeiras via Finnhub API
- **InteligêÂªncia de Empresas** - AnêÂ¡lise detalhada de empresas e aêÂ§êÂµes
- **Metas Financeiras** - DefiniêÂ§êÂ£o e acompanhamento de objetivos financeiros
- **Analytics** - GrêÂ¡ficos e anêÂ¡lises de performance do portfêÂ³lio

## Tecnologias

### Frontend
- **React 19** - Biblioteca UI
- **TypeScript** - Tipagem estêÂ¡tica
- **Vite** - Build tool e dev server
- **Tailwind CSS** - EstilizaêÂ§êÂ£o
- **React Router** - NavegaêÂ§êÂ£o SPA
- **Chart.js** - GrêÂ¡ficos interativos
- **Lucide React** - êÂcones

### Backend & ServiêÂ§os
- **Supabase** - AutenticaêÂ§êÂ£o e banco de dados PostgreSQL
- **Google Gemini AI** - Consultor financeiro com IA
- **Finnhub API** - Dados de mercado e cotaêÂ§êÂµes em tempo real

## Estrutura do Projeto

```
src/
ê¢âÅê¢ââ¬ê¢ââ¬ components/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ ai/                 # Chat com IA
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ auth/               # AutenticaêÂ§êÂ£o
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ dashboard/          # Cards do dashboard
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ layout/             # Sidebar e navegaêÂ§êÂ£o
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ portfolio/          # GestêÂ£o de portfêÂ³lio
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ ui/                 # Componentes reutilizêÂ¡veis
ê¢âÅê¢ââ¬ê¢ââ¬ contexts/               # Context API (Auth)
ê¢âÅê¢ââ¬ê¢ââ¬ layouts/                # Layouts de pêÂ¡gina
ê¢âÅê¢ââ¬ê¢ââ¬ pages/                  # PêÂ¡ginas da aplicaêÂ§êÂ£o
ê¢âÅê¢ââ¬ê¢ââ¬ services/               # IntegraêÂ§êÂµes com APIs
ê¢ââê¢ââ¬ê¢ââ¬ lib/                    # ConfiguraêÂ§êÂµes (Supabase)
```

## InstalaêÂ§êÂ£o

### PrêÂ©-requisitos
- Node.js 18+
- Conta no Supabase
- API Key do Finnhub
- API Key do Google Gemini

### Setup

1. Clone o repositêÂ³rio:
```bash
git clone https://github.com/linnoff88-dev/FinancialSaaS.git
cd FinancialSaaS
```

2. Instale as dependêÂªncias:
```bash
npm install
```

3. Configure as variêÂ¡veis de ambiente:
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

## Scripts DisponêÂ­veis

| Comando | DescriêÂ§êÂ£o |
|---------|-----------|
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Gera build de produêÂ§êÂ£o |
| `npm run preview` | Preview do build de produêÂ§êÂ£o |
| `npm run lint` | Executa o ESLint |

## Funcionalidades Principais

### Dashboard
VisêÂ£o consolidada com cards de:
- Valor total do portfêÂ³lio
- Performance diêÂ¡ria/mensal
- AlocaêÂ§êÂ£o de ativos
- Metas financeiras
- êÅ¡ltimas transaêÂ§êÂµes
- Pulso do mercado

### PortfêÂ³lio
- Adicionar/remover aêÂ§êÂµes
- Visualizar holdings
- CotaêÂ§êÂµes em tempo real
- HistêÂ³rico de transaêÂ§êÂµes

### Consultor IA
Chat integrado com Google Gemini para:
- Tirar dêÂºvidas sobre investimentos
- AnêÂ¡lise de portfêÂ³lio
- RecomendaêÂ§êÂµes personalizadas
- EducaêÂ§êÂ£o financeira

### NotêÂ­cias
Feed de notêÂ­cias financeiras filtradas por:
- Mercado geral
- AêÂ§êÂµes especêÂ­ficas do portfêÂ³lio

## LicenêÂ§a

Este projeto êÂ© privado e de uso restrito.

---

Desenvolvido com React + TypeScript + Vite

---

Projeto adaptado da comunidade ARCKHê TDS - ARCKHÉe