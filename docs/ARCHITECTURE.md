# Arquitetura — proposta para discussão

**Status:** proposta. Os pontos marcados com **[DECIDIR]** precisam de confirmação do
dono do produto antes de o `GO_PROMPT.md` ser executado.

## 1. Visão geral

```
┌──────────────┐  HTTP/JSON   ┌──────────────────────────── FastAPI (Python) ──────────────────────────┐
│ index.html   │ ───────────► │ api.py ──► LabelingService ──► SourceRegistry ──► ArcGISSource × 3      │──► ArcGIS REST
│ app.js       │ ◄─────────── │                │                                                        │
│ style.css    │              │                ├──► Repository (sqlite3) ──► data/labels.sqlite3        │
│ (vanilla)    │              │                ├──► Translator (plugável) ─────────────────────────────│──► serviço de tradução
│              │              │                ├──► Decider slot 1 (gemini-decision-1) ───────────────│──► API Gemini
│              │              │                ├──► Decider slot 2 (typesafe/jev-1.14) ───────────────│──► OpenRouter
│              │              │                └──► Advisor / Dúvida (gemini-3.5-flash-lite) ─────────│──► API Gemini
└──────────────┘              └────────────────────────────────────────────────────────────────────────┘
```

Um processo só (`uvicorn`), que serve a API **e** os arquivos estáticos do frontend.
Executa localmente com `python -m planlabel` (ou `make run`).

## 2. Decisões e alternativas

### 2.1 Backend — **FastAPI + sqlite3 (stdlib)**
- FastAPI dá validação de entrada com Pydantic (a regra "rótulo completo" vira um
  `model_validator`), `TestClient` para testes de API e serve estáticos.
- `sqlite3` da stdlib em vez de ORM: são 1–2 tabelas; menos dependências e SQL explícito
  (as `CHECK`/`UNIQUE` constraints ficam visíveis no schema).
- Alternativa considerada: Flask (equivalente, mas sem validação nativa) e Django (pesado demais).

### 2.2 Frontend — **HTML + CSS + JavaScript puro (sem build)**
- Uma única tela, 3 arquivos estáticos, zero `npm`. Combina com "interface minimalista".
- Alternativas: HTMX (bom, mas adiciona um paradigma para pouco ganho) e React/Vue
  (exagero para uma tela). **[DECIDIR]** Se preferir HTMX + Jinja2, a API muda pouco.

### 2.3 Banco — **SQLite**
Suficiente: um usuário, escrita sequencial, alguns milhares de linhas. O arquivo é o
próprio dataset (`data/labels.sqlite3`). Modo WAL ligado. Concordo com a sua avaliação.

### 2.4 Como buscar "um dado de cada vez" sem repetir
O ArcGIS permite pedir **só os IDs** de uma camada (`returnIdsOnly=true`; testado no ABP:
27 310 IDs numa resposta). Estratégia:

1. Na primeira necessidade, cada fonte baixa e guarda **em memória** a lista de
   `OBJECTID`s (cache com TTL de 24 h).
2. Para servir um registro: usa **uma fonte por vez, alternando** (`abp → eplanning`; as camadas 0 e 1 do ePlanning contam como uma fonte),
   com uma só rotação no servidor para todos os usuários (decisão do dono, 2026-11-19);
   na fonte da vez sorteia um `OBJECTID` e busca **só esse** registro
   (`objectIds=<id>&outFields=...&returnGeometry=false`).
3. Valida (número e descrição não vazios) e checa no banco pela chave natural
   (`source`, `planning_authority`, `application_number`). Se já existir ou for inválido,
   marca o ID como "visto nesta execução" e repete (até 10 tentativas na fonte; depois passa à próxima).

Vantagens: uma requisição pequena por registro, aleatoriedade real, nada gravado antes
do rótulo. Alternativa rejeitada: paginar por offset (custa mais e enviesa para os
registros antigos).

### 2.5 O que acontece com o registro em exibição?
Fica **no servidor, em memória**, numa "sessão de rotulagem" identificada por um
`token` (UUID) devolvido ao frontend. O `POST /api/labels` envia o `token` + rótulo; o
servidor grava os dados **que ele mesmo buscou** — o cliente não consegue alterar número,
fonte ou descrição. Pendências não vão para o banco (RF-10).

### 2.6 Tradução — interface `Translator` plugável
| Opção | Custo | Qualidade | Observação |
|---|---|---|---|
| `deep-translator` (Google Translate não oficial) | grátis | boa | sem chave; pode sofrer limite de uso |
| DeepL API Free | grátis até 500 mil caracteres/mês | muito boa | precisa de chave |
| Claude API (`claude-haiku-5-5`) | baixo | muito boa, entende jargão de planning | precisa de chave |

