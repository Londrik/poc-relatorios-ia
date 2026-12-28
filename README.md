# Agentes de IA Corporativos com Guardrails & LGPD (`poc-relatorios-ia`)

Plataforma demonstrativa de geração automatizada de relatórios corporativos com **IA Generativa (Google Gemini)**, **sanitização determinística de dados sensíveis (LGPD)** e **proteção contra Prompt Injection (OWASP Top 10 LLM)**.

## Arquitetura do Pipeline

```mermaid
flowchart LR
    U[Usuário / Streamlit] --> S[Sanitizador LGPD & Guardrail]
    S -->|CPF/CNPJ mascarado| G[Gemini Guardrail + Fallback Regex]
    G -->|Prompt Injection detectado| B[Bloqueio + Auditoria]
    G -->|Entrada segura| D[Dispatcher de Intenções]
    D --> DB[(Mock DB / Serviços)]
    D --> PDF[Gerador de Relatórios PDF]
    PDF --> U
```

## Principais Recursos

- **Conformidade LGPD (OWASP LLM02):** mascaramento determinístico via Regex para CPF (`***.456.789-**`) e CNPJ antes do envio a componentes downstream.
- **Proteção contra Prompt Injection (OWASP LLM01):** detecção contextual com Google GenAI SDK e fallback local determinístico em caso de indisponibilidade ou limite de cota.
- **Orquestração segura (OWASP LLM06):** mapeamento estruturado de intenções com Pydantic v2 para evitar ações não autorizadas (*Excessive Agency*).
- **Emissão de relatórios PDF:** geração de documentos via `fpdf2` com download direto pela interface Streamlit.
- **API REST + UI:** backend em FastAPI (`/api/v1/sanitize`) e interface interativa em Streamlit (`streamlit_app.py`).

## Estrutura do Projeto

```text
app/
├── api/v1/          # Endpoints FastAPI (/api/v1/sanitize)
├── core/            # Sanitizador Regex, prompts e Gemini Guardrail
├── database/        # Base simulada (mock_db.json)
├── schemas/         # Contratos Pydantic v2
└── services/        # Orquestrador de chat, dispatcher e serviço de PDF
docs/
├── ARCHITECTURE_LGPD_GUARDRAIL.md
└── executive_pitch.md
tests/               # Suíte automatizada com pytest (mocks determinísticos)
```

## Como Executar

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

- **Interface Streamlit:**
  ```bash
  streamlit run streamlit_app.py
  ```
- **API FastAPI:**
  ```bash
  uvicorn app.main:app --reload
  ```
- **Testes automatizados:**
  ```bash
  pytest
  ```

## Documentação Adicional

- [Arquitetura do Sanitizador LGPD & Guardrail](docs/ARCHITECTURE_LGPD_GUARDRAIL.md)
- [Roteiro Executivo do Projeto](docs/executive_pitch.md)
