# O Acompanhamento vira quadro, e o acabamento cobra o que faltava

27 de novembro de 2026 — a sessão da especificação nova, da revisão de contexto
novo e do teste de celular que estava pendente desde 26/11

Este documento continua o `2026-11-26-o-cronograma-ganha-a-cara-do-connect.md`.
A numeração das pendências daquele documento (§6.1 a §6.21) é mantida aqui, e
as pendências NOVAS entram a partir de §7.

**Estado ao fim:** `tsc --noEmit` exit 0 · **56 checagens** (`npm run check`) ·
`npx next build` limpo, do zero, com o servidor parado · **16 commits em
`master`, push feito** (`06c3ee3..2cc060c`) · 24 arquivos, **+3054 −1052**,
9 arquivos novos, 1 apagado · conferido no navegador nos dois temas e a 390px.

**O que ainda NÃO está em produção:** agora são **TRÊS** migrações, não duas.
Ver §6.1.

---

## 1. O que foi feito

### 1.1 Comercial > Acompanhamento virou quadro Kanban

A especificação do dia, em cinco itens: Kanban pelos Status de Evolução; mesmo
design do quadro do Relatório Semanal, com os KPIs e **sem** as duas tabelas de
resumo; formulário num modal atrás de um botão; cronômetro por card; histórico
de movimentação como o do Fluxo de Pedidos.

**A decisão que encolheu o trabalho:** histórico e cronômetro parecem dois
assuntos e são o mesmo registro. Uma linha de `FollowUpMovement` diz "saiu de X
para Y, por Fulano, às 14:30" e, no mesmo lugar, "e ficou 1h20 em X"
(`elapsedMs`). Daí sai tudo, sem acumulador:

- tempo no status X = **soma** de `elapsedMs` das linhas cujo `fromStatus` é X
- duração total = soma de todas
- **"voltou a um status anterior e a contagem prossegue de onde parou"** —
  exigência literal da especificação — cai de graça: a volta gera uma linha
  nova e a soma daquele status cresce sozinha

O estado "contando agora" é um campo só: `FollowUp.timerStartedAt`, nulo =
parado. **Timestamp, não `"HH:MM"`** como `DailyTask.startTime`: um
acompanhamento atravessa semanas, e hora sem data dá tempo negativo na virada
do dia.

### 1.2 Os arquivos novos

| Arquivo | O que é |
|---|---|
| `src/lib/followup-kanban.ts` | a matemática PURA e os tipos de tela |
| `scripts/checks/followup-kanban.ts` | a 56ª checagem do portão |
| `.../acompanhamento/kanban-followups.tsx` | o quadro |
| `.../acompanhamento/followup-form-modal.tsx` | o formulário, agora em modal |
| `.../acompanhamento/followup-ficha-modal.tsx` | a ficha, com histórico e tempos |
| `src/components/shared/cronometro.tsx` | o cronômetro, saído de `followups-client` |
| `src/components/shared/kpi-numero.tsx` | o quadrinho de KPI, saído do Relatório |
| `prisma/migrations/20261127110922_followup_kanban/` | a migração |
| `docs/superpowers/plans/2026-11-27-acompanhamento-kanban.md` | o plano aprovado |

`followups-client.tsx` caiu de **983 para ~200 linhas** e virou só a montagem.
`kanban-summary.tsx` foi **apagado** (ver §1.5).

### 1.3 Decisões do dono tomadas nesta sessão

| Decisão | Resultado |
|---|---|
| Quem aciona o cronômetro | **Só a Gestão.** A aba continua `requireRoleAction(["GESTAO"])` |
| Paginação no quadro | **Fica.** Preço aceito em §7.1 |
| As duas tabelas de resumo do Relatório | **Removidas por completo** |
| Bordas nas informações da ficha | **Feitas** |

### 1.4 Duas coisas que eu decidi e você pode vetar

