# A confirmação da apresentação, e o rodízio que move a dona debaixo dela

4 de dezembro de 2026 — a sessão em que os botões "A cliente confirmou? Sim /
Não" finalmente passaram a escrever, e em que apareceu um defeito que torna
esses botões inúteis justamente nas candidaturas que vêm do link geral.

Continua o `2026-12-03-o-agendamento-ganha-calendario-e-video.md`. A numeração
das pendências (§6, §7, §8, §10) é mantida; as **novas entram em §12**.

---

## LEIA ISTO PRIMEIRO

**Em que pé está.** Tudo desta sessão e da anterior está **commitado e
provado na tela**: o vídeo, o WhatsApp, o calendário público, o card azul, a
confirmação da apresentação, e as duas correções do rodízio e da permissão na
ficha.

**O que te morde primeiro.** A §10.2: o deploy acumula **oito migrações**, duas
delas com backfill, e nenhuma está em produção. Nada mais nesta lista é
vermelho.

**Para subir e provar qualquer coisa:**

```bash
npm run dev                      # localhost:3000
# login que funciona para atacado: vendas2@buildflow.com / 123456
# (Valdir Atacado — as vendedoras reais NÃO usam a senha do seed)
```

**O portão inteiro** (a regra é rodar tudo, não um recorte):

```bash
npm run check          # 60 checagens
npx tsc --noEmit       # limpo
npx eslint .           # 68 problemas, TODOS pré-existentes
npm run build          # exige o dev server parado (EPERM no engine do Prisma)
```

---

## 1. O que foi feito nesta sessão

A §10.1 do documento anterior: a coluna `WholesaleLead.presentationConfirmed`
existia desde 02/12, o painel da Análise de Clientes **lia** ela (o KPI
"Confirmadas" e a marca ✓ na coluna "Agendou") e **nada escrevia**. O número
ficava em zero para sempre.

Três arquivos, nenhuma migração:

| Arquivo | O quê |
|---|---|
| `src/lib/actions/wholesale-leads.ts` | `setPresentationConfirmed` |
| `src/app/(dashboard)/vendas/tarefas/page.tsx` | passa `leadId` e `confirmada` para a ficha |
| `src/app/(dashboard)/vendas/tarefas/tarefa-client.tsx` | os dois botões, em `BlocoDaLojista` |

**Onde os botões ficam e por quê:** logo abaixo do botão "Falar no WhatsApp",
porque a resposta é o desfecho da ligação que aquele botão abre. Não fecham a
ficha — a vendedora ainda precisa do vídeo que está logo abaixo.

**`null` não é "não vem".** Enquanto ninguém perguntou, os dois botões saem sem
marca. É o que separa a candidatura antiga, anterior à existência da pergunta,
daquela em que a lojista disse que não. Mesma razão de `wantsPresentation` ser
anulável.

**Três guardas na action**, nesta ordem:

1. `canUseWholesaleTool` — a ferramenta é de Vendas/Atacado e da Gestão.
2. `typeof input.confirmed !== "boolean"` — o limite de confiança. O que chega é
   o que o navegador mandou, e `"false"` (texto) é verdadeiro em JavaScript:
   sem isto, um clique em "Não" podia gravar "confirmada".
3. `canDecideLead(actor, lead)` — quem pode decidir a candidatura pode dizer se
   a apresentação dela se confirmou. **É aqui que a §12.1 morde.**

E a recusa quando `presentationAt` é nulo: sem apresentação marcada não há o que
confirmar, e `rotuloDeAgendamento` só mostra a marca quando há data — o KPI
contaria uma confirmação que a analista não vê em lugar nenhum.

**Não grava evento no diário**, ao contrário de `decideLead` e
`setLeadPurchase`. O CHECK `evento_e_status_ou_compra` aceita só par de status
OU par de compra; um terceiro tipo exigiria migração de coluna e de CHECK, e
ninguém pediu diário desta resposta.

---

## 2. O defeito: o rodízio anda, a apresentação fica

Isto apareceu porque três leads de teste trocaram de dona sozinhos entre dois
comandos meus, e eu fui atrás do porquê em vez de deixar passar.

**`reconciliarRodizio`**, em `src/lib/wholesale-queries.ts`, roda **a cada
leitura** da fila de candidaturas (`listLeadsFor`). Ela recalcula a dona de toda
candidatura que tenha `rodizioIndice` (veio do link geral) e ainda não tenha
`decidedAt`, andando **uma vendedora por dia** desde a chegada, e grava o
`sellerId` novo.

Isso é deliberado e está bem explicado no código: a dona é derivada, o banco é
cópia, e a reconciliação na leitura garante que a fila nunca mostre uma dona
vencida. **O problema é o que ninguém ligou ao marcar uma apresentação:**

> O card da apresentação nasce em `DailyTask.userId` = a vendedora sorteada
> **naquele instante**. O lead continua girando no rodízio. No dia seguinte a
> dona do lead é outra, e o card continua na agenda da primeira.

As consequências, em ordem de gravidade:

1. **A vendedora que tem a apresentação na agenda não consegue confirmá-la.**
   `canDecideLead` compara com o `sellerId` do lead, que já mudou. Ela clica
   Sim e lê "Você não tem permissão para acessar a Análise de Clientes.".
2. **Ela também não vê a candidatura** na Análise de Clientes — ela saiu da fila
   dela.
3. A nova dona do lead, por sua vez, **não tem o compromisso na agenda** e não
   sabe que ele existe.

**Visto nos dados agora:** o card `Apresentação 20/11/2026 14:30 — Ana Souza
Teste` está na agenda da **Darliane** e o lead já pertence à **Larissa**.

**CONSERTADO** em `reconciliarRodizio`, nas duas consultas (a leitura e o
`updateMany`, porque entre uma e outra alguém pode marcar a apresentação):

```ts
where: { rodizioIndice: { not: null }, decidedAt: null, presentationAt: null },
```

Marcar apresentação é assumir a candidatura: a partir daí ela para de girar. É
o menor conserto que fecha os três sintomas de uma vez, e cabe na razão de ser
do rodízio — distribuir quem **ainda não tem dona de fato**.

**O que o conserto NÃO faz:** os leads que já se descolaram continuam
descolados — ele só impede novos. Ver §12.7.

---

## 3. O que foi provado, e como

**Portão:** `npm run check` → 60 checagens · `tsc --noEmit` → limpo ·
`next build` → compilou em 7,8s · `eslint` → os mesmos 68 pré-existentes
(medido com e sem as mudanças).

**Na tela**, logado como Valdir Atacado:

- Os dois botões aparecem **sem marca** quando `presentationConfirmed` é `null`.
- Clique em **Sim** → marca e grava `true`. Clique em **Não** → marca e grava
  `false`. Conferido no banco a cada clique.
- **O KPI "Confirmadas" saiu do zero**: foi para **2, de 6 apresentações**, e a
  coluna "Agendou" mostra a data com o ✓.

**A autorização, nos dois sentidos, com experimento controlado** — o mesmo card,
a mesma sessão, trocando só a dona do lead:

| Dona do lead | Clique | Resultado |
|---|---|---|
| Valdir (= dono do card) | Sim | grava `true`, botão marca |
| Arliane (≠ dono do card) | Não | **recusa**, botão não marca, banco não muda |

É este experimento que transformou "três gravações inexplicadas" no defeito da
§12.2 — e depois na causa raiz da §12.1.

**As duas correções, nos dois sentidos:**

| Cenário | Esperado | Visto |
|---|---|---|
| Lead COM apresentação, dona errada de propósito | não é corrigido | ficou com a dona errada |
| Lead SEM apresentação, dona errada de propósito | é corrigido | voltou para a dona do rodízio |
| Card do Valdir, lead da Darliane | texto, sem botões | "A cliente confirmou a apresentação. Quem responde é a dona da candidatura." |
| Card do Valdir, lead do Valdir | os dois botões | Sim marcado, Não disponível |

**O que NÃO foi provado:** a recusa por `presentationAt` nulo. O bloco só
aparece na ficha quando há apresentação marcada, então não há caminho de tela
para chegar nela; é guarda defensiva contra chamada direta da action.

---

## 4. Armadilhas operacionais

### 5.1 a 5.16 — continuam valendo

### 5.17 — NOVA: a dona de um lead de teste muda sozinha

É a §12.1 vista de baixo. Clonar um lead existente herda `rodizioIndice` e
`createdAt`, e aí **abrir a Análise de Clientes reatribui o lead**. Perdi uma
hora achando que tinha um furo de autorização.

**Para criar lead de teste estável:** passe `rodizioIndice: null` (candidatura
de vendedora, que nunca gira) ou `decidedAt` preenchido. E confira a dona
**depois** de abrir as telas, nunca só depois de criar.

### 5.18 — NOVA: matar todos os `node.exe` derruba outro projeto

Para rodar `npm run build` é preciso parar o dev server (§5.10/§5.16). Mas há
**outro projeto do dono rodando na mesma máquina** (`Documents\Samila\LastroSR-main`).
Listar os processos e parar **só os que têm `buildflow` na linha de comando**:

```powershell
Get-CimInstance Win32_Process -Filter "Name='node.exe'" |
  Select-Object ProcessId, CommandLine | Format-Table -AutoSize -Wrap
# depois Stop-Process -Id <ids do buildflow> -Force
```

### 5.19 — NOVA: `tsx` não aceita `await` no topo

`Top-level await is currently not supported with the "cjs" output format`. Nos
scripts de uma vez, usar `.then().finally()` ou uma `async function main()`.

---

## 5. Pendências

### Herdadas, com o estado de hoje

- **§10.1 — RESOLVIDA** nesta sessão (falta commitar, ver §12.3).
- **§8.2 (`AGENTS.md`) — RESOLVIDA** por decisão: entrou no commit.
- **§8.3 (68 problemas de lint) — MEDIDA**: os mesmos com e sem as mudanças.
  Continua sendo sessão própria.
