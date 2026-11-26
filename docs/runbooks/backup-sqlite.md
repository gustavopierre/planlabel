# Runbook — backup e restauração do SQLite (teste na VPS 2 → Google Drive)

**Objetivo:** ligar o backup diário do dataset (`labels.sqlite3`) para o Google Drive,
conferir que ele funciona e, quando preciso, restaurar uma cópia.

**Quem executa:** a sessão do `vps-infra` na VPS 2 (Development); o dono cria a credencial do
Drive no PC dele (Parte 1). Padrão: `vps-infra` `current/deployment-standard.md` §6 e
`current/ADR_infra.md` (ADR-008).

**Tempo estimado:** 10 minutos para ligar; 5 minutos para restaurar.

> O `rclone.conf` guarda o token do Google Drive: é um segredo. Nunca no git, no chat ou em print.

## Como funciona

- Serviço `backup` (`Dockerfile.backup`, código em `planlabel/backup.py`) no mesmo compose do
  app (`deploy/`), montando o mesmo volume de dados.
- Todo dia às **02:00 (Europe/Dublin)**: cópia consistente com a API de backup do SQLite
  (o app pode estar rodando), `PRAGMA integrity_check` na cópia, gzip, envio com `rclone`
  para **`gdrive:planlabel-test-backups`** e remoção das cópias com mais de **60 dias**
  (fixados em `deploy/docker-compose.test.yml`, nunca no `.env`).
- Se falhar, tenta de novo a cada 5 minutos dentro da mesma hora. O último sucesso fica em
  `/app/data/backup-last-ok`.
- **Conta Google:** a da empresa (`gustavo.pierre@planenergy.com`, escopo `drive.file`), com o
  cliente OAuth do rclone da empresa (Plan Labeler é sistema PlanEnergy, ADR-011).
- Enquanto não há produção, este backup protege o dataset real de rótulos: por isso 60 dias
  em vez dos 14 do padrão para teste (desvio registrado no `vps-infra`).

## Valores que você vai usar

| Item | Valor |
|---|---|
| Servidor | VPS 2 (Development), 187.7.23.46 |
| Compose | `/opt/planlabel-test/src/deploy`, serviço `backup` |
| Credencial do Drive | `/opt/planlabel-test/rclone/rclone.conf` (dono UID 10001, modo 600) |
| Destino | `gdrive:planlabel-test-backups` (pasta `planlabel-test-backups` no Drive da conta acima) |
| Horário / retenção | `BACKUP_HOUR=2` em `TZ=Europe/Dublin` / `BACKUP_RETENTION=60d` |
| Nome dos arquivos | `planlabel_AAAA-MM-DD_HHMM.sqlite3.gz` |

Os comandos abaixo rodam em:

```bash
cd /opt/planlabel-test/src/deploy
```

## Parte 1 — Credencial do Drive (uma vez, pelo dono)

1. No PC, com o client ID e o secret do cliente rclone da empresa (projeto Google Cloud da
   conta `gustavo.pierre@planenergy.com`, ver `vps-infra` plano 0.7), crie o arquivo:

   ```
   rclone config create gdrive drive scope=drive.file client_id=<id> client_secret=<secret> --config $env:USERPROFILE\planlabel-test-rclone.conf
   ```

   Autorize com a conta da empresa no navegador.

2. Envie para a VPS 2 e apague do PC:

   ```
   scp $env:USERPROFILE\planlabel-test-rclone.conf dev-vps:/tmp/planlabel-test-rclone.conf
   ```

3. Na VPS 2, coloque no lugar com posse do usuário do container (UID 10001):

   ```bash
   sudo install -d -m 700 -o 10001 -g 10001 /opt/planlabel-test/rclone && sudo install -m 600 -o 10001 -g 10001 /tmp/planlabel-test-rclone.conf /opt/planlabel-test/rclone/rclone.conf && rm /tmp/planlabel-test-rclone.conf && sudo ls -ln /opt/planlabel-test/rclone
   ```

   Esperado: uma linha `-rw------- 1 10001 10001 ... rclone.conf`.

## Parte 2 — Subir o container

4. Suba (ou reinicie) o serviço:

   ```bash
   docker compose up -d --build backup
   ```

5. Confira a mensagem de início:

   ```bash
   docker compose logs --tail 5 backup
   ```

   Esperado: `backup service up (db=/app/data/labels.sqlite3 remote=gdrive:planlabel-test-backups hour=2 retention=60d tz=Europe/Dublin)`.

## Parte 3 — Testar agora (B-12)

6. Rode um backup na hora:

   ```bash
   docker compose exec backup python /backup.py --now
   ```

   Esperado: `backup ok: planlabel_AAAA-MM-DD_HHMM.sqlite3.gz (N rótulos, ... bytes) enviado`.
   Se o app ainda não criou o banco: `backup skip` — abra o site uma vez e repita.

7. Liste o que está no Drive:

   ```bash
   docker compose exec backup rclone lsl gdrive:planlabel-test-backups
   ```

   A pasta também aparece no Google Drive da conta, pelo navegador.

## Restaurar uma cópia

O banco atual **não é apagado**: vai para `/app/data/pre-restore-AAAA-MM-DD_HHMM/`.

8. Escolha o arquivo (passo 7) e pare o app e o backup:

   ```bash
   docker compose stop app backup
   ```

9. Restaure (troque o nome do arquivo):

   ```bash
   docker compose run --rm backup python /backup.py --restore planlabel_AAAA-MM-DD_HHMM.sqlite3.gz
   ```

   Esperado: `restore ok: ... restaurado (N rótulos); anterior em /app/data/pre-restore-...`.
   Se der `restore error`, nada foi alterado.

10. Suba de novo e confira o total na tela:

   ```bash
   docker compose up -d
   ```

11. Quando tiver certeza de que está tudo certo, apague a pasta `pre-restore-*`:

    ```bash
    docker compose exec backup sh -c 'ls -d /app/data/pre-restore-*' && docker compose exec backup sh -c 'rm -r /app/data/pre-restore-AAAA-MM-DD_HHMM'
    ```

## Checklist final

- [ ] `/opt/planlabel-test/rclone/rclone.conf` existe, com dono 10001 e modo 600.
- [ ] `docker compose ps` mostra `backup` running.
- [ ] `--now` deu `backup ok` e o arquivo aparece em `rclone lsl`.
- [ ] No dia seguinte, `docker compose logs backup` mostra a linha `backup ok` das 02:0x.
- [ ] Registrado no `vps-infra` (ficha da VPS 2: destino, retenção, conta e data do teste de
      restauração).

## Problemas comuns

| Sintoma | Causa | Correção |
|---|---|---|
| `backup waiting: /config/rclone.conf não existe` | Parte 1 não feita ou feita em outra pasta | Refaça a Parte 1 e `docker compose restart backup` |
| `Permission denied` no `rclone.conf` | Dono não é o UID 10001 | Repita o passo 3 |
| `envio ao Google Drive falhou` + `invalid_grant` no log | Token revogado ou autorização expirada | O dono refaz a Parte 1 |
| `backup skip` todo dia | O app nunca criou o banco | Abra o site uma vez; o schema é criado na subida |
| Drive cheio | Cota da conta | Reduza `BACKUP_RETENTION` em `deploy/docker-compose.test.yml` (commit) ou libere espaço |