- **O botão alterna Iniciar/Pausar.** A especificação pede só "iniciar", e o
  contador pararia apenas ao mudar de status. Um cronômetro que não se desliga
  é armadilha: um clique por engano conta dias. A pausa é uma linha de
  movimentação de mesmo status, que a ficha mostra como "pausado em X".
- **O select de Status saiu do formulário.** Com o quadro sendo o dono do
  status, trocá-lo pelo formulário não passaria por `moverFollowUp` e não
  gravaria linha na trilha: o histórico nasceria com buracos. Registro novo
  nasce em "Não Iniciado". Mesma decisão tomada no Cronograma em 26/11.

### 1.5 O que foi apagado

| O quê | Por quê |
|---|---|
| `kanban-summary.tsx` | pedido do dono: as duas tabelas saíram do quadro |
| `byCategory` em `relatorio-semanal-math.ts` | sem a tabela, era um laço sobre cinco categorias em toda leitura para ninguém |
| 3 asserções de `byCategory` na checagem | guardavam o que não existe mais |
| a tabela de 6 colunas do Acompanhamento | as mesmas informações estão no cartão e na ficha |
| `BuscaColaborador`, `Texto`, `VAZIO`, `Bloco`, `PlanoDeAcao` de `followups-client` | mudaram para os arquivos dos modais |

---

## 2. Os defeitos encontrados — e quem os encontrou

Esta é a parte que mais importa para a próxima sessão: **o portão verde não
pegou nenhum destes.**

### 2.1 Achados escrevendo o código (3)

- **`updateFollowUp` reescrevia o status para "Não Iniciado" em toda edição**
  (via `dadosDoTipo`). Com o formulário deixando de enviar status, corrigir uma
  vírgula arrastaria o card para a primeira coluna, em silêncio.
- **Dois cliques quase simultâneos em Pausar gravariam o mesmo trecho duas
  vezes** — tempo dobrado numa trilha de auditoria. Guarda otimista
  (`updateMany` com o valor recém-lido no `where`).
- **O `Cronometro` quebrava a hidratação:** `Date.now()` no inicializador fazia
  o servidor mandar "14" e o cliente desenhar "15", e o React descartava a
  árvore a cada carregamento. Só apareceu quando o cronômetro entrou no CARTÃO,
  que é renderizado no servidor.

### 2.2 Achados SÓ no navegador (3)

- **Mover pela ficha não gravava nada.** `mover` chamava `onClose()` antes de
  esperar a action: fechar desmonta o componente e leva junto a `useTransition`
  que carrega a chamada. O pedido nunca chegava ao servidor e a tela não
  acusava nada.
- **Rolagem fantasma de 342px** nos dois quadros: a coluna rola por dentro, mas
  sem ser bloco de contenção os cartões recortados continuavam contando para a
  área rolável do DOCUMENTO. Uma classe `relative` resolve.
- **"2min em em andamento"** — a preposição colidia com o "Em" do rótulo em três
  dos cinco status.

### 2.3 Achados pela revisão de contexto novo (2)

Um subagente no modelo mais capaz revisou os 8 commits. Veredito: *ready to
merge, with fixes* — 2 importantes, 8 menores.

- **`elapsedMs` é `INTEGER`: 2.147.483.647 ms são 24 dias e 20 horas.** Iniciar
  não tem desligamento automático, então um cronômetro aceso antes de férias
  passa disso sozinho — e o preço não seria um número errado, seria um **cartão
  travado**: o banco recusaria a linha, a transação voltaria atrás, o cartão não
  sairia da coluna, e a pausa falharia pelo mesmo motivo. Agora corta no teto.
- **`updateFollowUpSchema` ainda aceitava `status`.** A correção de 2.1 dependia
  de o chamador se comportar. Agora o schema descarta o campo e o `tsc` recusa
  `d.status` na action: a invariante virou do tipo, não do costume.

### 2.4 Achados no teste de 390px (3)