- **§10.2 a §10.9 — todas continuam**, com uma mudança: a §10.6 (primeiro
  clique não abre a ficha) foi **observada de novo hoje**, de forma
  reprodutível. Continua sem investigação.

### ✅ 12.1 — RESOLVIDA: o rodízio descolava a dona do lead da dona da apresentação

A seção 2 inteira. `presentationAt: null` entrou nas duas consultas de
`reconciliarRodizio`. Provado na tela: lead COM apresentação e dona
deliberadamente errada **não** é corrigido; lead SEM apresentação e dona errada
**é** corrigido na mesma leitura. O rodízio continua funcionando para quem ele
existe para distribuir.

### ✅ 12.2 — RESOLVIDA: os botões apareciam para quem não podia usá-los

`contatoDoCard` passou a mandar `podeConfirmar`, calculado com o mesmo
`canDecideLead` da action — **sobre o lead, não sobre o dono do card**, porque
a Gestão abre card de qualquer vendedora e pode responder. Quando é falso, a
ficha troca os dois botões por uma linha de texto que **ainda diz o estado**
("A cliente confirmou a apresentação. Quem responde é a dona da candidatura."):
quem não pode responder ainda precisa saber se a apresentação está de pé.

O ator vem de `atorDeUsuario`, o helper da casa, relido do banco — `requireRole`
libera o papel e não o escopo de venda. Resolvido numa leitura só por tela, e
só quando há card de candidatura.

### ✅ 12.3 — RESOLVIDA: a confirmação está commitada

### 🟡 12.4 — Sem diário da resposta de confirmação

`decideLead` e `setLeadPurchase` gravam em `WholesaleLeadEvent`; esta não, porque
o CHECK `evento_e_status_ou_compra` só aceita dois tipos de par. Se a Gestão
precisar saber **quem** disse que a cliente confirmou, é migração de coluna e
de CHECK, mais a escrita na action.

### 🟡 12.5 — Não dá para voltar a "ninguém perguntou"

Respondida a pergunta, só se troca Sim por Não. Voltar para `null` não existe.
Deliberado (errou o botão, clica no outro), mas se alguém responder o card
errado, o estado "ninguém perguntou" se perde.

### 🟡 12.7 — Os leads que já se descolaram continuam descolados

O conserto da §12.1 impede novos descolamentos; não conserta o passado. Visto
nos dados locais: o card `Apresentação 20/11/2026 14:30 — Ana Souza Teste` está
na agenda da **Darliane** e o lead pertence à **Larissa**. Na prática a
vendedora vê o texto da §12.2 em vez dos botões — degrada bem, mas continua
errado.

Se importar, cabe uma migração curta alinhando `WholesaleLead.sellerId` ao
`DailyTask.userId` onde existe apresentação marcada. **Decisão do dono**, porque
muda de dona uma candidatura de verdade: vale o mesmo cuidado do backfill de
`leadId` — casar por mais de uma coluna, e olhar os dados reais antes.

### 🟢 12.8 — A regra do escudo não tem checagem

`presentationAt: null` é condição de consulta, não função pura, e as checagens
desta base são de função pura. A regra está provada na tela e escrita em
comentário, mas um refactor que apague a condição não quebra o portão.

### 🟢 12.6 — Dados de prova no banco local

Deixados de propósito para o dono clicar. Todos na conta **Valdir Atacado**, com
o celular dele como telefone:

| Dia | Card |
|---|---|
| 18/12 14:30 | `Apresentação — Prova do Dono` (confirmada = `true`) |
| 21/12 09:30 | `Apresentação — Segunda Lojista OKEY` |
| 22/12 09:30 | `Apresentação — Lojista do LOV CLUB` |

Mais um `WholesaleVideo` do Valdir/OKEY apontando para
`uploads/apresentacao/bcaac3ef-…mp4` (87 KB, gerado por ffmpeg), e o card da
`Juliana Prado Teste` (11/12, da Arliane) com o mesmo telefone. Nada disso está
commitado — `/uploads` está no `.gitignore` e o resto é banco.

---

## 6. Como continuar

1. **O deploy da §10.2** é o próximo passo de verdade: oito migrações
   acumuladas, com os dois cuidados escritos lá — o índice único parcial falha
   se produção já tiver duas apresentações da mesma vendedora no mesmo slot, e
   o backfill de `leadId` carrega CASCADE.
2. **Decidir a §12.7**, de preferência antes do deploy: se a produção tiver
   candidaturas já descoladas, a migração de alinhamento é mais fácil de fazer
   junto com as outras do que depois.
3. As §10.4 a §10.9 e a §12.8 são de meia hora cada.
4. Commit vai direto em `master`, sem branch e sem PR.

**Regras permanentes desta base**, para não ter de redescobrir: toda mudança de
tela passa pelo navegador antes de ser chamada de pronta; o portão inteiro, não
um recorte; e toda entrega fecha dizendo o que ficou pendente.
