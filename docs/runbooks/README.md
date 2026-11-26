# Runbooks

Procedimentos operacionais passo a passo, para serem seguidos por uma pessoa (ou por uma
sessão de IA) sem precisar ler o resto da documentação.

**Convenções**
- Um arquivo por procedimento, nome em `kebab-case` (`acao-alvo.md`).
- Estrutura: objetivo · pré-requisitos · valores a usar · passos numerados · checklist final · problemas comuns.
- Segredos nunca aparecem no runbook — só os nomes das variáveis e onde guardá-las.
- Quando o procedimento mudar, atualize o runbook no mesmo commit da mudança.

| Runbook | Quando usar | Quem executa |
|---|---|---|
| [setup-dev-vps2.md](setup-dev-vps2.md) | Preparar a VPS 2 (desenvolvimento): Python, GitHub, rede, `.env`, Claude Code, testes | Dono (SSH na VPS 2) |
| [deploy-test-vps2.md](deploy-test-vps2.md) | Subir/atualizar o app de teste em `planlabel-test.bundoran.tech` (VPS 2) e verificar D-01..D-06 | Sessão do `vps-infra`; DNS pelo dono |
| [backup-sqlite.md](backup-sqlite.md) | Ligar, testar e restaurar o backup diário do SQLite (teste na VPS 2 → Google Drive) | Sessão do `vps-infra`; credencial do Drive pelo dono |