- A gaveta do resumo **transbordava 126px**: a tabela "Categoria × status" tem
  `min-w-[480px]` e um item de grade não encolhe abaixo do conteúdo mínimo.
  `min-w-0` nas seções. (Depois a gaveta inteira foi removida — §1.5.)
- **Rótulo colado no seletor** nos filtros: `Label` é `<label>` INLINE, então o
  `space-y-1.5` do grupo não empilhava nada e os dois ficavam com ZERO de folga.
- O **"×" de fechar tinha 21×24px**. Passou a 44×44.

### 2.5 Achados varrendo os contêineres de rolagem (3)

- Os resultados da **busca de colaborador** só tinham `hover` — quem chega por
  teclado não via onde estava.
- O mesmo nos **menus suspensos de cliente e de motorista** (3 botões).
- O anel é `ring-inset` nos três casos: a linha ocupa a largura inteira de uma
  lista que rola, e um anel por fora seria recortado pelos quatro lados.

### 2.6 O defeito do ícone de calendário

`html { color-scheme: light dark }` dizia ao navegador "aceito os dois" e
deixava ele escolher pelo **sistema operacional** — mas o tema daqui é a classe
`.dark`, que o sistema não conhece. Medido: app no CLARO, Windows no ESCURO →
ícone branco dentro de campo claro. Agora é um esquema por tema, e todo controle
nativo acompanha o app (calendário, relógio, `<select>`, barra padrão,
preenchimento automático).

---

## 3. O que foi provado, e como

### 3.1 O portão
`tsc --noEmit` limpo · **56 checagens** · `npx next build` limpo, do zero, com
o servidor de desenvolvimento parado.

### 3.2 No navegador, nos dois temas
Quinzenal de status nulo aparecendo em "Não Iniciado"; 5º KPI trocando por aba;
Iniciar/Pausar; **F5 sem perder a contagem**; mover pausando e gravando o
trecho; **voltar a um status anterior SOMANDO** (Não Iniciado marcou 1min de
duas passagens, Em Andamento 2min); histórico com de→para, duração e quem
movimentou; teclado (seta move e o foco acompanha o cartão); "Novo registro"
nascendo em Não Iniciado; validação de campo.

### 3.3 Editar NÃO move o card — lido no banco
Status posto em `EM_ESPERA` direto no banco · texto trocado pela tela · banco
relido: **`EM_ESPERA` continua**. É o mesmo teste que a sessão de 26/11 fez no
Cronograma (§3.3 de lá), aqui no sentido inverso.

### 3.4 A paginação honesta, com dado de verdade
Com 8 registros inseridos, a coluna disse **"5 de 7"** e "0 de 1", enquanto os
KPIs diziam 8 — contando o filtro inteiro, não a página.

### 3.5 Largura de celular (a pendência §6.13, resolvida)
**Como:** este Chrome aceita e ignora o redimensionamento abaixo de ~657px.
O teste foi feito renderizando a página num **quadro de 390px dentro da própria
janela** (mesma origem, media queries respondendo ao tamanho do quadro). Os
modais e a vista Kanban do Relatório, que dependem de clique, foram capturados
da tela real e remontados na largura estreita.

Resultado: zero transbordos e zero rolagem horizontal em todas as telas; quadro
com as cinco colunas de 248px rolando de lado (de propósito); KPIs em duas
colunas; cartão de 232px; modais de 279px; as **três grades do formulário
colapsando para uma coluna**; os **sete blocos da ficha** em 279px; nenhum
`textarea` redimensionável.

### 3.6 Contraste medido
| | Tema claro | Tema escuro |
|---|---|---|
| Rótulo dentro da caixa da ficha | 6,35 : 1 | 7,18 : 1 |
| Texto dentro da caixa da ficha | 12,11 : 1 | 12,05 : 1 |
| Anel de foco das listas | 3,31 : 1 | 6,10 : 1 |

O anel precisa de 3:1 (WCAG, não-texto). 3,31 passa com folga pequena.

