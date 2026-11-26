# Plan Labeler — instruções para o Claude

Leia `docs/HANDOFF.md` primeiro. Conversa e documentação em português; código, nomes técnicos
e mensagens de commit (Conventional Commits) em inglês ou no estilo já usado no histórico.

## Git
- Trabalhe no branch `develop`; o `main` só é atualizado quando o dono pedir.
- Sem pull requests. Nunca commitar `.env`, `rclone.conf` ou outro segredo.

## Limites do projeto
- Este projeto só altera o próprio repositório e os próprios ambientes (as pastas e os stacks dele nos servidores).
- Não altera outros projetos nem o que é compartilhado: o proxy `edge` (`/opt/edge`), o backup do servidor, chaves SSH, DNS, firewall e configuração das VPS. Isso é feito pela sessão do `vps-infra` (`gustavopierre/vps-infra`). Quando precisar de algo fora do projeto, escreva o pedido para o Gustavo levar àquela sessão.
- Mudanças de deploy seguem `gustavopierre/vps-infra` `current/deployment-standard.md` e são feitas pela sessão do `vps-infra` (decisão de 2026-11-20).
- Decisões de infraestrutura (onde ficam dev, teste e produção, deploy, segurança, backup): leia `gustavopierre/vps-infra` `current/ADR_infra.md` (na VPS 2: `~/dev/vps-infra/current/ADR_infra.md`) antes de qualquer trabalho de deploy ou servidor. Ele vale mais que os documentos deste projeto: se algum disser outra coisa (por exemplo, teste na VPS 3), o documento daqui está desatualizado; avise o Gustavo.
- Para este projeto: desenvolvimento e teste na VPS 2, produção futura na VPS 5 (sistema PlanEnergy, ADR-011); a VPS 3 não é usada.
