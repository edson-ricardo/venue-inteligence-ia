# Venue Intelligence · Mecanismo de IA (`ai_service`)

Microsserviço FastAPI **stateless** do ecossistema **Evento.ai**, responsável exclusivamente pelo processamento de inferência óptica, análise espacial por polígonos e predição de filas, operando de forma desacoplada do backend principal (`api-venue`).

---

## Responsabilidades e Endpoints Principais

O serviço expõe uma API REST interna protegida por chave compartilhada (`X-AI-Secret`):

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `GET` | `/ai/v1/health` | Checagem de saúde e disponibilidade do motor de IA. |
| `POST` | `/ai/v1/inferencia` | Cálculo de tempo de espera, densidade por $\text{m}^2$, semáforo de lotação e detecção de anomalias. |
| `POST` | `/ai/v1/yolo-scan` | Detecção óptica de pessoas por polígonos (fila vs. estande) utilizando **YOLOv8n** (ou modo de simulação óptica calibrada). |
| `POST` | `/ai/v1/predicoes/calcular` | Regressão linear para projeção de filas nos horizontes de **+5, +10 e +15 minutos**. |

---

## Estrutura do Projeto

```text
venue-intelligence-ia/
├── tests/                 # Suíte de testes unitários e de contrato (Pytest)
├── .env.example           # Modelo de variáveis de ambiente
├── config.py              # Leitura e validação de configurações do ambiente
├── contracts.py           # Contratos Pydantic de entrada e saída
├── inference.py           # Motor de cálculo de lotação, espera e anomalias
├── main.py                # Inicialização FastAPI, middlewares e rotas /ai/v1/*
├── prediction.py          # Algoritmo de regressão linear para projeção de gargalos
├── pyproject.toml         # Metadados do projeto e dependências (compatível com uv/pip)
├── render.yaml            # Blueprint de infraestrutura para deploy no Render
├── requirements.txt       # Dependências de produção
├── requirements-dev.txt   # Dependências de desenvolvimento e testes
├── uv.lock                # Lockfile de dependências reproduzíveis
└── vision.py              # Pipeline de visão computacional (YOLOv8n / simulação óptica)
```

---

## Pré-requisitos

* **Python:** 3.10 ou superior (recomendado 3.11+)
* **Gerenciador de Pacotes:** `pip` (ou `uv`, caso utilize o `uv.lock`)

---

## Instalação e Configuração Local

### 1. Clonar o repositório e criar o ambiente virtual

```bash
git clone [https://github.com/JonasGsilva1/venue-intelligence-ia.git](https://github.com/JonasGsilva1/venue-intelligence-ia.git)
cd venue-intelligence-ia
python -m venv .venv
```

Ative o ambiente virtual:
* **Windows (PowerShell):**
  ```powershell
  .\.venv\Scripts\Activate.ps1
  ```
* **Linux / macOS:**
  ```bash
  source .venv/bin/activate
  ```

### 2. Instalar as dependências

Via `pip` (padrão):
```bash
pip install -r requirements.txt
# Opcional: para rodar testes automatizados
pip install -r requirements-dev.txt
```

*(Alternativa via `uv`, se instalado)*:
```bash
uv sync
```

### 3. Configurar as variáveis de ambiente (`.env`)

Crie o arquivo `.env` na raiz do projeto a partir do modelo `.env.example`:

* **Windows (PowerShell):** `copy .env.example .env`
* **Linux / macOS:** `cp .env.example .env`

Variáveis disponíveis:

```env
PORT=8001
AI_ENGINE_SECRET=
AI_ENGINE_TIMEOUT_SEG=2.5
CORS_ORIGINS=*
PYTHONUNBUFFERED=1
```

* **`PORT`**: Porta de escuta do serviço (padrão local: `8001`).
* **`AI_ENGINE_SECRET`**: Chave secreta compartilhada com o Backend (`api-venue`) via cabeçalho `X-AI-Secret`. Se deixada vazia em desenvolvimento, a autenticação estrita é flexibilizada.
* **`AI_ENGINE_TIMEOUT_SEG`**: Orçamento máximo de tempo para execução da inferência (padrão: `2.5` segundos).
* **`CORS_ORIGINS`**: Origens autorizadas a consumir o serviço (`*` para desenvolvimento).
* **`PYTHONUNBUFFERED`**: Mantém os logs em tempo real sem bufferização (`1`).

---

## Execução Local

Inicie o servidor Uvicorn na porta `8001`:

```bash
uvicorn main:app --reload --port 8001
```

> *Nota:* Caso o repositório seja montado como subdiretório `ai_service` dentro de um workspace monorepo, utilize:
> ```bash
> uvicorn ai_service.main:app --reload --port 8001
> ```

A documentação interativa (Swagger UI) ficará acessível em: `http://localhost:8001/docs`.

---

## Testes Automatizados

Para validar os endpoints, contratos Pydantic e regras de inferência/predição:

```bash
pytest -v
```

---

## Deploy em Produção (Render)

O repositório já inclui o arquivo `render.yaml` configurado para deploy independente:

* **Build Command:** `pip install -r requirements.txt`
* **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
* **Variáveis de Ambiente no Painel:**
  * `AI_ENGINE_SECRET`: Configure com o **mesmo valor** cadastrado no Backend (`api-venue`) para autenticar e proteger as rotas `/ai/v1/*`.
  * `PYTHONUNBUFFERED`: `1`