---

## 4. Os 16 commits

```
2c3729c  trilha de movimentacao e cronometro no banco
d119051  a conta do tempo por status, com checagem
8973521  mover o card e contar o tempo, com o relogio do servidor
dc64579  cronometro e quadrinho de KPI de uso comum
8534fe2  o Acompanhamento vira quadro Kanban
fccafa9  o formulario vira modal de Novo registro
23146ff  a ficha mostra historico de movimentacao e tempo por status
353c995  dois defeitos que so o navegador mostrou
43f81b1  os dois achados da revisao: teto do inteiro, status fora da edicao
6229039  as informacoes da ficha ganham moldura
a993c72  rolagem fantasma, gaveta esticada e hidratacao
573b585  tres defeitos vistos a 390px
3b86d10  fora as tabelas de resumo, e o anel de foco para de ser cortado
7c3a6bc  anel de foco na busca de colaborador
67d6964  anel de foco nos menus de cliente e motorista
2cc060c  o esquema de cores nativo segue o tema do app
```

---

## 5. Armadilhas operacionais

### 5.1 e 5.2 — continuam valendo
Construir e desenvolver ao mesmo tempo quebra a tela. **Aconteceu de novo nesta
sessão**: rodei `next build` e depois `npm run dev` sobre o mesmo `.next`, e o
clique em Iniciar não fazia nada — nenhum erro, nenhum aviso. A cura é a mesma:
parar o servidor, `rm -rf .next`, subir de novo.

### 5.3 — o `rm -rf .next` falha logo depois de matar o servidor
Repetir 2 ou 3 vezes. Continua valendo.

### 5.4 — NOVA: servidor órfão segurando a porta
Depois de matar o `dev` e apagar o `.next`, sobrou um processo na 3000 e o
servidor novo subiu na **3001**, calado. A tela em branco não era defeito do
app. **Sempre conferir a linha `Local:` do registro do dev.**

### 5.5 — NOVA: o redimensionamento de janela é aceito e ignorado
Confirmado. Funcionou uma vez (1568 → 657) e depois passou a reportar sucesso
sem mudar nada, chegando a deixar a janela num estado inconsistente
(`outerWidth: 160`, `innerWidth: 1920`). **Para testar celular, usar o quadro de
390px descrito em §3.5.** O app manda `X-Frame-Options: DENY`, então o quadro
precisa ser montado com o HTML buscado por `fetch` e os `<script>` removidos.

### 5.6 — NOVA: foco programático não acende `:focus-visible`
`.focus()` por script depois de um clique de mouse NÃO ativa `:focus-visible` —
é heurística de teclado. Para provar anel de foco, **Tab de verdade**.

### 5.7 — NOVA: comentário JSX dentro de ramo único
`{cond && (<div/>)}` e `) : (<div/>)` aceitam UM filho. Um `{/* */}` antes do
elemento quebra a compilação. Errei isso duas vezes; o `tsc` pegou nas duas.

---

## 6. Pendências herdadas de 26/11

### 🔴 6.1 — As migrações não existem na produção — AGORA SÃO TRÊS
```
20261125172750_cronograma_conteudo
20261125180329_ia_settings
20261127110922_followup_kanban   ← nova desta sessão
```
**Resolver:** `npx prisma migrate deploy` no servidor, **ANTES** do deploy do
código.

### 🔴 6.2 — `GEMINI_API_KEY` não configurada
Sem mudança. *Environment* do serviço no EasyPanel (produção) e `.env` da raiz +
reiniciar o servidor (local). **Não mexer no Dockerfile.**

### 🔴 6.3 — `/vendas/cronograma` dá 404
Sem mudança. Duas linhas de `redirects()` no `next.config.mjs`. ~10 min.

