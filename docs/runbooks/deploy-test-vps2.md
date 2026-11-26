# Runbook — subir e atualizar o teste na VPS 2 (`planlabel-test.bundoran.tech`)

**Objetivo:** pôr o Plan Labeler no ar no ambiente de teste, na VPS 2 (Development), atrás do
Caddy `edge` compartilhado com basic auth, e atualizá-lo quando o branch `develop` mudar.

**Base:** padrão de deploy do `vps-infra` (`gustavopierre/vps-infra`,
`current/deployment-standard.md`) e decisões em `current/ADR_infra.md` (ADR-003 teste na
VPS 2, ADR-006 edge com basic auth, ADR-011 Plan Labeler é sistema PlanEnergy).

**Quem executa:** a sessão do `vps-infra` na VPS 2 (deploy e Caddy são dela, ADR-010). O dono
faz só o DNS e a credencial do Drive.

**Tempo estimado:** 15 minutos na primeira vez; 2 minutos nas atualizações.

> Segredos nunca vão para o git, o chat ou prints. Só para `/opt/planlabel-test/.env`
> (`chmod 600`), `/opt/planlabel-test/rclone/` e `/opt/edge/auth/`.

## Pré-requisitos

- [ ] DNS `planlabel-test.bundoran.tech` → `187.7.23.46` (VPS 2), feito pelo dono na HostGator
      (o registro de 2026-11-18 apontava para a VPS 3).
- [ ] `GEMINI_API_KEY` e `OPENROUTER_API_KEY` do ambiente de teste.
- [ ] Credencial do Drive (conta da empresa): [runbook backup-sqlite](backup-sqlite.md),
      Parte 1. Pode vir depois; sem ela o serviço `backup` só fica em espera.

## Valores

| Item | Valor |
|---|---|
| Servidor | VPS 2 (Development), 187.7.23.46 |
| Pasta | `/opt/planlabel-test/` (modo 700): `src/` (clone do `develop`), `.env` (600), `rclone/` |
| Compose | `/opt/planlabel-test/src/deploy`, projeto `planlabel-test` (`docker-compose.yml` + `docker-compose.test.yml` via `COMPOSE_FILE`) |
| Serviços | `app` (apelido `planlabel-test-app` na rede `edge`) e `backup`; **nenhuma porta publicada** |
| Dados | volume `planlabel-test_data` (SQLite em `/app/data/labels.sqlite3`) |
| Acesso | basic auth do Caddy (`/opt/edge/auth/planlabel-test.caddy`, senha em `planlabel-test.password`) |

## Parte 1 — Pasta, código e `.env`

O repositório é público: o clone é por HTTPS, sem deploy key.

```bash
sudo install -d -m 700 -o gustavopierre -g gustavopierre /opt/planlabel-test
git clone --branch develop https://github.com/gustavopierre/planlabel.git /opt/planlabel-test/src
cp /opt/planlabel-test/src/deploy/.env.example /opt/planlabel-test/.env && chmod 600 /opt/planlabel-test/.env
ln -s /opt/planlabel-test/.env /opt/planlabel-test/src/deploy/.env
```

Edite `/opt/planlabel-test/.env`: confira `COMPOSE_FILE=docker-compose.yml:docker-compose.test.yml`
e preencha as chaves (sem aspas, sem espaços em volta do `=`).

## Parte 2 — Subir

```bash
cd /opt/planlabel-test/src/deploy && docker compose up -d --build && docker compose ps
```

Esperado: `app` healthy; `backup` running (em espera até existir a credencial).

## Parte 3 — Caddy `edge` (sessão do `vps-infra`)

1. Basic auth: gere a senha, guarde em `/opt/edge/auth/planlabel-test.password` (600) e o
   snippet `basic_auth { planlabel <hash> }` em `/opt/edge/auth/planlabel-test.caddy`
   (hash com `docker exec edge-caddy caddy hash-password`).
2. O bloco `planlabel-test.bundoran.tech` já está em `vps-infra/vps-2/edge/Caddyfile`: copie
   para `/opt/edge/Caddyfile` e recarregue:

   ```bash
   docker exec edge-caddy caddy reload --config /etc/caddy/Caddyfile
   ```

## Parte 4 — Verificar (TDD §3.9)

| ID | Comando | Esperado |
|---|---|---|
| D-01 | `curl -sI https://planlabel-test.bundoran.tech/` | `401` |
| D-02 | `curl -s -o /dev/null -w '%{http_code}' https://planlabel-test.bundoran.tech/api/next` | `401`, nenhum dado |
| D-03 | navegador com usuário e senha | app abre, `/api/next` traz aplicação real, rotular grava |
| D-04 | `curl -s -u planlabel:errada -o /dev/null -w '%{http_code}' https://planlabel-test.bundoran.tech/` | `401` |
| D-05 | `docker port planlabel-test-app-1` | nada (porta não publicada) |
| D-06 | `docker compose restart app`, depois o total na tela | mesmo total de antes |

Teste também o backup: [runbook backup-sqlite](backup-sqlite.md), Parte 3 (B-12).

## Atualizar (novo commit aprovado no `develop`)

Segue o `deployment-standard.md` §5: backup na hora primeiro, depois

```bash
cd /opt/planlabel-test/src && git pull --ff-only && cd deploy && docker compose up -d --build && docker compose ps
```

O volume `planlabel-test_data` é mantido; o schema é criado/conferido na subida. Rollback:
`git checkout <commit anterior>` e `docker compose up -d --build`.

## Logs

```bash
cd /opt/planlabel-test/src/deploy && docker compose logs -f --tail 100 app
```

## Checklist final

- [ ] `docker compose ps`: `app` healthy, `backup` running.
- [ ] Bloco no `/opt/edge/Caddyfile` igual ao de `vps-infra/vps-2/edge/Caddyfile`, recarregado.
- [ ] D-01..D-06 conferidos; B-12 conferido.
- [ ] Ficha da VPS 2 e plano de adoção atualizados no `vps-infra`.

## Problemas comuns

| Sintoma | Causa | Correção |
|---|---|---|
| Certificado não sai | DNS ainda aponta para a VPS 3 | Conferir `dig +short planlabel-test.bundoran.tech` = `187.7.23.46` |
| `502` com senha certa | `app` fora da rede `edge` ou sem o apelido | `docker compose config` deve mostrar `planlabel-test-app`; `docker compose up -d` |
| App não sobe | Falta variável obrigatória `PLANLABEL_*` no `.env` | Conferir com o `.env.example` |
