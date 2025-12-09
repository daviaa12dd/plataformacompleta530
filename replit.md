# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration, PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. Its business vision is to provide a comprehensive, automated solution for modern businesses, enhancing efficiency and market competitiveness.

## User Preferences
Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
-   **Frontend Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
-   **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
-   **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and universal browser-based printing.

### Technical Implementations
-   **Backend Framework:** Express.js with TypeScript.
-   **Database:** Supabase PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based, designed for multi-tenant isolation.
-   **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering.
-   **Form System:** Multi-page wizard for public forms with page-level validation and progress tracking. Supports professional slug-based URLs (e.g., `/minha-empresa/form/cadastro-clientes`) with automatic slug generation and backward compatibility for UUID-based URLs.
-   **CPF Compliance Consultant System:** Utilizes a dual Supabase setup for workspace data and a global, multi-tenant CPF compliance cache, with intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption, and automatic cost tracking. Includes PDF download functionality for compliance reports with secure tenant isolation.
-   **CPF Compliance → WhatsApp Label Sync:** Automatic polling system monitors CPF compliance status changes in Supabase Master and updates WhatsApp lead labels (e.g., "CPF aprovado", "CPF reprovado").
-   **Core Features:** Robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Printing System:** 100% browser-based printing for any printer via PDFKit + bwip-js for server-side PDF generation with embedded barcodes/QR codes.
-   **Revendedora Feature Export System:** Comprehensive export configuration for the revendedora feature module, including all admin, reseller, and public pages, hooks, components, services, contexts, and layouts.
-   **Leads Pipeline/Kanban:** Integrates form submissions and client data from WhatsApp into a multi-stage pipeline, automatically assigning labels and persisting client data across stages.
-   **Data Export System:** Allows exporting 46+ database tables to JSON or Excel (.xlsx) with metadata, individually or all at once.

### System Design Choices
-   **Deployment Environment:** Node.js 20 on Replit.
-   **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
-   **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.
-   **Configuration Storage:** Supabase credentials can be stored in the database, a local file (`data/supabase-config.json`), or environment variables, with a defined priority for retrieval.
-   **Security:** SQL Injection prevention via Drizzle ORM, multi-tenant isolation for reads and writes through `tenantId` filtering and validation, and secure API endpoints.
-   **Supabase-Only Mode:** Application can run entirely on Supabase without local PostgreSQL tables, with fallback mechanisms for leads pipeline and credentials.
-   **Mobile Responsiveness:** Redesigned navigation (Drawer-based "Mais" menu), responsive form wizard, and adaptable admin pages with vertical stacking, horizontal scrolling for tables, and touch-friendly elements.

## Recent Changes

### December 8, 2025 - CPF Compliance Logic Rewritten for Reseller Vetting
- ✅ **Intelligent Reseller Analysis:** Complete rewrite of CPF compliance logic for jewelry reseller vetting
- ✅ **Definitive Decisions Only:** System NEVER returns "revisão manual" - only "aprovado" or "reprovado"
- ✅ **Keyword-Based Fraud Detection:** Analyzes lawsuit content for theft indicators:
  - Theft: furto, roubo, apropriação indébita, subtração, receptação, desvio de mercadoria
  - Fraud: estelionato, fraude, golpe, falsificação, falsidade, 171
  - Violent: extorsão, ameaça, coação, violência
  - Criminal: tráfico, lavagem de dinheiro, sonegação
- ✅ **Multi-Source Analysis:** Uses all 3 BigDataCorp APIs (processes + basic data + collections)
- ✅ **CPF Status Verification:** Rejects irregular CPF statuses (Suspensa, Cancelada, Nula)
- ✅ **Financial Stability Check:** Rejects candidates with 5+ active collections or 12+ months debt history
- ✅ **Age Verification:** Rejects minors (under 18)
- ✅ **Risk Score Integration:** Uses unified risk score calculation across all data sources
- 📍 **Modified File:** `server/lib/datacorpCompliance.ts` - Added `analyzeResellerCompliance()` function

### December 8, 2025 - Form Wizard Pagination Bug Fix
- ✅ **Fixed Question/Answer Separation Bug:** Questions and their answer options (radio buttons, text inputs) now stay together on the same page
- ✅ **Root Cause:** `buildFinalElements` and `handleDragEnd` functions were inserting `pageBreak` elements between each question
- ✅ **Solution:** Removed per-question pageBreak insertions while preserving the welcome-to-questions page break
- ✅ **Manual Page Breaks Still Work:** Users can still add explicit page breaks via the toolbar
- 📍 **Modified File:** `src/features/formularios-platform/components/SimplifiedFormWizard.tsx`

### December 8, 2025 - Automatic CPF Compliance Check on Form Submission
- ✅ **Auto CPF Check Implemented:** When a form submission with CPF is processed, the system now automatically triggers a CPF compliance check
- ✅ **Cache-First Architecture:** Checks Supabase Master cache first to avoid duplicate BigDataCorp API calls
- ✅ **Dual Supabase Sync:** Results saved to both Supabase Master (cache) and Supabase Cliente (history)
- ✅ **Fire-and-Forget Pattern:** CPF check runs asynchronously, doesn't block lead creation
- ✅ **Smart Deduplication:** Only triggers for new leads with CPF or existing leads getting CPF for the first time
- 📍 **Modified File:** `server/formularios/services/leadSync.ts` - Added `triggerAutoCPFCheck()` function

