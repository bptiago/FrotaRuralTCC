<div align="center">

# 🚜 Frota Rural

### Conectando o campo com tecnologia e eficiência.

Marketplace de **locação de maquinário agrícola**: o locador anuncia a máquina parada, o locatário reserva na safra, e a plataforma cuida do pagamento, do contrato assinado e da validação de documentos.

<br />
<img src="https://raw.githubusercontent.com/carloshobmeier/Assets/refs/heads/main/frota_rural/frota_rural.jpg" alt="Frota Rural — maquinário agrícola disponível para locação" width="100%" />
<br />
<br />

[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Django](https://img.shields.io/badge/Django-6.0-0C4B33?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com)
[![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Redis](https://img.shields.io/badge/Redis-7.4-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.21-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org)
![GitHub Stars](https://img.shields.io/github/stars/bptiago/FrotaRuralTCC?style=for-the-badge)

<samp>

[**Sobre**](#-sobre-o-projeto) &nbsp;•&nbsp;
[**Funcionalidades**](#-funcionalidades) &nbsp;•&nbsp;
[**Arquitetura**](#-arquitetura) &nbsp;•&nbsp;
[**Stack**](#-stack-de-tecnologias) &nbsp;•&nbsp;
[**Executar**](#-como-executar) &nbsp;•&nbsp;
[**Testes**](#-testes-e-qualidade) &nbsp;•&nbsp;
[**API**](#-documentação-da-api) &nbsp;•&nbsp;
[**Equipe**](#-equipe)

</samp>

</div>

---

## 📖 Sobre o Projeto

Colheitadeiras e tratores passam boa parte do ano parados, enquanto pequenos e médios produtores não conseguem comprá-los. O **Frota Rural** liga os dois lados: o **Locador** gera receita com o equipamento ocioso e o **Locatário** acessa o maquinário sem investir na compra.

> **Locador** anuncia → **Locatário** busca e reserva → o **Locador** aprova → o locatário **paga** → as duas partes **assinam o contrato digital** → a locação é acompanhada até a **avaliação** final.

Este repositório é um **monorepo**. O `BackEnd/` é um **monolito Django modular** (um único processo e um único banco, dividido em apps por domínio) e o `FrontEnd/` é uma SPA React que consome a API REST desse monolito.

---

## ✨ Funcionalidades

| | Módulo | O que entrega |
|:---:|:---|:---|
| 📢 | **Anúncios e máquinas** | Cadastro de equipamentos com fotos, ficha técnica e localização. Anúncios passam por moderação do administrador antes de ir ao ar. |
| 💡 | **Sugestão de preço por IA** | Pesquisa o valor de mercado da máquina (Groq ou Gemini, com busca na web) e um algoritmo determinístico converte em tarifa de locação. Sem dados confiáveis, o preço continua manual. |
| 🔎 | **Busca e recomendações** | Filtros por período, atividade e região, mais recomendações de anúncios. |
| 📅 | **Locações** | Reserva com verificação de disponibilidade no servidor, política e regras de cancelamento, atribuição de operador, leitura de horímetro e **recorrência** (semanal, quinzenal ou mensal, de 2 a 12 reservas). |
| 💳 | **Pagamentos** | Checkout hospedado do Stripe. O pagamento só é confirmado pelo webhook, e há conciliação e reembolso. |
| 📝 | **Contratos e assinatura eletrônica** | Contrato gerado a partir de cláusulas, congelado em revisões, com aditivos, código OTP opcional e evidência do aceite (IP, data e hash). |
| 🤖 | **Validação de CNH por ML** | Dois modelos independentes: um confere se o arquivo é uma CNH e lê os campos por OCR, o outro dá um índice de veracidade (0–100) aos dados digitados. |
| 💬 | **Chat em tempo real** | Mensagens 1:1 por WebSocket (Django Channels + Redis), com leitura, contador de não lidas, denúncia e filtro de palavras. |
| 🔔 | **Notificações** | Avisos de eventos da locação, com leitura e dispensa. |
| ⭐ | **Avaliações** | Reputação pública de locadores e locatários. |
| 📊 | **Dashboards** | Painéis separados para Locador, Locatário e Administrador. |
| 🛡️ | **Administração** | Moderação de anúncios, documentos e chat, e advertência, suspensão ou banimento de usuários. |
| 🔐 | **Autenticação** | Login com JWT, recuperação de senha por e-mail e rotas protegidas por perfil. |
| 📈 | **Observabilidade** | Health checks, métricas Prometheus, logs JSON, Grafana e Alertmanager (opcional). |

---

## 🧱 Arquitetura

```mermaid
flowchart LR
    U([👤 Usuário])

    subgraph client["🖥️ Cliente"]
        FE["<b>FrontEnd</b><br/>React 19 · Vite · TypeScript<br/>Tailwind 4 · shadcn/ui"]
    end

    subgraph mono["⚙️ Monolito Django (ASGI · Daphne)"]
        BE["<b>API REST</b> /api/<br/>DRF · SimpleJWT · OpenAPI"]
        WS["<b>WebSocket</b><br/>Django Channels"]
        ML["<b>Módulo de ML</b><br/>venv Python 3.13<br/>chamado via subprocess"]
    end

    DB[("🗄️ PostgreSQL 17<br/>local ou Supabase")]
    RD[("⚡ Redis 7<br/>channel layer")]
    EXT["☁️ Serviços externos<br/>Stripe · Resend · Firebase Storage<br/>Groq / Gemini"]

    U --> FE
    FE -- "HTTP · JWT" --> BE
    FE -- "WS" --> WS
    BE --> DB
    WS --> RD
    BE -- "subprocess" --> ML
    BE --> EXT
```

### Apps do backend

Cada app é um módulo de domínio dentro do mesmo projeto Django (`BackEnd/djangoapi`). Todos montam suas rotas sob `/api/`.

| App | Responsabilidade |
|:---|:---|
| `authentication` | Login, refresh e logout com JWT, recuperação de senha |
| `users` | Perfis de locador, locatário e operador, e foto de perfil |
| `machines` | Cadastro e gestão do maquinário |
| `postings` | Anúncios, fotos, moderação e recomendações |
| `rentals` | Locações, cancelamento, horímetro, recorrência e dashboard do locador |
| `contracts` | Contrato, revisões, aditivos, assinatura e evidência |
| `payments` | Checkout Stripe, webhook, disponibilidade, cotação e reembolso |
| `pricing` | Sugestão de valor/hora (Groq ou Gemini + motor determinístico) |
| `document_validation` | CNH, certificações e integração com os modelos de ML |
| `chat` | Threads, mensagens, moderação e consumer WebSocket |
| `notifications` | Notificações de eventos da locação |
| `reviews` | Avaliações entre as partes |
| `administration` | Moderação e ações administrativas |
| `common` | Observabilidade, tratamento de erros, imagens e utilitários |
| `api` | Models transversais, comandos de banco e seed |

### Módulo de ML

O TensorFlow ainda não suporta o Python mais recente, então o ML roda em um `venv` separado (`BackEnd/ml/venv`) e o Django o chama por `subprocess`. Os dois modelos são independentes entre si e o Django os conecta ao salvar a CNH.

| | `cnh_image` | `cnh_data` |
|:---|:---|:---|
| **Pergunta** | O arquivo é uma CNH? O que está escrito nela? | Os dados digitados são verdadeiros? |
| **Técnica** | MobileNetV2 (TensorFlow) + OCR (RapidOCR) | Regras, comparação com o OCR e `HistGradientBoosting` (scikit-learn) |
| **Efeito** | Preenche o formulário com os campos lidos | Grava o índice de veracidade e pode marcar a CNH como `rejected` |

Detalhes em [`BackEnd/ml/README.md`](BackEnd/ml/README.md). O modo do segundo modelo (`off`, `shadow` ou `enforce`) é controlado por `ML_PLAUSIBILITY_MODE`.

### Banco de dados

O schema real é versionado pelas migrations de cada app Django. Como referência, o modelo lógico está em [`Documentation/structure/schema.sql`](Documentation/structure/schema.sql) e o modelo de dados ampliado em [`Documentation/structure/BD_Ampliado.pdf`](Documentation/structure/BD_Ampliado.pdf).

---

## 🧰 Stack de Tecnologias

| Camada | Tecnologias |
|:---|:---|
| **FrontEnd** | React 19 · TypeScript 5.9 · Vite 8 · Tailwind CSS 4 · shadcn/ui (Radix) · React Router 7 · TanStack Query · React Hook Form + Zod · Axios · Recharts · Framer Motion |
| **BackEnd** | Python 3.13 · Django 6 · Django REST Framework · SimpleJWT · Django Channels + Daphne · drf-spectacular · psycopg 3 |
| **Dados** | PostgreSQL 17 · Redis 7 (somente para o chat) |
| **Machine Learning** | TensorFlow 2.21 (MobileNetV2) · scikit-learn · RapidOCR + ONNX Runtime · OpenCV · Pillow · pdf2image |
| **Integrações** | Stripe (pagamentos) · Resend (e-mail) · Firebase Storage (imagens) · Groq / Gemini / Anthropic (preço por IA) · Supabase (PostgreSQL hospedado, opcional) |
| **Testes e qualidade** | Vitest + Testing Library · Playwright · Django test runner + coverage · ruff · mypy · ESLint |
| **DevOps** | Docker Compose · GitHub Actions · Prometheus · Grafana · Alertmanager |

---

## 🚀 Como Executar

### Opção recomendada: Docker Compose

O ambiente sobe PostgreSQL, Redis, Django (Daphne) e Vite com hot reload. Node, Python e as dependências de ML ficam dentro dos containers.

**Pré-requisitos:** Docker Desktop em execução, Docker Compose 2.24.4+, Git e Python 3.10+ no host (só para o script de apoio).

```bash
python3 Devops/dev.py up
python3 Devops/dev.py check-db
```

| Serviço | Endereço |
|:---|:---|
| FrontEnd | http://localhost:5173 |
| API | http://localhost:8000/api/ |
| Swagger UI | http://localhost:8000/api/schema/swagger-ui |

O banco é escolhido pela branch: `develop`, `acceptance` e branches de feature usam PostgreSQL local em Docker, e `main` usa Supabase com o arquivo privado `.env.supabase`. Pare o app (`python3 Devops/dev.py down`) antes de trocar de branch. Para rodar com portas deslocadas, use `--port-offset N`.

Para popular o ambiente com dados fictícios:

```bash
python3 Devops/dev.py seed-preview --mode local
python3 Devops/dev.py seed --mode local
```

O seed é idempotente e cria um locador, um locatário e um administrador de demonstração. Os e-mails e a senha inicial estão em [`Devops/SEED.md`](Devops/SEED.md).

Guias detalhados:

- [`Devops/QUICK_START.md`](Devops/QUICK_START.md) e [`Devops/DEVELOPMENT.md`](Devops/DEVELOPMENT.md): modos de banco, portas e hot reload
- [`Devops/SUPABASE.md`](Devops/SUPABASE.md): conexão com o Supabase
- [`Devops/STRIPE.md`](Devops/STRIPE.md): pagamentos em modo de teste com webhook local
- [`Devops/OBSERVABILIDADE.md`](Devops/OBSERVABILIDADE.md): Prometheus, Grafana e Alertmanager
- [`Devops/CI_CD.md`](Devops/CI_CD.md): pipelines

### Variáveis de ambiente

Copie [`.env.example`](.env.example) para `.env` na raiz e ajuste os valores. As integrações são opcionais: sem a chave, o recurso correspondente fica desativado e o resto do app funciona.

| Variável | Para quê |
|:---|:---|
| `DJANGO_SECRET_KEY`, `DJANGO_DEBUG` | Configuração do Django |
| `POSTGRES_*` ou `DATABASE_URL` | Banco de dados |
| `REDIS_URL`, `CHANNEL_LAYER_BACKEND` | Chat em tempo real (`memory` só serve em debug com um processo) |
| `RESEND_API_KEY` | E-mails de recuperação de senha |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | Pagamentos |
| `FIREBASE_STORAGE_BUCKET`, `FIREBASE_CREDENTIALS_FILE` | Armazenamento de imagens |
| `PRICING_AI_PROVIDER`, `GROQ_API_KEY`, `GEMINI_API_KEY`, `ANTHROPIC_API_KEY` | Sugestão de preço por IA |
| `CONTRACT_SIGNATURE_REQUIRE_OTP` | Exige OTP na assinatura do contrato |
| `ML_PLAUSIBILITY_MODE`, `ML_PLAUSIBILITY_THRESHOLD` | Modelo de veracidade dos dados da CNH |
| `VITE_API_BASE_URL`, `VITE_WS_BASE_URL` | Endereços da API e do WebSocket no FrontEnd |

### Execução nativa (sem Docker)

Requer Python 3.13, Node 22+, PostgreSQL 17 e Redis. O ML usa Poppler para ler PDFs (`brew install poppler` no macOS).

<details>
<summary><b>Passo a passo</b></summary>

<br />

**1. BackEnd**

```bash
cd BackEnd
python3.13 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r docs/requirements.txt
python manage.py migrate
python manage.py runserver        # a API sobe em http://127.0.0.1:8000
```

O `.env` do backend define `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `FRONTEND_URL` e as chaves das integrações que você for usar. Use `python seed.py --dry-run` e depois `python seed.py` para popular o banco.

**2. Módulo de ML**

```bash
cd BackEnd/ml
python3.13 -m venv venv
./venv/bin/pip install -r requirements.txt
```

Não é preciso iniciar nada: o Django chama o `classify.py` de cada modelo nesse interpretador.

**3. FrontEnd**

```bash
cd FrontEnd
cp .env.example .env
npm install
npm run dev                       # http://localhost:5173
```

</details>

---

## ✅ Testes e Qualidade

| Onde | Comando |
|:---|:---|
| FrontEnd, unitários | `npm test` (Vitest) |
| FrontEnd, cobertura | `npm run test:coverage` |
| FrontEnd, ponta a ponta | `npm run test:e2e` (Playwright) |
| FrontEnd, lint e build | `npm run lint` e `npm run build` |
| BackEnd, testes | `CHANNEL_LAYER_BACKEND=memory DJANGO_DEBUG=true python manage.py test` |
| BackEnd, lint e tipos | `ruff check .`, `ruff format --check .` e `mypy .` |
| Ambiente Docker | `python3 Devops/dev.py test` e `python3 Devops/dev.py e2e` |

Os comandos do FrontEnd rodam em `FrontEnd/` e os do BackEnd em `BackEnd/`, com as dependências de `docs/requirements-dev.txt`.

O workflow [`playwright.yml`](.github/workflows/playwright.yml) roda em pull requests para `develop`, `acceptance` e `main`. Ele valida a configuração do Docker e da observabilidade, faz lint, build e testes do FrontEnd com cobertura, e depois sobe a stack isolada para verificar migrations, rodar os testes do backend com cobertura, validar o schema OpenAPI e executar os testes de navegador. A CI sempre usa um PostgreSQL descartável e nunca o Supabase.

---

## 📚 Documentação da API

Com o backend rodando, a documentação **OpenAPI 3** é gerada pelo `drf-spectacular`:

| Recurso | Caminho |
|:---|:---|
| Swagger UI | `/api/schema/swagger-ui` |
| ReDoc | `/api/schema/redoc` |
| Schema OpenAPI | `/api/schema` |
| Django Admin | `/admin/` |
| Saúde (liveness e readiness) | `/health/live` e `/health/ready` |

A coleção do Postman está em [`BackEnd/docs/postman/`](BackEnd/docs/postman).

---

## 📂 Estrutura de Diretórios

```text
FrotaRuralTCC/
├── BackEnd/                  # Monolito Django (API REST + WebSocket)
│   ├── djangoapi/            # Settings, ASGI e rotas raiz
│   ├── authentication/ users/ machines/ postings/ rentals/
│   ├── contracts/ payments/ pricing/ document_validation/
│   ├── chat/ notifications/ reviews/ administration/
│   ├── common/ api/          # Utilitários, observabilidade e models transversais
│   ├── ml/                   # Modelos cnh_image e cnh_data, dados e venv próprio
│   ├── demo_seed/ seed.py    # Dados de demonstração
│   └── docs/                 # requirements e coleção Postman
│
├── FrontEnd/                 # SPA React
│   ├── src/
│   │   ├── app/              # Roteamento (públicas, protegidas e admin)
│   │   ├── features/         # Um módulo por domínio: api, hooks, components, types
│   │   ├── pages/            # Telas
│   │   ├── components/       # Componentes compartilhados e shadcn/ui
│   │   ├── contexts/         # Autenticação e WebSocket do chat
│   │   └── shared/           # HTTP, hooks e utilitários
│   ├── tests/                # Testes de ponta a ponta (Playwright)
│   └── Design_System/        # Protótipos e referências visuais
│
├── Devops/                   # dev.py, Docker, observabilidade e guias
├── Documentation/            # ADRs, fluxos (artifacts/), estrutura e requisitos
├── ChromeExtension/          # Atalhos de login para validação local
├── brag-output/              # Vídeo de apresentação
├── compose.yaml              # Stack local (db, redis, backend, frontend)
└── compose.observability.yaml
```

---

## 📑 Documentação Adicional

- [`Documentation/adr/`](Documentation/adr): decisões de arquitetura (ambiente containerizado, preço por diária, plausibilidade e OCR da CNH)
- [`Documentation/artifacts/README_Fluxo_Assinatura.md`](Documentation/artifacts/README_Fluxo_Assinatura.md): caminho de execução da assinatura eletrônica
- [`Documentation/artifacts/README_Chat_Arquitetura.md`](Documentation/artifacts/README_Chat_Arquitetura.md): arquitetura do chat em tempo real
- [`Documentation/artifacts/README_Sugestao_Preco_Hora.md`](Documentation/artifacts/README_Sugestao_Preco_Hora.md): algoritmo de sugestão de preço
- [`Documentation/artifacts/README_Recorrencia_Aluguel.md`](Documentation/artifacts/README_Recorrencia_Aluguel.md): recorrência de locações
- [`Documentation/artifacts/README_Notificacoes_Locacao.md`](Documentation/artifacts/README_Notificacoes_Locacao.md): notificações
- [`ChromeExtension/README.md`](ChromeExtension/README.md): extensão que preenche o login com as contas de teste

---

## 👥 Equipe

<div align="center">

<table>
  <tr>
    <td align="center" width="160">
      <a href="https://github.com/bptiago">
        <img src="https://github.com/bptiago.png" width="90" alt="Tiago Prestes" /><br />
        <sub><b>Tiago Prestes</b></sub>
      </a>
    </td>
    <td align="center" width="160">
      <a href="https://github.com/joaoson">
        <img src="https://github.com/joaoson.png" width="90" alt="João Vitor de Freitas" /><br />
        <sub><b>João Vitor de Freitas</b></sub>
      </a>
    </td>
    <td align="center" width="160">
      <a href="https://github.com/carloshobmeier">
        <img src="https://github.com/carloshobmeier.png" width="90" alt="Carlos Hobmeier" /><br />
        <sub><b>Carlos Hobmeier</b></sub>
      </a>
    </td>
    <td align="center" width="160">
      <a href="https://github.com/mandiqs">
        <img src="https://github.com/mandiqs.png" width="90" alt="Amanda Queiroz" /><br />
        <sub><b>Amanda Queiroz</b></sub>
      </a>
    </td>
  </tr>
</table>

</div>

---

<div align="center">

<sub>🌱 <b>Frota Rural</b> © 2026 — Transformando a locação de maquinário agrícola.</sub>

<br />

<sub><a href="#-frota-rural">▲ voltar ao topo</a></sub>

</div>
