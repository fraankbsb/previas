# HANDOFF — revezamento entre contas Claude

> Arquivo vivo, versionado no repo. Atualizado a CADA etapa concluída (checkpoint), não só no fim.
> Quem chega: leia isto inteiro + `git log -10 --oneline` antes de mexer em qualquer coisa.

## Status
- Última conta: não informada (variável CLAUDE_CONTA vazia)
- Atualizado em: 2026-12-01
- Branch: main
- Estado: ETAPA-CONCLUÍDA

## Objetivo atual
Links de prévia (GitHub Pages) dos sites de clientes da fnkSocialMidia, para mandar pelo WhatsApp antes da aprovação.
Cada pasta aqui é GERADA pelo `build.py` do cliente em `fnkSites/<Ramo>/<Cliente>`. Não editar à mão.

## Plano
- [x] Karolina Carrijo (advogada da saúde)
- [x] Dra Layllah Aires (ortodontista)
- [x] Mourão Advocacia: prévia com destaque na nova área de assessoria para empresas
- [ ] Mourão Advocacia: aplicar as respostas do cliente (WhatsApp, OAB, serviços)  ← PRÓXIMA

## Próximo passo exato
Quando o Frank trouxer as respostas da Mourão Advocacia: trocar `CONTATO` e `OAB` no topo de
`fnkSites/Advogados/Mourao Advocacia/build.py`, ajustar textos em `src/index.html`, rodar `python build.py`,
e dar commit + push aqui em `previas`. A lista do que pedir está em `fnkSites/CLIENTES.md`, seção 4.

## Decisões tomadas (não reabrir)
- Prévia em GitHub Pages com noindex; domínio só depois da aprovação.
- Mourão: sem fotos de pacientes (crianças); só os primeiros nomes que o próprio escritório publicou.
- Mourão: sem WhatsApp por enquanto; botões abrem o Direct do Instagram (ig.me/m/mourao_adv).

## Armadilhas / o que já deu errado
- As pastas dos clientes (`fnkSites/<Ramo>/...`) e o `CLIENTES.md` NÃO estão no git; só a saída gerada fica aqui.
- O Instagram sem login não mostra o link da bio nem a API de perfil.

## Comandos úteis
- Gerar: `python build.py` dentro da pasta do cliente
- Ver no navegador: configuração do cliente em `fnkSites/.claude/launch.json` (ex.: "mourao-advocacia", porta 4325)

## Registro de turnos
| Data/hora | Conta | O que fez | Parou por |
|---|---|---|---|
| 2026-12-01 | ? | Prévia da Mourão Advocacia | fim da tarefa |