Decisão do dono (2026-11-19): `deep-translator` (Google Translate não oficial, sem chave),
configurável por `PLANLABEL_TRANSLATOR`. Não usar `gemini-3.5-flash-lite` para traduzir: ele
dividiria a cota diária com o botão Dúvida.

**Achado da T06 (2026-11-19):** o Google Translate não oficial responde "too many requests"
a partir da VPS 2 (IP de datacenter). Por isso o padrão é `google,mymemory`: tenta o Google
e, se falhar, usa o MyMemory (grátis, sem chave, ~5 000 caracteres/dia anônimo; testado e
funcionando da VPS 2). Nenhum e-mail é enviado ao MyMemory. Traduções
são cacheadas em memória (LRU) e **não** são gravadas no dataset.

### 2.6.1 Dois modelos decisores (slots 1 e 2) e o conselheiro (Dúvida)
- **Papel:** só sugerir. Os modelos nunca gravam rótulo; a única porta de escrita em
  `labeled_application` continua sendo `POST /api/labels`, disparado pelo clique do usuário.
- **Slots:** slot 1 = `gemini-decision-1` (API Gemini), slot 2 = `typesafe/jev-1.14`
  (OpenRouter, versão fixa). Cada slot é um `Decider` escolhido por configuração
  (`PLANLABEL_MODEL{1,2}_PROVIDER`/`_ID`); trocar um modelo não muda o código, e o banco
  grava o nome do modelo de cada slot em `m1_model`/`m2_model`, sempre preenchidos.
- **Uma chamada, dois julgamentos:** cada modelo devolve, numa chamada, o percentual das 11
  subcategorias e depois o das 2 categorias (saída JSON estruturada, nessa ordem). A maior de
  cada uma é escolhida de forma independente. Se elas se contradizem, a tela avisa e o banco
  grava como veio: a contradição marca casos de fronteira e é informação útil para o
  dataset. Duas chamadas separadas dariam julgamentos mais independentes, mas gastariam o
  dobro da cota e da espera; foi descartado.
- **Fluxo assíncrono:** `GET /api/next` devolve a aplicação imediatamente; o frontend chama
  `POST /api/decide` para os dois slots em paralelo. A latência de um modelo não atrasa o
  outro nem a exibição. Escolha manual feita antes não é sobrescrita.
- **Lado do servidor:** as decisões ficam no pendente (junto do token) e são gravadas com o
  rótulo — o cliente não consegue forjá-las.
- **Chamadas:** REST via `httpx` (Gemini `generateContent`; OpenRouter `chat/completions` com
  `response_format: json_schema`), `temperature: 0`, timeout 10 s, sem retry, cache por hash
  da descrição. `httpx` em vez dos SDKs mantém o mock simples com `respx`.
- **Falha:** qualquer erro deixa o painel daquele modelo sem sugestão; nada bloqueia.
- **Conselheiro (Dúvida):** `gemini-3.5-flash-lite` com a mesma `GEMINI_API_KEY`, chamado só
  quando o usuário clica. Um limitador próprio (janela de 60 s em memória + contador diário
  no SQLite) aplica 15 req/min, 25 000 tokens/min e 1 000 req/dia; o botão fica desabilitado
  enquanto algum limite estiver atingido e volta sozinho. A opinião não é gravada.
- **Cotas:** tabela `model_usage` (dia, modelo, requisições, tokens) alimenta os contadores
  da tela; o dia segue o fuso do provedor (Pacífico para o Gemini, UTC para o OpenRouter).
- **Taxonomia:** definida pelo dono em 2026-11-19 (SPEC §1.1); é o guia humano e o prompt.

### 2.7 Esquema de dados — campos além dos pedidos
O pedido lista: número, fonte, descrição, categoria e subcategoria. Acrescentados:
- `planning_authority` — **necessário**: `ApplicationNumber` se repete entre conselhos.
- `source_object_id` — rastreabilidade até o registro original.
- `labeled_at` (UTC) — auditoria e divisão treino/validação por tempo.
- `application_url` — link da página pública da aplicação (pedido do dono em 2026-11-19).
- `m1_model`/`m1_decision` e `m2_model`/`m2_decision` — o nome do modelo de cada slot (sempre
  preenchido) e, num
  único campo de texto (JSON), a categoria e a subcategoria de maior percentual com os seus
  percentuais (decidido pelo dono em 2026-11-19). Permite medir a concordância de cada modelo com o
  humano, comparar os modelos e trocar modelos em versões futuras sem perder a referência.

### 2.8 Interpretação do "Cancelar"
Leitura adotada: Cancelar → diálogo **Encerrar | Próxima**. "Próxima" pula o registro
(sem gravar); "Encerrar" termina a sessão e mostra a tela final. Registros pulados podem
reaparecer numa execução futura (não são gravados, por RF-10) — confirmado pelo dono em 2026-11-19.

## 3. Estrutura de pastas

