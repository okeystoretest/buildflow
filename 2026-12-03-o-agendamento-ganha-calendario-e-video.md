# O agendamento ganha calendário, e a apresentação ganha vídeo

3 de dezembro de 2026 — a sessão em que a lojista passou a escolher o horário
num calendário em vez de digitar, o card de apresentação ficou azul, e a
vendedora passou a ter o vídeo da coleção e o botão do WhatsApp dentro da
própria ficha.

Este documento continua o `2026-12-02-auditoria-de-seguranca-e-as-quatro-subidas.md`.
A numeração das pendências daqueles documentos (§6, §7 e §8) é mantida, e as
pendências NOVAS entram a partir de **§10**.

**Estado ao fim:** `tsc --noEmit` exit 0 · **60 checagens** (`npm run check`) ·
`npm run build` compilou · `eslint` com os **mesmos 68 problemas de antes**,
medido dos dois lados · **1 commit em `master`, push feito**
(`2d96967..1f64225`) · 42 arquivos, **+4771 −76**, 19 arquivos novos ·
conferido no navegador em todos os estados, inclusive o da vendedora dona do
card.

**O que ainda NÃO está em produção:** agora são **oito** migrações acumuladas —
as três do §6.1, mais as cinco desta sessão. Ver §10.2; a ordem do deploy
importa.

---

## 1. O que foi feito

Quatro pedaços, nesta ordem. Eles se apoiam uns nos outros, e foi por isso que
saíram num commit só: `src/lib/agenda.ts` nasce no primeiro e é usado pelos
três seguintes, e as cinco migrações são sequenciais.

### 1.1 O calendário de disponibilidade no formulário público

Antes, a lojista digitava data e hora num `datetime-local` cru. Agora ela vê um
calendário de mês com os dias pintados e escolhe um horário oferecido.

**O expediente veio de você:** pronto para atender às 08:30, almoço às 11:30,
volta às 12:30, vai embora às 17:30. Traduzido em slots inteiros de uma hora
que cabem dentro disso, sem encostar no almoço nem passar da saída, dá **oito
por dia útil**: 08:30, 09:30 e 10:30 de manhã; 12:30 a 16:30 de tarde.

As cores: **verde** (livre), **amarelo** (dois ou menos livres), **vermelho**
(nenhum), **cinza** (fechado). Sábado e domingo são *fechados*, não cheios — a
diferença importa, porque vermelho num sábado diria "tentei e não consegui"
quando a verdade é que ninguém trabalha ali. O amarelo chega com **dois**
livres e não com um, para a lojista preferir outro dia *antes* de descobrir que
o único horário restante não serve para ela.

**A sugestão automática** é a regra que você pediu: o formulário já abre com o
primeiro horário livre escolhido, e continua deixando trocar.

**Onde a conta mora, e por quê.** `src/lib/disponibilidade.ts` é função pura —
nada de Prisma, nada de componente. Ela roda em **dois lugares que não podem
divergir**: o calendário onde a lojista escolhe e a validação do envio onde o
servidor decide. Divergindo, o dia sai verde na tela e o envio recusa — ou,
pior, o contrário, e o choque só aparece no dia da apresentação. O Prisma ficou
em `disponibilidade-db.ts`, separado, para a checagem alcançar a conta sem
precisar de banco.

**A agenda de quem?** Com `?r=<código>`, da vendedora que mandou o link. Sem
código, a **união** da equipe — e não a interseção. No link geral a dona só é
sorteada no envio (rodízio), então na hora da escolha ainda não existe agenda
de quem vai atender; interseção pintaria quase tudo de vermelho com seis
vendedoras. Quem cumpre a promessa é o envio, que passa a vez para a próxima
vendedora livre quando o rodízio cai numa ocupada.

### 1.2 As travas do envio

Calendário bonito não é validação. São três camadas, nesta ordem:

1. **`slotValido`** confere a *forma* (dia útil, horário na grade) sem ir ao
   banco. É o que fecha a porta dos fundos: antes disto, quem mandasse o POST
   direto marcava **domingo às 03:40** e a tarefa nascia assim na agenda da
   vendedora.
2. **`livresNoSlot`** confere a *ocupação*, que exige a consulta. Fecha a
   corrida curta: entre a lojista ver o calendário e enviar passam minutos, e
   outra pode ter levado o mesmo horário.
3. **O índice único parcial** `DailyTask_apresentacao_slot_key` fecha a corrida
   de dois envios no mesmo instante, que nenhuma consulta pega.

O índice é **parcial** (`WHERE "leadId" IS NOT NULL`) de propósito: a agenda da
equipe continua aceitando duas tarefas escritas à mão no mesmo minuto. Só
apresentação é exclusiva.

A recusa por horário ocupado acontece **antes** de o lead ser gravado, para uma
recusa nunca perder a candidatura.

### 1.3 O card azul e o botão "Hoje"

Apresentação agora se distingue de tarefa comum na Agenda de Tarefas: chip azul
e faixa de 4px à esquerda. O azul começou como borda de 1px e **não servia** —
no tema escuro era indistinguível da borda cinza, visto na tela. Virou faixa
grossa, aplicada *ao lado* de `border-border` e não no lugar dela. O `sr-only`
diz os dois rótulos ("A Fazer" e "Apresentação") para quem usa leitor de tela.

O botão **"Hoje"** saiu da Agenda a seu pedido. A volta para hoje é o próprio
link do menu, porque a tela sem `?data` já abre na data corrente. O motivo
ficou escrito no lugar onde o botão estava.

### 1.4 O vídeo e o WhatsApp

**Sua decisão:** um vídeo por **(vendedora, marca)**, reaproveitado em todas as
apresentações dela daquela marca — *"evitando o reenvio recorrente"*. Daí a
tabela `WholesaleVideo` com unique em `(userId, brand)`.

Na ficha da apresentação apareceu um bloco azul com três coisas: o botão
**"Falar no WhatsApp"** com o número da lojista, o **player** do vídeo, e o
link **"Baixar para anexar"** com o tamanho do arquivo. Para a vendedora dona
do card, mais o campo de envio.

**A mensagem do WhatsApp sai pronta**, montada no servidor:

> Oi, Juliana! Aqui é a Arliane Araujo Trajano, da OKEY. Nossa apresentação
> está marcada para 11/12/2026 às 14:00. Vou te mandar o vídeo com a nossa
> coleção. Qualquer coisa, é só me chamar por aqui.

Montada **no servidor** porque cita data e hora e precisa do fuso do negócio —
montada no cliente usaria o relógio do celular de quem está olhando a tela.

**`/api/uploads` passou a servir `Range`** (200/206/416, `Accept-Ranges`
sempre). Não é polimento: o Safari do iPhone não toca vídeo servido 200 com o
arquivo inteiro, e a vendedora confere o vídeo no celular.

---

## 2. Suas decisões nesta sessão

Ficam escritas porque são o que o código obedece:

| Decisão | Onde vive |
|---|---|
| Vídeo por vendedora **e marca**, não por lojista | `WholesaleVideo @@unique([userId, brand])` |
| WhatsApp **com a lojista**, texto já escrito | `mensagemDoWhatsApp` |
| Card azul para apresentação | `APRESENTACAO` em `src/lib/agenda.ts` |
| Vincular o card da Ana Souza à mão | migração `..._vinculo_retroativo` |
| Tirar o botão "Hoje" | `vendas/tarefas/page.tsx` |
| Seu celular como número de teste | só no banco local; **não** entra em arquivo nenhum, nem aqui |

---

## 3. Os três erros que custaram tempo

Ficam registrados porque cada um tem uma lição que vale para a próxima sessão.

### 3.1 O Next 16 corta todo corpo de requisição em 10 MB, em silêncio

