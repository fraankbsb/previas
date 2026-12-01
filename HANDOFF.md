# HANDOFF — revezamento entre contas Claude

> Arquivo vivo, versionado no repo. Atualizado a CADA etapa concluída (checkpoint), não só no fim.
> Quem chega: leia isto inteiro + `git log -10 --oneline` antes de mexer em qualquer coisa.

## Status
- Última conta: B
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
- [x] Mourão Advocacia: opção 2 (`mourao2/`) com WhatsApp +55 61 9258-8450 em todos os botões
- [ ] Mourão Advocacia: aplicar a escolha e as respostas do cliente (OAB, serviços)  ← PRÓXIMA

## Próximo passo exato
Quando o Frank trouxer as respostas da Mourão Advocacia: trocar `OAB` (e o que mais vier) no topo do `build.py` da opção escolhida:
`fnkSites/Advogados/Mourao Advocacia/` (opção 1, link mourao-advocacia) ou `Mourao Advocacia 2/` (opção 2, link mourao2), ajustar textos em `src/index.html`, rodar `python build.py`,
e dar commit + push aqui em `previas`. A lista do que pedir está em `fnkSites/CLIENTES.md`, seção 4.

## Decisões tomadas (não reabrir)
- Prévia em GitHub Pages com noindex; domínio só depois da aprovação.
- Mourão: sem fotos de pacientes (crianças); só os primeiros nomes que o próprio escritório publicou.
- Mourão: duas opções para o cliente. Opção 1 = Direct do Instagram (não mexer, já enviada); opção 2 = WhatsApp em tudo.

## Armadilhas / o que já deu errado
- As pastas dos clientes (`fnkSites/<Ramo>/...`) e o `CLIENTES.md` NÃO estão no git; só a saída gerada fica aqui.
- O Instagram sem login não mostra o link da bio nem a API de perfil.

## Comandos úteis
- Gerar: `python build.py` dentro da pasta do cliente
- Ver no navegador: configuração do cliente em `fnkSites/.claude/launch.json` (ex.: "mourao-advocacia", porta 4325)

## Registro de turnos
| Data/hora | Conta | O que fez | Parou por |
|---|---|---|---|
| 2026-12-01 | B | Prévia da Mourão Advocacia | fim da tarefa |
| 2026-12-01 | B | Opção 2 da Mourão (mourao2) com WhatsApp | fim da tarefa |
| 2026-12-01 | B | mourao2: seção de medicamentos refeita (fotos dos remédios + WhatsApp) | fim da tarefa |
