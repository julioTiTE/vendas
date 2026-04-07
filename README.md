Sistema CRM de Vendas
Sistema web completo para gestão de relacionamento com clientes, orçamentos, produtos e equipe de vendas — com alertas automáticos e envio de e-mails integrado.

Aplicação fullstack desenvolvida para otimizar o processo comercial de pequenas e médias empresas. Centraliza o cadastro de clientes, controle de orçamentos, catálogo de produtos e gestão da equipe de vendas em uma única interface — com notificações automáticas por e-mail para eventos importantes.

Funcionalidades

Dashboard — visão geral com métricas de vendas, orçamentos e desempenho da equipe
Gestão de Clientes — cadastro completo com histórico de orçamentos por cliente
Orçamentos — criação, edição e acompanhamento de status (aberto, aprovado, recusado)
Catálogo de Produtos — controle de produtos e preços
Equipe de Vendedores — cadastro e gestão de vendedores
Alertas Automáticos — geração e disparo de alertas por e-mail (aniversários, clientes inativos, orçamentos em aberto)
Mensagens Prontas — templates de mensagens para agilizar a comunicação
Relatórios — exportação e visualização de dados de vendas
Envio de E-mails — integração com Resend para envio de e-mails personalizados e automáticos

Tecnologias
CamadaTecnologiaFrontendNext.js 15 (App Router), React, TypeScriptEstilizaçãoTailwind CSSBackendNext.js API RoutesORMPrismaBanco de DadosPostgreSQL (Render)E-mailResendDeployVercel

Como Rodar Localmente
Pré-requisitos

Node.js 18+
PostgreSQL (local ou Render/Supabase)

Passos
bash# Clone o repositório
git clone https://github.com/julioTiTE/vendas.git
cd vendas

# Instale as dependências
npm install

# Configure as variáveis de ambiente
cp .env.example .env
# Edite o .env com suas credenciais

# Execute as migrations do banco
npx prisma migrate dev

# Inicie o servidor de desenvolvimento
npm run dev



Crie um arquivo .env na raiz com as seguintes variáveis:
envDATABASE_URL=postgresql://usuario:senha@host:5432/nome_banco
RESEND_API_KEY=sua_chave_resend



src/
├── app/
│   ├── api/              # Endpoints da API (REST)
│   │   ├── alertas/
│   │   ├── clientes/
│   │   ├── dashboard/
│   │   ├── email/
│   │   ├── orcamentos/
│   │   ├── produtos/
│   │   ├── relatorios/
│   │   └── vendedores/
│   ├── clientes/         # Páginas de clientes
│   ├── dashboard/        # Página principal
│   ├── orcamentos/       # Gestão de orçamentos
│   ├── produtos/         # Catálogo de produtos
│   ├── relatorios/       # Relatórios
│   └── vendedores/       # Equipe de vendas
├── components/           # Componentes reutilizáveis
└── lib/                  # Utilitários e configurações


Julio — Desenvolvedor Full Stack