Um vídeo de 51 MB gravava **10.485.760 bytes** e respondia `200 ok`. Pior: a
própria conferência de `Content-Length` via 10 MB e aprovava, então a trava não
tinha como disparar. O log do dev avisava —
`Request body exceeded 10MB … Only the first 10MB will be available unless
configured` — e eu só fui lê-lo depois de medir o arquivo no disco.

A chave é **`experimental.proxyClientMaxBodySize`**. O Next 16 a renomeou
junto com `middleware.ts` → `proxy.ts`, e a antiga só emite depreciação. **Uma
chave fora de `experimental` é ignorada em silêncio** — foi assim que minha
primeira tentativa de corrigir não mudou absolutamente nada e eu quase conclui
que o problema era outro.

**Lição:** quando um limite de tamanho não bate, medir o que chegou ao disco
antes de teorizar, e conferir a chave de config contra `node_modules`, não
contra a memória.

### 3.2 O backfill casou zero linhas, e o motivo é do Prisma

O **Prisma guarda `DateTime` como `timestamp` SEM fuso, contendo o instante
UTC.** Em SQL, um `x AT TIME ZONE 'America/Sao_Paulo'` sozinho *interpreta* o
valor como se já fosse local — exatamente o contrário do que se quer. Ele leu
14:00 como 17:00, e nada casou.

O certo é `(x AT TIME ZONE 'UTC') AT TIME ZONE 'America/Sao_Paulo'` para ler, e
a volta para gravar. Vale para **qualquer** migração futura que compare hora de
parede nesta base.

### 3.3 Um `git stash -u` desnecessário numa árvore com 42 arquivos não commitados

Para medir o lint "antes e depois" eu guardei a árvore inteira num stash. O
`pop` reclamou ao restaurar os não-versionados. Conferi arquivo por arquivo —
**tudo voltou**, e a diferença aparente era só CRLF (`core.autocrlf=true` faz
`git show` devolver LF e a árvore ter CRLF). Mas eu já tinha a resposta por um
caminho sem risco: `eslint -f json` filtrado por arquivo.

**Lição:** não existe motivo para mexer no stash com trabalho não commitado na
árvore. Se precisar medir os dois lados, commite antes.

---

## 4. O que foi provado, e como

### 4.1 O portão

`tsc --noEmit` exit 0 · `npm run check` com **60 checagens** (três arquivos
novos: `agenda`, `disponibilidade`, `apresentacao-video`) · `npm run build`
compilou em 1,9s.

O `eslint` aponta 68 problemas. **Medi com e sem as mudanças: são os mesmos
68.** Nenhum em arquivo tocado aqui. Resolve a dúvida que o §8.3 deixava.

### 4.2 Na tela — a parte que o portão não alcança

Todos os estados do bloco do vídeo, no navegador:

- **A Gestão vendo o card de outra vendedora:** botão do WhatsApp presente,
  player tocando o vídeo da **dona do card**, "Baixar para anexar", e
  **nenhum** campo de envio — com o texto *"O vídeo é definido pela vendedora
  dona do card."*
- **A própria dona vendo o card:** campo presente, com *"Enviar o vídeo (.mp4,
  .mov ou .webm, até 50 MB)"*.
- **Envio pelo campo real:** player apareceu, tamanho mostrado, e o rótulo
  virou **"Trocar o vídeo"**.
- **Reaproveitamento** — a promessa inteira: a **segunda** apresentação OKEY da
  mesma vendedora já abre **com** o vídeo, sem reenviar nada.
- **Separação por marca:** um card de LOV CLUB da mesma vendedora diz *"Você
  ainda não definiu o seu vídeo da Lov Club."*
- **O `wa.me` com o seu número**, decodificado e conferido palavra por palavra.

### 4.3 Pela rota, fora da tela