### December 8, 2025 - Full Automation Verification Complete
- ✅ **FormPoller Working:** 17 form submissions synced from Supabase Master
- ✅ **FormMappingSync Working:** 9 forms synchronized with company_slug
- ✅ **CPFPoller Working:** 3 CPF compliance queries processed
- ✅ **Lead Creation Working:** Leads created with proper pipeline status (formulario-aprovado/formulario-reprovado)
- ✅ **CPF Normalization Working:** CPFs being normalized and stored (e.g., 145.155.666-79 → 14515566679)
- ✅ **Credential Fallback Chain Working:** Secrets → Database (tenant=system) → Environment Variables
- ✅ **Supabase credentials synced** from Replit Secrets to database with tenant_id=system at startup
- ✅ **AES-256-GCM encryption** working for stored credentials

### December 8, 2025 - Fresh GitHub Import - Replit Environment Setup Complete ✅
- ✅ Successfully imported from GitHub and configured for Replit environment
- ✅ PostgreSQL database provisioned via Replit Database
- ✅ JWT_SECRET generated and configured: `svKNCfZUcut/mBeeci3wqF48ESSwMogcfDUBXuzywYI=`
- ✅ All npm dependencies installed (999 packages total)
  - Fresh install completed successfully
  - All dependencies working correctly
- ✅ Database migrations completed successfully - all tables created via Drizzle (`npm run db:push`)
- ✅ Development workflow configured: "Start application" → npm run dev (port 5000)
- ✅ Deployment configured for autoscale deployment (stateless web app)
  - Build command: npm run build
  - Run command: npm start
  - Deployment target: autoscale (on-demand scaling for web traffic)
- ✅ Application running and verified on port 5000
  - Express server integrated with Vite middleware
  - Vite HMR connected and working
  - Frontend serving at 0.0.0.0:5000 (proxied to user's webview)
  - Login page successfully rendered with "Nexus Intelligence" branding
- ✅ 9 default WhatsApp labels created automatically:
  - Contato inicial, Formulário incompleto, Aprovado formulário, Reprovado formulário
  - CPF aprovado, CPF reprovado, Marcação de reunião pendente/completo, Consultor
- ✅ All background jobs and automation systems initialized:
  - Email queue, Analytics queue, Notifications queue, Data processing queue
  - Form polling (Supabase sync every 2 minutes)
  - CPF compliance polling (every 3 minutes)
  - Limit monitoring (every 5 minutes)
- ✅ Vite dev server properly configured with allowedHosts: ['all'] for Replit proxy
- ✅ Frontend properly configured to run on 0.0.0.0:5000 with HMR working
- ✅ Backend server running on localhost (Express)
- Default login credentials: admin@example.com / (password auto-generated on first startup - check server logs)
- ⚠️ Supabase is OPTIONAL - configure via UI at /configuracoes if needed for advanced features

## 💰 Exportação Otimizada - Economize 95% de Créditos!

### Problema
Exportar sem otimização: ~500 créditos (~800MB)

### Solução
Exportar com otimização: ~25 créditos (~40MB)

### Como Usar

**ANTES de exportar:**
```bash
bash scripts/limpar-antes-exportar.sh
```

**DEPOIS de importar:**
```bash
bash scripts/restaurar-apos-importar.sh
```

### Documentação Completa
- `GUIA_EXPORT_OTIMIZADO.md` - Passo a passo detalhado
- `PRESERVACAO_COMPLETA_ESTADO.md` - Checklist de preservação
- `DOCUMENTATION.md` - Documentação técnica completa

## 🔐 Secrets Necessários

### Obrigatório
- `JWT_SECRET` - Chave para tokens JWT (gere com `openssl rand -base64 32`)

### Opcionais (para funcionalidades avançadas)
- `REACT_APP_SUPABASE_URL` - URL do Supabase do cliente
- `REACT_APP_SUPABASE_ANON_KEY` - Chave anônima do Supabase
- `TOKEN_ID` - ID do token BigDataCorp
- `CHAVE_TOKEN` - Chave de acesso BigDataCorp
- `SUPABASE_MASTER_URL` - URL do Supabase Master (cache global)
- `SUPABASE_MASTER_SERVICE_ROLE_KEY` - Service role key do Master

## Supabase Configuration (OPCIONAL - Para recursos avançados)

### Secrets Opcionais
Supabase é opcional. Configure apenas se precisar dos recursos avançados:
- `REACT_APP_SUPABASE_URL` - URL do projeto Supabase (ex: https://xxx.supabase.co)
- `REACT_APP_SUPABASE_ANON_KEY` - Chave anônima do Supabase

### Tabelas de Configuração
1. **`app_settings` (PostgreSQL Local)**: Armazena `supabase_url`, `supabase_anon_key`, `active_form_id`, `active_form_url`
2. **`supabase_config` (PostgreSQL Local)**: Credenciais criptografadas por tenant
3. **`app_settings` (Supabase Externo)**: Apenas `active_form_id` e `active_form_url`

### Comportamento ao Selecionar Formulário Ativo
- Rota: `POST /api/formularios/config/ativo`
- Arquivo: `server/routes/formularios.ts`
- Campos atualizados: `active_form_id` e `active_form_url` (NÃO altera `supabase_url`)

### Prioridade de Credenciais
1. Secrets do Replit (REACT_APP_SUPABASE_URL)
2. Banco PostgreSQL local (supabase_config)
3. Arquivo local (data/supabase-config.json)

### Rotas Principais
- `/login` - Login
- `/formulario` - Plataforma de formulários (requer login)
- `/form/:id` - Formulário público

## External Dependencies
-   **Supabase PostgreSQL:** Main database and authentication service.
-   **Evolution API:** For WhatsApp Business integration.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching (currently using in-memory cache).
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.
-   **Fabric.js:** Used for the Canva-style label designer.
-   **PDFKit + bwip-js:** For server-side PDF generation with barcodes/QR codes for printing.
-   **Tailwind CSS, Radix UI, Shadcn/ui:** Frontend styling and UI components.
-   **React Query (TanStack), React Router DOM, Wouter:** Frontend state management and routing.