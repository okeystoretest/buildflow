# A auditoria de segurança, e as quatro subidas de versão

2 de dezembro de 2026 — a sessão da auditoria, do plano aprovado, e das quatro
subidas que saíram dele: Next 15.5.29, zod 4, locale pt-BR e Next 16.

Este documento continua o `2026-11-27-acompanhamento-kanban-e-os-acabamentos.md`.
A numeração das pendências daquele documento (§6.1 a §6.21 e §7.1 a §7.13) é
mantida, e as pendências NOVAS entram a partir de §8.

**Estado ao fim:** `tsc --noEmit` exit 0 · **57 checagens** (`npm run check`) ·
`npm run build` limpo em 6,3s · **7 commits em `master`, push feito**
(`2cc060c..2d96967`) · 36 arquivos, **+1759 −638**, 3 arquivos novos, 1
renomeado · conferido no navegador em cada subida · **`npm audit --omit=dev`:
de 3 alertas para ZERO**.

**Versões ao fim:** `next@16.5.0` · `react@18.3.1` · `zod@4.6.7` ·
`eslint@9.39.5`.

**O que ainda NÃO está em produção:** as três migrações do §6.1 continuam
pendentes, e agora há uma subida de framework empilhada em cima delas. Ver §8.1
— a ordem do deploy importa.

---

## 1. O que foi feito