**Upload:** png → 415 · vazio → 400 · marca inválida → 400 · 50 MB + 1 → 413 ·
60 MB → 413 · **50 MB exatos → 200 gravando 52.428.800 bytes inteiros** · 20 MB
→ 200 com 20.971.520. A troca de vídeo deixa exatamente um arquivo e uma linha.

**Range:** arquivo inteiro (80.735 bytes) · `0-1023` → 1024 · `-500` → 500 ·
`1000-1999` → 1000 com `Content-Range` correto · 416 para faixa fora do arquivo
e para faixa malformada.

**Banco:** o índice parcial recusa duas apresentações no mesmo slot e **aceita**
duas tarefas à mão no mesmo minuto — as duas metades conferidas.

---

## 5. Armadilhas operacionais

### 5.1 a 5.12 — continuam valendo

### 5.13 — NOVA: o primeiro clique num card da Agenda não abre a ficha

Depois de carregar a página, o primeiro clique num card do calendário não abre
o modal; o segundo abre. Aconteceu de forma reprodutível em todas as tentativas
desta sessão. **Não investiguei** — pode ser hidratação do React ainda não
terminada, pode ser a automação do navegador clicando cedo demais. Fica como
suspeita, não como defeito confirmado. Ver §10.6.

### 5.14 — NOVA: o gerenciador de senhas do Chrome sobrescreve o login

Ao abrir `/login`, o navegador preenche `gestao@buildflow.com` e sobrescreve
o que foi digitado antes. Resolve-se digitando **depois** do carregamento e
clicando "Entrar" no mesmo lote de ações.

### 5.15 — NOVA: nem toda vendedora usa a senha do seed

`Arliane#BF`, `Darliane#BF`, `Larissa#BF`, `Maria#BF` e `r#BC` **não** usam
`123456`. Quem usa, e serve para provar qualquer coisa de atacado, é
**`vendas2@buildflow.com` (Valdir Atacado)**. Perder tempo tentando entrar como
as outras não leva a lugar nenhum — e senha de pessoa real não se adivinha nem
se reseta para fazer teste.

### 5.16 — NOVA: `npm run build` continua exigindo o dev server parado

O §5.10 já dizia. Confirmado de novo: `prisma generate` estoura `EPERM` em
`query_engine-windows.dll.node` enquanto o dev server segura o DLL. Parar os
processos `node`, buildar, subir de novo.

---

## 6, 7 e 8. Pendências herdadas

Mantidas. Duas mudaram de estado nesta sessão:

- **§8.2 (`AGENTS.md`) — RESOLVIDA por decisão.** O arquivo entrou no commit. É
  escrito pelo próprio `next dev`; deixá-lo de fora só recriava a mudança não
  commitada todo dia.
- **§8.3 (68 problemas de lint) — MEDIDA.** São exatamente os mesmos com e sem
  as mudanças desta sessão. Continua sendo trabalho de uma sessão própria, mas
  já não há dúvida sobre origem.

A **§6.1** ficou mais urgente — ver §10.2.

---

## 10. Pendências NOVAS desta sessão

### 🔴 10.1 — O KPI "Confirmadas" nunca vai sair de zero

A coluna `WholesaleLead.presentationConfirmed` **existe**, o painel da Análise
de Clientes **lê** ela e mostra o número "Confirmadas"… e **nada no sistema
inteiro escreve** nessa coluna. Conferido: a única citação fora de leitura é um
`select`. O número fica em zero para sempre.

Era a fase seguinte do plano e não foi começada: os botões **"A cliente
confirmou? Sim / Não"** na ficha da apresentação. Sua regra é clara — *"o
agendamento precisa ser confirmado para que o número no card seja
atualizado"* — e hoje o card promete um número que não pode subir.

**É a pendência mais importante desta lista.**

### 🔴 10.2 — O deploy acumula OITO migrações

As três do §6.1, mais as cinco desta sessão, nesta ordem obrigatória:

1. `20261202120000_wholesale_presentation_confirmed`
2. `20261202160000_tarefas_calendario` — **tem backfill**, preenche
   `scheduledOn` lendo título e `createdAt`