### 🟡 6.4 e 6.5 — status e bolinha do Cronograma
**Sem mudança.** Continua: toda atividade criada no Flow fica em "Ideia" para
sempre. A recomendação continua sendo a opção B (esconder o selo).
*Observação: o Acompanhamento resolveu o problema equivalente com um quadro;
se o Cronograma seguir o mesmo caminho, a opção C fica mais barata do que era.*

### 🟡 6.6 — O Relatório Semanal segue só da GESTÃO
Sem mudança. ~1h.

### 🟡 6.7 — A instrução de IA é uma só, para todas as marcas
Sem mudança. Recomendação: esperar.

### 🟡 6.8 — A barra do funil está acima da grade
Sem mudança. Mover é 1 linha.

### 🟢 6.9, 6.10, 6.11 — paleta, nomes das etapas, três campos do Connect
Sem mudança. Recomendação: não mexer.

### 🟢 6.12 — O selo sólido para em 3,99:1
Sem mudança. Decisão do dono.

### ✅ 6.13 — Largura de celular — **RESOLVIDA**
Ver §3.5. Três defeitos achados e corrigidos.

### 🔵 6.14 — Nunca testado como VENDAS
**Sem mudança, e agora pesa mais:** o quadro do Acompanhamento é novo e a aba
é só da Gestão, mas `/marketing` digitado na barra manda cada papel para a
primeira ferramenta que ele vê. **Precisa de um login de teste.**

### 🔵 6.15 — A tarja "há mais no Connect" nunca apareceu
Sem mudança. Recomendação: não forçar.

### 🔵 6.16 — Navegação por teclado não percorrida
**Parcialmente resolvida.** No quadro do Acompanhamento: Tab chega ao cartão,
Enter abre a ficha, ← e → movem e o foco acompanha o cartão na coluna nova —
tudo conferido. O resto das telas continua sem percorrer.

### 🔵 6.17 — A recusa do servidor a uma edição forjada
**Sem mudança. Continua sendo o único teste de segurança que falta**, e agora
vale também para `moverFollowUp` e `alternarCronometro`. ~30 min.

### ⚪ 6.18, 6.19 — dois servidores, notas operacionais
Ver §5.4, que é pior do que o 6.18 original.

### ⚪ 6.20 — O projeto não tem lint configurado
Sem mudança. `npx @next/codemod@canary next-lint-to-eslint-cli .` ~30 min.

### ⚪ 6.21 — Os documentos de sessão fora do Git
**Sem mudança, e agora são QUATRO** (este incluído). Decisão do dono: versionar
na raiz, mover para `docs/` (já versionado) ou deixar fora.

---

## 7. Pendências NOVAS desta sessão

### 🟡 7.1 — A paginação de 5 num quadro de 5 colunas
Decisão sua, tomada com a recomendação contrária registrada. O preço: cinco
cards espalhados em cinco colunas fazem o quadro parecer vazio, e ele deixa de
responder "onde está o trabalho" numa olhada. Os rótulos "n de N" e os KPIs do
filtro inteiro impedem a tela de **mentir**, mas não devolvem essa leitura.
**Subir `POR_PAGINA` em `vendas/acompanhamento/page.tsx` é uma constante só.**

### 🟡 7.2 — O cartão é `role="button"` com um `<button>` real dentro
O cronômetro. O ARIA manda tratar filhos de `role=button` como apresentacionais,
e a tecnologia assistiva pode achatar o botão. **O teclado funciona** (Tab chega
nos dois), conferido na tela. Consertar é mudar o modelo de foco do cartão
(quem abre a ficha pelo teclado?) e pede outra passada de navegador.

### 🟡 7.3 — O botão do cronômetro tem 28px de altura
Abaixo dos 44px recomendados para o dedo. Não mexi porque alterá-lo muda o
cartão em todas as larguras.

### 🟢 7.4 — Com "Situação: Em aberto", mover para Entregue some com o cartão
Sem aviso. Uma pessoa pode achar que apagou o registro. Uma dica de uma linha,
ou limpar o filtro no movimento que o esvazia, resolve.