```
planlabel/
  __init__.py  __main__.py   # python -m planlabel
  config.py                  # Settings via env (PLANLABEL_*)
  models.py                  # Application, Label, Category, Subcategory, Decision — Pydantic
  sources/
    base.py                  # Protocol Source
    arcgis.py                # ArcGISSource (httpx) + mapeamento de campos
    registry.py              # rodízio entre fontes, fallback
  repository.py              # sqlite3: schema, exists(), save(), counts()
  translator.py              # Protocol Translator + implementações
  deciders/
    base.py                  # Protocol Decider, validação das distribuições
    prompt.py                # prompt gerado da taxonomia
    gemini.py                # GeminiDecider (slot 1)
    openrouter.py            # OpenRouterDecider (slot 2)
  advisor.py                 # Protocol Advisor, GeminiAdvisor, NoneAdvisor, limitador RPM/TPM/RPD
  usage.py                   # cotas: dia por fuso, janelas de 60 s
  service.py                 # LabelingService (regras de negócio)
  api.py                     # FastAPI app + rotas
  static/ index.html app.js style.css
tests/
  unit/ integration/ e2e/ fixtures/
data/                        # labels.sqlite3 (gitignored)
```

## 4. Dependências

Runtime: `fastapi`, `uvicorn`, `httpx`, `pydantic-settings`, `deep-translator`.
Dev: `pytest`, `pytest-cov`, `respx`, `playwright`, `ruff`.

## 5. Deploy — padrão do `vps-infra`

Decisões de infraestrutura no repositório `gustavopierre/vps-infra`:
`current/ADR_infra.md` (vale mais que este documento) e, para o passo a passo,
`current/deployment-standard.md`. Refeito em 2026-11-26 (antes: teste na VPS 3 com
oauth2-proxy).

| Ambiente | Branch | Servidor | Pasta | Domínio | Acesso |
|---|---|---|---|---|---|
| Desenvolvimento | cópia de trabalho | VPS 2 (Development) | `~/dev/planlabel` | túnel SSH (ou `planlabel-dev`, se criado) | sem porta aberta |
| Teste | `develop` | VPS 2 (Development) | `/opt/planlabel-test/` | `planlabel-test.bundoran.tech` | basic auth no Caddy `edge` |
| Produção (futura) | `main` | VPS 5 (PlanEnergy Production) | `/opt/planlabel-prod/` | `planlabel.bundoran.tech` | a decidir no `vps-infra` antes de publicar |

- **Plan Labeler é sistema PlanEnergy** (ADR-011): produção na VPS 5, backups na conta Google
  da empresa.
- **Compose em `deploy/`:** `docker-compose.yml` (serviços `app` e `backup`, sem proxy, sem
  portas publicadas, sem `container_name`, log rotation, limites, healthcheck em `/healthz`) e
  um override por ambiente (`docker-compose.dev.yml`, `.test.yml`, `.prod.yml`) que dá o nome
  do projeto (`planlabel-<env>`), põe o `app` na rede externa `edge` com o apelido
  `planlabel-<env>-app` e fixa remoto e retenção do backup. `COMPOSE_FILE` no `deploy/.env`
  escolhe o override.
- **Sem Caddy próprio:** o Caddy `edge` do servidor tem um bloco por site, versionado em
  `vps-infra/vps-<n>/edge/Caddyfile`; mudanças nele são da sessão do `vps-infra`.
- **Acesso ao teste:** basic auth do Caddy (`/opt/edge/auth/planlabel-test.caddy`), com
  `X-Robots-Tag: noindex`. O app não tem login próprio e grava o dataset, então nunca fica
  aberto. **[DECIDIR]** Gravar `labeled_by` se houver mais de um rotulador (um usuário de basic
  auth por pessoa, lido do header `Authorization` ou repassado pelo Caddy).
- **Segredos:** `/opt/planlabel-<env>/.env` (modo 600, link em `deploy/.env`) com
  `GEMINI_API_KEY`, `OPENROUTER_API_KEY` e `PLANLABEL_*`; credencial do Drive em
  `/opt/planlabel-<env>/rclone/`. Nunca no git.
- **Código no servidor:** clone em `/opt/planlabel-<env>/src` (repositório público, HTTPS).
- **Dados:** SQLite no volume de nome fixo `planlabel-<env>_data`. Enquanto não há produção, o
  teste guarda o dataset real de rótulos. Backup diário às 02:00 (Dublin) pelo serviço
  `backup` → `gdrive:planlabel-<env>-backups`, retenção de 60 dias. Detalhes em SPEC §9 e no
  [runbook backup-sqlite](runbooks/backup-sqlite.md).
- **Passo a passo:** [runbook deploy-test-vps2](runbooks/deploy-test-vps2.md).
- **Vantagem:** a VPS não tem o bloqueio de rede do container de desenvolvimento; a T00
  (esquemas ePlanning e IDs dos modelos) pode ser conferida a partir dela.