3. `20261203100000_apresentacao_slot_unico` — cria o índice único parcial
4. `20261203140000_apresentacao_vinculo_retroativo` — **tem backfill**, casa
   `leadId` por quatro colunas
5. `20261203170000_apresentacao_video`

**Dois cuidados.** A (3) cria índice **único**: se a base de produção já tiver
duas apresentações da mesma vendedora no mesmo slot, a migração **falha** —
vale conferir antes. E a (4) grava `leadId`, que carrega `ON DELETE CASCADE`:
um falso positivo **apaga** uma tarefa escrita à mão. Por isso ela casa por
título, vendedora, dia *e* hora. Rodou limpa no banco local, mas produção tem
dados que o local não tem.

### 🟡 10.3 — Dados de prova no banco local, para apagar

Criados para as provas e deixados de propósito, para você poder clicar:

| Onde | O quê |
|---|---|
| 18/12, 21/12 e 22/12 | três cards de apresentação do **Valdir Atacado**, com o seu número |
| 11/12 | o card da **Juliana Prado Teste** (da Arliane) ficou com o seu número |
| `uploads/apresentacao/` | um vídeo de teste gerado por ffmpeg, 87 KB |

Nada disso foi commitado (`/uploads` está no `.gitignore`, e o resto é banco).
Peça a limpeza quando terminar de olhar.

### 🟡 10.4 — O campo de envio nunca foi usado por uma vendedora de verdade

Provado só na conta de atacado do seed (§5.15). O caminho é o mesmo, mas quem
vai usar isso todo dia é a Arliane, e vale ela subir um vídeo de verdade antes
de considerar entregue.

### 🟡 10.5 — O `Range` nunca foi aberto num iPhone

Está implementado e testado por HTTP (206, 416, faixa aberta, faixa do fim),
mas a razão de ele existir é o Safari do iPhone, e nenhum iPhone abriu o vídeo.

### 🟡 10.6 — O primeiro clique no card não abre a ficha

A §5.13, do outro lado: pode ser defeito de verdade na tela, e aí a vendedora
clica e nada acontece. Precisa de dez minutos com o console aberto para saber
se é hidratação ou artefato da automação.

### 🟢 10.7 — O rodízio passando a vez nunca foi exercido na tela

A lógica existe e tem checagem: quando o rodízio cai numa vendedora ocupada, o
lead vai para a próxima livre. Nunca foi visto acontecer de ponta a ponta num
envio real pelo formulário.

### 🟢 10.8 — O calendário público nunca foi visto num celular

O teto de 2,5rem no círculo do dia foi medido no desktop, depois de eles
saírem com 90px. A largura de celular não foi conferida, e é onde a lojista
vai estar.

### 🟢 10.9 — Vídeo órfão no disco quando a vendedora é apagada

Apagar um `User` leva a linha de `WholesaleVideo` junto (cascade), mas **o
arquivo no disco fica**. Não é dado de lojista — é o vídeo da coleção da marca
— então não é questão de LGPD, só lixo acumulando. A troca de vídeo apaga o
anterior corretamente; é só o caso de apagar a pessoa que deixa rastro.

---

## 11. Como continuar

1. **A §10.1** é a próxima sessão: os botões "Sim / Não" e a escrita em
   `presentationConfirmed`. Sem ela o painel mostra um número que mente.
2. **Planejar o deploy da §10.2** com os dois cuidados escritos lá — conferir
   duplicidade de slot antes do índice único, e olhar o backfill de `leadId`
   contra os dados reais.
3. **Pedir a limpeza da §10.3** quando terminar de clicar nos cards de prova.
4. A §10.4, §10.5 e §10.6 são de meia hora cada, com navegador.
5. Para provar qualquer coisa de atacado na tela: banco local, `npm run dev`
   sobe em segundos, e o login que funciona é `vendas2@buildflow.com` /
   `123456` (§5.15).