### 🟢 7.5 — Quem perde a corrida de concorrência recebe sucesso calado
A guarda está certa (nada é gravado duas vezes), mas a chamada que perde
devolve `actionOk` e o cartão volta ao lugar sem mensagem. Devolver
`{ aplicado: false }` deixaria a tela dizer "o registro mudou, recarregue".

### 🟢 7.6 — Clique duplo em Iniciar pode gravar uma pausa de ~0ms
Uma linha "pausado em X · —" no histórico. Não reinicia contagem, não duplica
linha, não dobra tempo. Piso de 1s no ramo de pausa resolve.

### 🟢 7.7 — Formatos de duração misturados no cartão
"2h05" ao lado de "00:01:23", ligados por um "+". Cosmético.

### 🟢 7.8 — O cabeçalho da ficha fica denso a 390px
O nome quebra em duas linhas e a linha "Acompanhamento Quinzenal · data ·
Responsável: Fulano" ocupa quatro. Não está quebrado.

### 🟢 7.9 — "Nenhuma tarefa em em andamento" no quadro do Relatório
A mesma falha de português que corrigi no Acompanhamento existe lá. Deixada de
fora por estar fora do escopo do pedido.

### 🔵 7.10 — Arrastar com o MOUSE nunca foi testado
Nem soltar na própria coluna, nem soltar em outra. Os dois caminhos chamam o
mesmo `mover` que o teclado e o "Mover para" exercitaram, e a recusa do
mesmo-status está na checagem `decidirMovimento` — mas ninguém arrastou.

### 🔵 7.11 — Toque em aparelho de verdade
O quadro de 390px prova media queries e medidas. Não prova teclado virtual
cobrindo campo, nem rolagem com o dedo dentro de uma coluna que rola.

### 🔵 7.12 — A combinação "sistema claro" do conserto de §2.6
Testei com o Windows no escuro, que é o que revela o defeito. A combinação
inversa não consegui provar daqui. É o mesmo mecanismo invertido, e o esquema
agora está fixado pelo tema do app.

### ⚪ 7.13 — `select-roadmap-card` e `historico-client` NÃO têm defeito
Registrado para ninguém "consertar" de novo: eu os apontei por engano como
tendo o mesmo problema de anel cortado. A lista do roadmap só tem `<span>` e
`<strong>` (nada focável), e o botão do histórico fica dentro de um cartão com
`p-3`, 12px dentro da borda. **Ambos verificados, ambos corretos.**

---

## 8. Como continuar

### O caminho mais curto até produção
```
1º  decisões em aberto   6.4/6.5, 6.6, 6.8, 7.1        ~15 min do dono
2º  6.3                  redirect do link antigo        10 min
3º  6.17                 o teste de segurança           30 min
4º  6.14                 um login de teste de Vendas    seu
5º  6.20                 migrar o lint                  30 min
6º  6.1 + 6.2            TRÊS migrações e a chave       10 min do dono
7º  deploy
```
**Os passos 6 e 7 são os últimos de propósito**: tudo antes gera commit, e o
deploy acontece uma vez só, com as migrações já aplicadas.

### O que ler antes de mexer no Acompanhamento
- `src/lib/followup-kanban.ts` — a matemática e o PORQUÊ de cada escolha
- `scripts/checks/followup-kanban.ts` — o que não pode quebrar, em asserções
- `prisma/schema.prisma`, modelo `FollowUpMovement` — o comentário explica por
  que uma tabela só serve ao histórico e à medição
- `docs/superpowers/plans/2026-11-27-acompanhamento-kanban.md` — o plano
  aprovado, com as decisões e os riscos aceitos

### A regra que mais rendeu nesta sessão
**Seis dos onze defeitos só apareceram no navegador ou na revisão de contexto
novo.** O portão (tsc + 56 checagens + build) estava verde com todos eles no
lugar — inclusive com um em que mover o card não gravava nada. Portão verde não
prova tela.
