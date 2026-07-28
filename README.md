# Centro Universitário Cidade Verde — Consulta de Diplomas

Sistema web para **verificação pública de diplomas** com painel administrativo em URL secreta para cadastro dos alunos.

Segue o padrão institucional exigido pelo Art. 23 da Portaria MEC nº 1095/2018.

- Consulta pública por **CPF** ou **número do diploma**
- Página do diploma no estilo certificado com **foto do aluno**, **PDF do diploma** e **QR-Code de verificação**
- Painel admin em URL secreta com **CRUD completo** dos alunos e uploads

Feito para **6 alunos** — arquitetura simples e leve.

---

## Sumário

- [Stack](#stack)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Rodando localmente](#rodando-localmente)
- [Endpoints da API](#endpoints-da-api)
- [Rotas do frontend](#rotas-do-frontend)
- [Painel administrativo](#painel-administrativo)
- [Testes automatizados](#testes-automatizados)
- [Deploy](#deploy)
- [Personalização rápida](#personalização-rápida)

---

## Stack

**Backend**
- Python 3.11 + FastAPI
- MongoDB (via `motor`, driver assíncrono)
- Emergent Object Storage (foto do aluno e PDF do diploma)

**Frontend**
- React 19 + React Router
- Tailwind CSS + Shadcn UI
- Fontes Cormorant Garamond + IBM Plex Sans
- `qrcode.react` para o QR-Code de verificação

---

## Estrutura de pastas

```
/app
├── backend/
│   ├── server.py              # FastAPI app + rotas + storage
│   ├── requirements.txt
│   ├── .env                   # MONGO_URL, DB_NAME, EMERGENT_LLM_KEY, ADMIN_SECRET
│   └── tests/
│       └── test_diploma_api.py
├── frontend/
│   ├── src/
│   │   ├── App.js             # Roteador principal
│   │   ├── pages/
│   │   │   ├── Home.jsx       # Busca pública (CPF ou código)
│   │   │   ├── DiplomaDetail.jsx  # Página do diploma
│   │   │   ├── Admin.jsx      # Painel admin (orquestrador)
│   │   │   └── NotFound.jsx
│   │   ├── components/
│   │   │   ├── Brand.jsx      # Topbar / Footer / logotipo
│   │   │   ├── QrSection.jsx  # QR-Code + download
│   │   │   └── admin/
│   │   │       ├── AdminLogin.jsx
│   │   │       ├── StudentDialog.jsx
│   │   │       └── StudentsTable.jsx
│   │   ├── lib/api.js         # axios + gerenciamento do X-Admin-Secret
│   │   ├── index.css          # Paleta + tipografia
│   │   └── components/ui/     # Shadcn (button, input, dialog, table, etc.)
│   ├── package.json
│   └── .env                   # REACT_APP_BACKEND_URL
├── memory/
│   ├── PRD.md                 # Requisitos e status
│   └── test_credentials.md    # Senha do painel admin
└── README.md
```

---

## Variáveis de ambiente

### `backend/.env`

```env
MONGO_URL="mongodb://localhost:27017"
DB_NAME="diploma_cvcv"
CORS_ORIGINS="*"
EMERGENT_LLM_KEY="sk-emergent-xxxxx"
ADMIN_SECRET="troque-esta-senha-forte"
```

| Variável            | Obrigatória | Descrição                                                                                                     |
| ------------------- | ----------- | ------------------------------------------------------------------------------------------------------------- |
| `MONGO_URL`         | ✅          | String de conexão do MongoDB local (ou Atlas).                                                                |
| `DB_NAME`           | ✅          | Nome do banco de dados.                                                                                       |
| `CORS_ORIGINS`      | ✅          | Origens permitidas (`*` em dev; em produção informe o domínio do site, separado por vírgula).                 |
| `EMERGENT_LLM_KEY`  | ✅          | Chave da Emergent para o Object Storage (upload de foto/PDF). Obtenha no perfil do Emergent.                  |
| `ADMIN_SECRET`      | ✅          | Senha do painel administrativo. **Troque para uma senha forte antes de ir a produção.**                       |

### `frontend/.env`

```env
REACT_APP_BACKEND_URL=http://localhost:8001
WDS_SOCKET_PORT=443
```

Em produção, aponte `REACT_APP_BACKEND_URL` para o domínio do backend (ex.: `https://api.seudominio.com.br`).

---

## Rodando localmente

### Pré-requisitos

- Python **3.11+**
- Node.js **20+** e **Yarn**
- MongoDB rodando localmente (`brew services start mongodb-community` no macOS ou `sudo systemctl start mongod` no Linux) OU um cluster MongoDB Atlas.

### 1) Backend

```bash
cd backend

# criar venv (opcional mas recomendado)
python -m venv .venv
source .venv/bin/activate     # no Windows: .venv\Scripts\activate

# instalar dependências
pip install -r requirements.txt

# se emergentintegrations não instalar pelo requirements, use:
pip install emergentintegrations --extra-index-url https://d33sy5i8bnduwe.cloudfront.net/simple/

# criar .env com as variáveis acima

# rodar servidor
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```

Sanity check:

```bash
curl http://localhost:8001/api/
# → {"message":"Diploma API online"}
```

### 2) Frontend

Em outro terminal:

```bash
cd frontend

# instalar dependências
yarn install

# criar .env com REACT_APP_BACKEND_URL=http://localhost:8001

# rodar em dev
yarn start
```

O site abre em `http://localhost:3000`.

---

## Endpoints da API

Todos prefixados com `/api`.

### Público

| Método | Rota                | Descrição                                                                          |
| ------ | ------------------- | ---------------------------------------------------------------------------------- |
| GET    | `/api/`             | Health check.                                                                       |
| GET    | `/api/search?query=`| Busca diploma por CPF (11 dígitos) ou número do diploma. Retorna dados públicos.    |
| GET    | `/api/files/{path}` | Serve foto ou PDF (restrito ao namespace do app; só serve se referenciado no banco).|

Resposta pública tem o **CPF mascarado** (`***.456.789-**`).

### Admin (requer header `X-Admin-Secret: <ADMIN_SECRET>`)

| Método | Rota                              | Descrição                                        |
| ------ | --------------------------------- | ------------------------------------------------ |
| GET    | `/api/admin/verify`               | Valida a senha (usado pelo painel).              |
| GET    | `/api/admin/students`             | Lista todos os alunos.                           |
| POST   | `/api/admin/students`             | Cria aluno (multipart form; foto e PDF opcional).|
| PUT    | `/api/admin/students/{id}`        | Atualiza aluno (multipart; foto/PDF opcional).   |
| DELETE | `/api/admin/students/{id}`        | Remove aluno.                                    |

Campos do aluno (form-data):

```
full_name          string   Nome completo
cpf                string   11 dígitos (aceita formatado)
rg                 string   Número do RG
course             string   Curso concluído
workload_hours     int      Carga horária total
completion_date    string   YYYY-MM-DD
issue_date         string   YYYY-MM-DD
diploma_number     string   Ex.: CVCV-2026-0001 (único)
photo              file     (opcional) JPG/PNG/WEBP
pdf                file     (opcional) PDF
```

**Duplicidade** de CPF ou número do diploma → HTTP **409**.
**CPF inválido** (≠ 11 dígitos) → HTTP **400**.

---

## Rotas do frontend

| Rota                    | Descrição                                       |
| ----------------------- | ----------------------------------------------- |
| `/`                     | Home pública com formulário de busca.           |
| `/diploma/:code`        | Página do diploma no estilo certificado + QR.   |
| `/painel-cvcv-2026`     | Painel administrativo (URL secreta).            |
| `*`                     | Página 404.                                     |

Para mudar a URL do painel, edite `/app/frontend/src/App.js` (a rota) e informe a nova URL para quem irá administrar.

---

## Painel administrativo

1. Acesse a **URL secreta** definida em `App.js` (padrão: `/painel-cvcv-2026`).
2. Digite a senha correspondente ao `ADMIN_SECRET` do backend.
3. A senha é armazenada apenas no `localStorage` do navegador (chave `cvcv_admin_secret`) e enviada no header `X-Admin-Secret` a cada requisição.
4. Botões:
   - **Novo aluno** → dialog de criação com upload de foto (JPG/PNG/WEBP) e PDF.
   - **Editar** (ícone lápis) → mesmo dialog em modo edição.
   - **Excluir** (ícone lixeira) → confirmação antes de remover.
   - **Ver página pública** (ícone `↗`) → abre `/diploma/{numero}` em nova aba.
   - **Ver PDF** (ícone documento) → abre o PDF salvo.

**⚠️ Antes de colocar em produção, troque o `ADMIN_SECRET`** para uma senha longa e imprevisível (ex.: `openssl rand -hex 24`).

---

## Testes automatizados

Suíte de regressão do backend em `backend/tests/test_diploma_api.py` (27 testes cobrindo auth, busca, CRUD, uploads, duplicidade, validação).

```bash
cd backend
pytest tests/test_diploma_api.py -n 0 -v
```

Os testes leem `ADMIN_SECRET` de `backend/.env` automaticamente. Nenhum segredo é hardcoded.

---

## Deploy

### Backend

- Recomendado: qualquer runtime que aceite ASGI (Uvicorn/Gunicorn + Uvicorn worker).
- Exemplos: **Railway**, **Render**, **Fly.io**, **Google Cloud Run**, **AWS Elastic Beanstalk**, **DigitalOcean App Platform**.
- Comando de start em produção:

  ```bash
  gunicorn server:app -k uvicorn.workers.UvicornWorker -w 2 -b 0.0.0.0:$PORT
  ```

- Configure as variáveis de ambiente no painel do provedor (não commite o `.env`).
- Certifique-se de que `CORS_ORIGINS` inclua o domínio do frontend.

### Frontend

```bash
cd frontend
yarn build
```

O build gerado em `frontend/build/` pode ser servido em:
- **Vercel** / **Netlify** (arraste a pasta ou conecte o repo).
- **Cloudflare Pages** / **GitHub Pages**.
- Ou por trás de um nginx/apache estático.

Antes do build, ajuste `REACT_APP_BACKEND_URL` no `.env` do frontend para o domínio do backend em produção.

### MongoDB

- Em produção, use **MongoDB Atlas** (tier free já resolve 6 alunos).
- Copie a connection string em `MONGO_URL` no backend.

---

## Personalização rápida

| Item                                       | Onde alterar                                                        |
| ------------------------------------------ | ------------------------------------------------------------------- |
| Nome da instituição                        | `frontend/src/components/Brand.jsx` → constante `INSTITUTION_NAME`. |
| URL secreta do painel                      | `frontend/src/App.js` → path `/painel-cvcv-2026`.                   |
| Cores (verde primário / dourado / fundo)   | `frontend/src/index.css` → variáveis CSS `--primary`, `--accent`, `--background`. |
| Fontes                                     | `frontend/src/index.css` (`@import ...`) e `tailwind.config.js`.    |
| Namespace do storage                       | `backend/server.py` → constante `APP_NAME`.                         |
| Formato do número do diploma no placeholder| `frontend/src/pages/Home.jsx` (input do código) e no dialog admin.  |

---

## Backup rápido dos dados

Como são apenas 6 alunos, um dump periódico é mais que suficiente:

```bash
# dump
mongodump --uri="$MONGO_URL" --db "$DB_NAME" --out ./backup-$(date +%F)

# restore
mongorestore --uri="$MONGO_URL" --db "$DB_NAME" ./backup-2026-01-30/$DB_NAME
```

Os arquivos (fotos e PDFs) ficam no Object Storage — mantenha o `EMERGENT_LLM_KEY` seguro.

---

## Créditos

Feito com Emergent · Design institucional (parchment + forest green + Cormorant Garamond) · Compatível com o modelo público de verificação de diplomas MEC.

© Centro Universitário Cidade Verde.