A sessão começou numa auditoria de segurança (pedido: "analise o código e me
traga tudo o que precisa ser corrigido"), virou um plano aprovado, e o plano
foi executado. Depois vieram três pedidos de subida de versão, um de cada vez.

### 1.1 A auditoria

0 CRITICAL · 0 HIGH · 2 MEDIUM · 2 LOW · 2 INFO · **7 falsos positivos
descartados** e listados.

Nenhum segredo versionado: `git ls-files` não acha `.env*`, `.pem`, `.key` nem
`credentials`, e o `.gitignore` cobre `.env.production` e `.env.staging`
explicitamente.

Os descartes, porque eles economizam a próxima auditoria: o `themeScript` em
`layout.tsx:90` é constante, não entrada; todo `$queryRaw` do projeto é tagged
template parametrizado (zero `$queryRawUnsafe`); dos 10 resultados de busca por
`"use server"`, nenhum era diretiva — eram comentários em módulos auxiliares, e
`finance-constants.ts:2` até avisa para não adicioná-la; "falta `proxy.ts`" não
valia em Next 15; `NEXT_PUBLIC_VAPID_PUBLIC_KEY` é chave pública de verdade;
`/api/lp` é público por desenho; e as rotas de integração usam token de serviço
porque são máquina-a-máquina.

### 1.2 O teto das listas que não limitava nada (CVE-2023-54404)

O achado que valeu a auditoria. No zod 3 o `.max()` de um array era conferido
**depois** de validar cada elemento: o limite rodava no fim da varredura, então
não impedia varredura nenhuma. Os oito `.max()` escritos nos schemas deste
projeto estavam na ordem certa e não limitavam coisa alguma.

Medido na versão que estava instalada (zod 3.25.76), 2,5 milhões de itens
contra um `.max(50)`:

| | tempo | heap |
|---|---|---|
| zod 3 — o defeito | 1.514 ms | +564 MB |
| o contorno (helper `listaLimitada`) | 82 ms | +19 MB |
| zod 4.6.7 — o conserto de raiz | **1 ms** | **+0 MB** |

O app inteiro — pedidos, financeiro, logística — roda em **um processo**, e ele
não tem 564 MB de folga. Quem derruba o processo derruba os três setores junto.
É a mesma falha que o comentário da bomba de descompressão em `src/lib/image.ts`
descreve, pela porta das listas em vez da porta das fotos.

Quem podia explorar: qualquer pessoa **já logada**. Não um estranho da internet.
Por isso MÉDIO e não CRÍTICO.

O conserto foi em duas etapas, de propósito: primeiro um helper que fatiava a
lista antes do zod olhar (commit `d03621a`), depois a subida para o zod 4, que
consertou a raiz e deixou o helper sem função (commit `c7a513a`). O comentário
`shortcut:` que o helper carregava dizia exatamente isso, e foi obedecido.

### 1.3 Os dois acabamentos de cadeado

`/api/uploads` passou a resolver symlink (`realpath`) dos **dois** lados da
comparação, e o `endpoint` do Web Push ganhou porta (URL `https`, teto de 500
caracteres, no POST e no DELETE). Commit `76d577a`.

O mesmo defeito de raiz-só-de-texto existia no `/api/lp` e foi corrigido depois
(commit `77e0446`).

### 1.4 As quatro subidas

| commit | o quê |
|---|---|
| `780972f` | Next 15.5.28 → 15.5.29 — fecha 3 alertas publicados |
| `c7a513a` | zod 3.25.76 → 4.6.7 — fecha a CVE e apaga o helper |
| `6626693` | locale pt-BR do zod — mensagens padrão deixam de sair em inglês |
| `2d96967` | Next 15.5.29 → 16.5.0 — `middleware.ts` vira `proxy.ts` |

Na última, o fato que mudou o tamanho do trabalho: **o Next 16 ainda aceita
React 18** (`"react": "^18.2.0 || ^19.0.0"` nos peers, conferido no registro
antes de instalar). A subida não arrastou o major do React junto, que seria o
pedaço arriscado — mexer em todo componente, Radix e lucide de uma vez.

### 1.5 Os arquivos novos

- `src/lib/zod.ts` — configura o locale pt-BR e reexporta o `z`. Os 12 imports
  do projeto passaram a vir daqui; só este módulo importa de `"zod"`.
- `scripts/checks/teto-das-listas.ts` — a checagem que impede a CVE de voltar.
- `eslint.config.mjs` — flat config, porque o `next lint` deixou de existir.
- `src/middleware.ts` → `src/proxy.ts` (renomeado, 98% igual).

E um que foi criado e apagado no mesmo dia: `src/lib/validations/lista-limitada.ts`,
o helper do §1.2, que o zod 4 tornou desnecessário.

---

## 2. Os defeitos que eu mesmo quase introduzi

Três, e vale registrar porque os três passariam pelo portão.

### 2.1 Uma trava de segurança que derrubaria todo comprovante

A primeira versão do `realpath` no `/api/uploads` comparava o caminho **real**
do arquivo contra `ROOT`, que é `path.resolve` e portanto **texto**. Se
`UPLOAD_DIR` for ele mesmo um link — que é como o EasyPanel monta volume — o
caminho real não começa pelo texto da raiz e a rota recusaria **todo** arquivo:
comprovante, nota fiscal e comprovante de entrega, todos 404.

Medido com uma junção de diretório simulando o bind mount:

```
arquivo legitimo | raiz CANONICA: SERVE    | raiz so de TEXTO: BLOQUEIA
link que escapa  | raiz CANONICA: BLOQUEIA | raiz so de TEXTO: BLOQUEIA
```

Uma trava que derruba a leitura inteira não é trava. O mesmo defeito existia no
`/api/lp` e foi corrigido com a mesma medição.

### 2.2 Um tipo que deixou de ser conferido, em silêncio

O helper do §1.2 usava `z.preprocess`, que declara a entrada como `unknown`.
Sem anotação, `z.input<typeof secaoSchema>` passava a ter `rows` como
`unknown`, e `salvarSecao` deixava de conferir em tempo de compilação o que
recebe. **O `tsc` passava limpo.**

Provado com uma sonda que atribuía uma string a `rows`: ela compilava. Depois
da anotação, passou a ser recusada. A sonda foi apagada. (O problema morreu
junto com o helper na subida para o zod 4.)

### 2.3 Um susto de 602 MB que não era nada

Depois da subida para o Next 16, a saída `output: 'standalone'` media 602 MB.
Quase virou um achado sobre o Turbopack. Não era: eram **29 arquivos `.tmp` de
18 MB do engine do Prisma**, órfãos de `prisma generate` que falharam com
`EPERM` enquanto o dev server segurava o DLL. Lixo da minha máquina, copiado
obedientemente pelo rastreador. Depois da limpeza: 50,5 MB.

---

## 3. Dois achados de verdade que só apareceram no caminho

### 3.1 O build estava copiando foto de cliente para dentro do artefato

O rastreador do `standalone` no Next 16 tenta decidir em build time que
arquivos uma chamada de `fs` alcança. Dez chamadas deste projeto resolvem
caminho a partir de `UPLOAD_DIR`, que só existe em runtime — o tracer desistia
e incluía o projeto inteiro.

Medido na saída: as fotos de `uploads/atacado` (as duas imagens de cada
candidata a revenda) e os comprovantes de `uploads/chamados`, dentro do
artefato que vai para a EasyPanel. Mais `graphify-out`, `docs` e `scripts`.

Corrigido com `/*turbopackIgnore: true*/` nos dez pontos (diz "isto não é
módulo"; não desliga nada em runtime) e `outputFileTracingExcludes` para o
resto. Saída final: 50,5 MB, sem arquivo de cliente nenhum.

### 3.2 A mensagem de erro de lista nunca chega à tela

Tentei enviar um item de campanha sem referência para testar o `path` do erro.
O botão não respondia — e não era bug: `podeEnviar` em
`vendas/novo/form.tsx:231` exige `it.reference.trim()`, e o cronograma faz o
mesmo com os formatos. **O cliente barra antes do servidor.**

Consequência prática para quem for testar validação nesta casa: mensagem de
schema para campo de lista é texto morto na tela. Se um botão "não responde",
confira `button.disabled` no console antes de caçar bug no servidor.

---

## 4. O que foi provado, e como

### 4.1 O portão

`npx tsc --noEmit` exit 0 · `npm run check` **57 checagens** · `npm run build`
limpo em 6,3s · `npm audit --omit=dev` **0 vulnerabilidades**.

### 4.2 A fronteira de autenticação, depois do `proxy.ts`

Um `proxy.ts` que não carrega deixa o sistema inteiro aberto, então foi a
primeira coisa testada. Sem cookie nenhum (`credentials: 'omit'`):

```
/dashboard, /gestao, /vendas/novo, /financeiro, /api/uploads -> REDIRECT -> /login
mesmo com bf_session forjado                                 -> /login
/login, /api/health, /atacado/okey, /api/lp, manifest, sw.js -> 200
```

### 4.3 As rotas de arquivo

```
comprovante autenticado   -> 200 image/webp
imagem publica da LP      -> 200 image/webp
rewrite legado /uploads   -> 200 image/webp
travessia ..              -> 404
travessia percent-encoded -> 400
extensao fora da lista    -> 400
pasta atacado no /api/lp  -> 400
```

Mais os quatro cabeçalhos de segurança presentes e `x-powered-by` ausente.

### 4.4 Nas telas

Pedido com item de campanha salvo e os dados conferidos no banco · cronograma
recusando "Outro" sem descrição e depois salvando · relatório semanal com
métrica, entrega e pauta salvas · canal só com espaços ainda recusado · login
com senha errada dando "Usuário ou senha incorretos." e com a certa entrando.

Todo dado de teste criado foi apagado ao fim, e a edição da pauta da Semana 48
foi revertida ao texto original.

### 4.5 A precedência das mensagens, que era o risco do locale

```
campo obrigatorio ausente, COM o mapa EM_PORTUGUES -> "Preencha este campo."
o mesmo campo, SEM o mapa                          -> texto pt-BR do locale
mensagem escrita no schema                         -> sempre ganha das duas
```

Se a ordem tivesse invertido, todo o texto cuidadoso dos schemas sumiria atrás
de uma frase genérica — sem quebrar `tsc` nem build.

### 4.6 As checagens, sabotadas de propósito

Uma checagem que nunca falhou não provou nada. A do locale foi testada
comentando o `z.config`: ela falhou com `Invalid input: expected string,
received undefined`, que é exatamente o que existe para impedir. Restaurada em
seguida.

---

## 5. Armadilhas operacionais

### 5.1 a 5.7 — continuam valendo

### 5.8 — NOVA: o banco **é** local, e eu concluí o contrário

Perdi tempo concluindo que o `DATABASE_URL` apontava para a VPS e que a prova
de tela era impossível. Era `localhost:5432` o tempo todo, com Postgres 18
rodando como serviço `postgresql-x64-18` e dados de seed (13 usuários,
~300 pedidos). Logins em `prisma/seed.ts`.

**Nunca declarar "não dá para verificar aqui" sem antes checar o serviço do
Postgres e o host real do `.env`.**

### 5.9 — NOVA: a faixa "Nova versão publicada" bloqueia o submit de verdade

Em dev, depois de uma recompilação, a faixa aparece e os botões **param de
responder**. Não é bug do formulário. Recarregue a página antes de concluir que
algo quebrou. Ela some depois que a rota compila uma vez.

### 5.10 — NOVA: `npm run build` falha com EPERM se o dev server estiver no ar

`prisma generate` não consegue renomear `query_engine-windows.dll.node`
enquanto o Node segura o arquivo. Pare a porta 3000 primeiro. E cada falha
dessas deixa um `.tmp` de 18 MB em `node_modules/.prisma/client` — foi o que
virou o susto do §2.3. Vale limpar de vez em quando.

### 5.11 — NOVA: duas instalações foram bloqueadas pelo classificador

`npm install` com `taskkill` na mesma linha, e o `npx @next/codemod@canary`.
As duas recusas foram razoáveis. A primeira resolveu-se separando os comandos;
a segunda, fazendo o rename à mão e conferindo a API nos tipos instalados.

### 5.12 — NOVA: `npm install` falhou por cache podre

`No matching version found for @babel/code-frame@^7.29.17` ao instalar o
`eslint-config-next@16`. A versão não existe mesmo (a maior 7.x é 7.29.7), mas
o problema era cache: `npm cache verify` resolveu.

---

## 6 e 7. Pendências herdadas

Mantidas como estão nos documentos anteriores. Uma segue vermelha e ficou mais
urgente — ver §8.1.

---

## 8. Pendências NOVAS desta sessão

### 🔴 8.1 — O deploy acumula três migrações E uma subida de framework
O §6.1 já dizia que três migrações do Prisma não existem em produção. Agora há
um major do Next empilhado em cima. **São dois riscos independentes no mesmo
deploy**, e se algo quebrar não dá para saber qual foi.

Recomendação: **subir em dois passos**. Primeiro as migrações, confirmar o app
de pé; depois o framework. O `git revert 2d96967` desfaz só a subida do Next
sem tocar nas três anteriores.

O que não consigo medir daqui: o build de produção na EasyPanel agora usa
Turbopack, e o `standalone` mudou de formato. Vale acompanhar o primeiro deploy
com atenção.

### 🔴 8.2 — Decidir o que fazer com o `AGENTS.md`
O `next dev` do Next 16 **cria esse arquivo sozinho** na raiz, e ele contém
instruções dirigidas a agentes de IA — inclusive "siga as instruções" de um
fluxo `experimental.agentUpgrade`.

**Não foi commitado de propósito.** Colocar no repositório um arquivo que
instrui sessões futuras, escrito por uma ferramenta e não por você, é decisão
sua. Enquanto não decidir, ele reaparece sujo a cada `next dev`.

As três saídas: commitar (árvore limpa, instruções entram no repositório);
colocar no `.gitignore` (árvore limpa, instruções ficam só na sua máquina); ou
deixar como está.

### 🟡 8.3 — 68 problemas de lint, nenhum deles novo
Com o `npm run lint` de volta a funcionar: **51 erros e 17 avisos**, e
**nenhum** em arquivo tocado nesta sessão. São regras novas do
`eslint-plugin-react-hooks` 7, que vem com a config do Next 16:

| regra | ocorrências |
|---|---|
| `react-hooks/set-state-in-effect` | 23 |
| `@typescript-eslint/no-explicit-any` | 20 |
| `@typescript-eslint/no-unused-vars` | 11 |
| `react-hooks/purity` | 4 |
| `@next/next/no-img-element` | 3 |
| outras | 7 |

**Não baixei nenhuma regra para o portão ficar verde** — isso esconderia o
achado. O `set-state-in-effect` é o que mais pesa e o que mais muda
comportamento: pede uma sessão própria, com navegador.

### 🟡 8.4 — React 18 sai no Next 17
O build avisa a cada execução. Funciona hoje, mas é a próxima subida obrigatória
e essa **mexe em componente**: `useFormState` → `useActionState`, `useRef` com
argumento, e o bump de Radix e lucide junto. Todos os cinco pacotes Radix e o
lucide já declaram suporte a React 19 nas versões atuais, então o caminho está
aberto.

### 🟡 8.5 — O `postcss` embutido no Next só saiu no 16
Vale registrar porque eu errei a previsão: no commit `780972f` eu disse que a
subida para o 15.5.29 levaria o `postcss` vulnerável junto. **Não levou.** Só
caiu no Next 16, que fixa `postcss@8.5.23`. A previsão errada está corrigida no
corpo daquele commit.

### 🟢 8.6 — O `.env` entra no `standalone` quando o build é local
Com 3 linhas de segredo (`DATABASE_URL`, `AUTH_SECRET`,
`CONNECT_WEBHOOK_SECRET` entre outras). **Não é risco em produção**: o `.env` é
gitignored e não existe no servidor de build da EasyPanel, onde as variáveis
vêm da configuração dela. Só importa se algum dia alguém gerar o artefato na
própria máquina e enviá-lo.

### 🟢 8.7 — O locale pt-BR quase nunca aparece
Ele traduz só as mensagens que nenhum schema nomeou, e os schemas desta casa
nomeiam quase tudo. Além disso, o formulário de pedido mostra apenas o
cabeçalho "Dados inválidos." — quem renderiza o `fieldErrors` palavra por
palavra é o modal do Acompanhamento (`followup-form-modal.tsx:281`). O ganho é
real e menor do que parece.

### 🔵 8.8 — Setores não reexercitados na tela
Financeiro, Logística, Motorista e o fluxo público `/acompanhar` não foram
abertos depois das subidas. Compilam e passam no portão, e o `proxy.ts` os
classifica certo (§4.2), mas ninguém olhou a tela.

### 🔵 8.9 — O upload de imagem da LP não foi testado
Só a **leitura** (`/api/lp`) foi conferida. O `caminhoAbsolutoDaLp`, que a
escrita usa, não mudou — mas o modo de edição da LP não foi aberto.

---

## 9. Como continuar

1. **Decidir o §8.2** (`AGENTS.md`) — é a única coisa que deixa a árvore suja
   todo dia.
2. **Planejar o deploy do §8.1** em dois passos, migrações antes do framework.
3. O §8.3 (lint) e o §8.4 (React 19) são sessões próprias, com navegador.
4. Para provar qualquer coisa na tela: o banco é local (§5.8), `npm run dev`
   sobe em segundos, e os logins estão em `prisma/seed.ts`.
