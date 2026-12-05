# HANDOFF — revezamento entre contas Claude

> Arquivo vivo, versionado no repo. Atualizado a CADA etapa concluída (checkpoint), não só no fim.
> Quem chega: leia isto inteiro + `git log -10 --oneline` antes de mexer em qualquer coisa.

## Status
- Última conta: B
- Atualizado em: 2026-12-04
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
- [x] Mourão Advocacia: opção 3 (`mourao3/`) = modelo branco da cliente + Direito à Saúde
- [x] mourao3: diagnóstico de 1 minuto (empresa e paciente) e links conferidos
- [x] mourao3: topo virou "portal duplo" (empresas e medicamentos lado a lado, mesmo peso), atalho fixo e barra dupla no celular
- [x] mourao3: "escolha o seu caminho": o site abre só com as duas portas; ao escolher, aparece só o conteúdo daquele público
- [x] mourao2: WhatsApp com o 9 (5561992588450)
- [x] Mourão: cliente APROVOU (04/12/2026). Preço: R$ 499 + R$ 49,90/mês (hospedagem, manutenção e alterações)
- [x] mourao3: galeria "histórias" com as 8 artes dos pacientes (só no caminho de medicamentos) + balão de conversa após 20 s
- [ ] Mourão: domínio mouraoadv.adv.br no CPF dela (Frank registra; falta a data de nascimento dela) e publicar  ← PRÓXIMA

## Próximo passo exato
Mourão: o Frank está registrando **mouraoadv.adv.br** no Registro.br, no CPF da Dra. Priscila (falta a data de nascimento dela; NÃO pesquisar, ela manda).
Com o domínio registrado: `PREVIA: False` no `build.py`, publicar no VPS Linode (mesmo do Team Campos) com https, e tirar `mourao3/` daqui.
Outras mudanças: ajustar `fnkSites/Advogados/Mourao Advocacia 3/src/index.html` (e o topo do `build.py`), rodar `python build.py` e dar commit + push aqui em `previas`.
Na aprovação final: `PREVIA: False` no `build.py` (tira a faixa e o noindex) e publicar no domínio dela.

## Decisões tomadas (não reabrir)
- Prévia em GitHub Pages com noindex; domínio só depois da aprovação.
- Mourão: fotos dos pacientes LIBERADAS pela cliente em 04/12/2026 (antes era só nomes). Usar só as artes que o @mourao_adv já publicou, cada uma ligada ao post.
- Mourão: opção 3 segue a paleta branca que a cliente escolheu; a saúde nunca sai do site (pedido dela).
- mourao3: as duas áreas (empresas e medicamentos) têm SEMPRE o mesmo peso visual e aparecem juntas na primeira tela, no celular e no computador (pedido da cliente).
- Mourão: a cliente ESCOLHEU A OPÇÃO 3 (mourao3, pasta `Mourao Advocacia 3`) em 02/12/2026. Daqui em diante, só mexer nela.
- Mourão: opções 1 e 2 tiradas do ar (pastas `mourao-advocacia/` e `mourao2/` removidas daqui; voltam pelo histórico do git). Os fontes foram para `fnkSites/Advogados/_arquivo/`.
- Mourão: duas opções para o cliente. Opção 1 = Direct do Instagram (não mexer, já enviada); opção 2 = WhatsApp em tudo.

## Armadilhas / o que já deu errado
- As pastas dos clientes (`fnkSites/<Ramo>/...`) e o `CLIENTES.md` NÃO estão no git; só a saída gerada fica aqui.
- O Instagram sem login não mostra o link da bio nem a API de perfil.
- NÃO rodar o `build.py` das pastas em `Advogados/_arquivo/`: ele recria `previas/mourao-advocacia` ou `previas/mourao2` e põe a opção antiga no ar de novo.
- mourao3: cada seção tem `data-sec="emp"` ou `data-sec="pac"`; seção nova PRECISA desse atributo, senão some antes da escolha (main fica escondido até escolher). A ordem de cada lado é por CSS `order` (bloco ESCOLHA no fim do <style>). Links diretos: `#empresa` e `#paciente`. Sem JS tudo aparece.
- mourao3: balão de conversa abre 1x por sessão após 20 s, só se a pessoa ainda não clicou em nenhum link do WhatsApp. Para testar: `mostraBalao()` no console.
- mourao3: a barra do celular e o botão flutuante somem enquanto as portas do topo estão na tela (IntersectionObserver). Com o painel do navegador oculto o observer não atualiza: testar com rolagem real + screenshot.

## Comandos úteis
- Gerar: `python build.py` dentro da pasta do cliente
- Ver no navegador: configuração do cliente em `fnkSites/.claude/launch.json` (ex.: "mourao3", porta 4327)

## Registro de turnos
| Data/hora | Conta | O que fez | Parou por |
|---|---|---|---|
| 2026-12-01 | B | Prévia da Mourão Advocacia | fim da tarefa |
| 2026-12-01 | B | Opção 2 da Mourão (mourao2) com WhatsApp | fim da tarefa |
| 2026-12-01 | B | mourao2: seção de medicamentos refeita (fotos dos remédios + WhatsApp) | fim da tarefa |
| 2026-12-02 | B | Opção 3 da Mourão (mourao3): modelo da cliente + saúde | fim da tarefa |
| 2026-12-02 | B | mourao3: diagnóstico de 1 minuto + cartões ligados aos posts reais do @mouraoassessoriaadv | fim da tarefa |
| 2026-12-02 | B | mourao3: topo com 2 botões iguais (empresas / medicamentos), sem o link de 1 minuto | fim da tarefa |
| 2026-12-02 | B | mourao3: topo "portal duplo" com as duas áreas em destaque igual + atalho fixo + barra dupla | fim da tarefa |
| 2026-12-02 | B | mourao3: frase do topo falando como "nós" (sem citar a Dra. Priscila) | fim da tarefa |
| 2026-12-02 | B | mourao3: site abre só com as duas portas; a escolha mostra só o conteúdo de empresa ou de paciente | fim da tarefa |
| 2026-12-02 | B | mourao3: tirou "Brasília" do topo; rodapé com os 2 Instagrams (empresas e medicamentos) | fim da tarefa |
| 2026-12-02 | B | mourao2: WhatsApp corrigido para (61) 99258-8450 (estava sem o 9). Pendências da cliente e aprovação: AGUARDANDO | fim da tarefa |
| 2026-12-02 | B | Mourão: cliente escolheu a opção 3 (mourao3); opções 1 e 2 deixam de ser trabalhadas | fim da tarefa |
| 2026-12-02 | B | Mourão: opções 1 e 2 tiradas do ar e guardadas em Advogados/_arquivo; só a mourao3 continua | fim da tarefa |
| 2026-12-04 | B | Mourão aprovou; mourao3 ganhou galeria das histórias dos pacientes e balão de conversa | fim da tarefa |
