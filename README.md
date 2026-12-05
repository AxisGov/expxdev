<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/banner-light.svg">
  <img alt="expx — o CLI do metodo Expx" src="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/banner-light.svg" width="100%">
</picture>

<p>
  <a href="https://github.com/AxisGov/expxdev/releases"><img alt="releases: expxdev" src="https://img.shields.io/github/v/release/AxisGov/expxdev?display_name=tag&amp;label=release"></a>
  <img alt="harness: Claude Code" src="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/badge-claude.svg">
  <img alt="harness: OpenCode" src="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/badge-opencode.svg">
  <a href="https://github.com/AxisGov/expxdev/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/AxisGov/expxdev/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <img alt="schema expx v1" src="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/badge-schema.svg">
  <img alt="node >=20.19" src="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/badge-node.svg">
  <img alt="licenca MIT" src="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/badge-license.svg">
</p>

<strong>O CLI do método Expx</strong> — instala, atualiza e diagnostica o ecossistema<br>
de skills para <a href="https://claude.com/claude-code">Claude Code</a> e <a href="https://opencode.ai">OpenCode</a>, e sobe o painel de operação.

<p>
  <a href="https://github.com/AxisGov/expxdev"><strong>📘 Documentação completa</strong></a>
  &nbsp;·&nbsp;
  <a href="#instalar-a-partir-da-release">Instalação</a>
  &nbsp;·&nbsp;
  <a href="#o-ecossistema">As nove skills</a>
  &nbsp;·&nbsp;
  <a href="#subcomandos">Referência do CLI</a>
  &nbsp;·&nbsp;
  <a href="#os-dois-contratos-compartilhados">Contratos</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/AxisGov/expxdev/blob/main/docs-site/apresentacao.html"><strong>🎤 Apresentação para o time</strong></a>
</p>

</div>

> **Precisa apresentar o método para o seu time?** A
> [apresentação completa](https://github.com/AxisGov/expxdev/blob/main/docs-site/apresentacao.html) é um deck
> técnico navegável — pronto para um dev sênior ou CTO usar em reunião de engenharia, mostrando como o
> time passa a trabalhar com IA usando a stack Expx de ponta a ponta.

Com o CLI `expx` instalado pela [release do expxdev](https://github.com/AxisGov/expxdev#instalar-a-partir-da-release):

```bash
expx init
```

O `init` busca as skills que você escolher nos repositórios oficiais, empacota apenas as
selecionadas como um plugin local chamado `expx` e configura o harness. Os comandos ficam
com namespace no Claude Code (`/expx:sprintx-sprints`) e sem namespace no OpenCode
(`/sprintx-sprints`).

> **A instalação é travada por lock; a atualização é um ato explícito.**
> Quem clona o projeto recebe exatamente as mesmas skills que o time está usando, sem rede e
> sem rodar nada. Quem atualiza decide quando, vendo antes o que muda.

Logo depois do `init`, dentro do Claude Code:

```
/expx:onboarding
```

Sem isso, cada camada instalada roda em modo degradado na primeira vez que alguém a usa —
`sprintx` planeja pela estrutura de pastas em vez de convenção real, `runx` investiga sem
contexto de produto. O `onboarding` fecha essa lacuna antes que ela apareça no meio de um
plano: veja [A primeira coisa a rodar](#a-primeira-coisa-a-rodar-depois-do-init).

---

## Índice

| | |
|---|---|
| **[O problema que o método resolve](#o-problema-que-o-método-resolve)** | por que existe um método, e não só um prompt melhor |
| **[O ecossistema](#o-ecossistema)** | as nove skills, o que cada uma faz e quando usar |
| **[Como as peças se encaixam](#como-as-peças-se-encaixam)** | o fluxo de ponta a ponta, com o diagrama |
| **[As três camadas de garantia](#as-três-camadas-de-garantia)** | skill, hook e agente — da mais fraca à mais forte |
| **[Os dois contratos](#os-dois-contratos-compartilhados)** | `expx-schema` e `expx-eventos`, o que faz tudo se encaixar |
| **[O que fica no seu projeto](#o-que-fica-no-seu-projeto)** | cada pasta, quem escreve e quem lê |
| **[Instalar a partir da release](#instalar-a-partir-da-release)** | o CLI empacotado por commit da main, sem compilar |
| **[Subcomandos](#subcomandos)** · **[Grafo do plano](#o-grafo-do-plano)** · **[Lock e atualização](#versão-lock-e-atualização)** · **[Doctor](#o-que-o-doctor-verifica)** · **[Painel](#o-painel)** | a referência do CLI |
| **[Anatomia do `init`](#anatomia-do-init-passo-a-passo)** | o que roda, em que ordem, e por quê |
| **[`/expx:onboarding`](#a-primeira-coisa-a-rodar-depois-do-init)** | o comando que mapeia as camadas instaladas antes do primeiro plano |
| **[A memória do projeto](#a-memória-do-projeto)** | o que já se sabe sobre este arquivo, antes de mexer nele |
| **[Segurança](#segurança-e-limites)** · **[Desenvolvimento](#desenvolvimento)** | limites e arquitetura interna |

---

## O problema que o método resolve

Pedir a um agente de IA para construir uma feature funciona — até a segunda hora. O plano era
vago o bastante para o agente ter que decidir sozinho no meio da implementação, então ele
decide: escolhe um padrão que não é o do projeto, escreve o teste na pasta que o runner não
olha, refatora três arquivos que ninguém pediu, e entrega um diff de 600 linhas em que as
quatro que importam estão perdidas. Nada disso exige um modelo ruim — exige um modelo
prestativo trabalhando sem as restrições que um desenvolvedor experiente aplicaria por
instinto.

O método Expx é o conjunto dessas restrições, escrito. Ele parte de quatro apostas:

1. **Todo o esforço vai para o planejamento.** Uma pergunta feita durante a execução é sempre
   uma falha da fase de planejamento. Se a ambiguidade foi eliminada antes, a execução pode
   ser autônoma sem virar aposta.
2. **Nada avança sem critério verificável.** Task, fase e sprint têm portão de aceite binário,
   sem adjetivo. TDD não é sugestão: o teste vem antes, e a task só fecha com a suíte inteira
   verde.
3. **O escopo é travado no que a investigação provou.** O que não está no plano não é tocado.
   Melhoria avulsa vira registro de dívida, nunca um brinde no diff.
4. **Quem implementa não aprova.** O QA e a auditoria são papéis distintos, e os agentes que
   os executam têm acesso somente de leitura — o que transforma "aponta, não corrige" de
   promessa em impossibilidade técnica.

Este repositório é o **centro** do ecossistema: o CLI que instala e mantém as skills, e o
painel que lê o que elas gravam.

---

## O ecossistema

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/ecossistema-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/ecossistema-light.svg">
  <img alt="O CLI busca as nove skills, empacota como plugin e configura os dois harnesses" src="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/ecossistema-light.svg" width="100%">
</picture>

| Skill | O que faz | Quando usar |
|---|---|---|
| **[sprintx](https://github.com/AxisGov/sprintx)** | Planeja e executa **features novas** em seis fases: ingestão → descoberta → plano → orquestrador → auditoria → execução. Todo o esforço vai para o planejamento, e a execução é autônoma porque a ambiguidade já foi eliminada. | Construir algo que não existe |
| **[runx](https://github.com/AxisGov/runx)** | A metade **Run**: ocorrências de manutenção em produção, em cinco estágios — investigação com causa raiz comprovada, plano, fix sob TDD, QA independente e relatórios de fechamento. | Corrigir, ajustar ou investigar o que já está no ar |
| **[legadox](https://github.com/AxisGov/legadox)** | **Camada** que endurece o trabalho em projetos legados. Não acrescenta fase: muda o *rigor* de cada uma, proporcional ao raio de impacto da mudança. | Mexer em código sem testes ou sem dono |
| **[stackx](https://github.com/AxisGov/stackx)** | **Camada** que descobre o dialeto técnico do repositório — convenções, padrões e aderência — para o código novo parecer com o que já existe. | Entrar em base desconhecida |
| **[mergex](https://github.com/AxisGov/mergex)** | Versionamento, entrega e revisão: branch, um commit por task, portão de prontidão, descrição de PR, pacote de QA e abertura do pull request. | Levar o trabalho pronto até o merge |
| **[memox](https://github.com/AxisGov/MemoX)** | **Camada** de memória: indexa os artefatos já fechados — relatórios, causas raiz, decisões, QA, entregas — e responde o que já se sabe sobre um arquivo antes de alguém mexer nele. | Saber se este arquivo já quebrou antes |
| **[prodx](https://github.com/AxisGov/prodx)** | **Camada** de produto: recebe o pedido cru, tria, verifica se o que foi pedido já existe e emite um veredito com evidência para assinatura humana. Três dos quatro vereditos encerram o pedido sem gerar código. | Decidir se vale fazer, antes de planejar |
| **[buildx](https://github.com/AxisGov/buildx)** | Orquestra um **projeto inteiro**, da descrição ao sistema pronto: mapeia o escopo completo, decide a stack e conduz `prodx` → `stackx` → `sprintx` → `mergex` feature a feature, recursivamente, até o fim. | Construir um sistema do zero, não uma feature isolada |
| **[designx](https://github.com/AxisGov/designx)** | **Camada** de design: cartografa o design system do projeto e audita conformidade visual contra ele. | Garantir consistência visual quando o projeto tem UI |

**Camadas** (`legadox`, `stackx`, `memox`, `prodx`, `designx`) sozinhas não fazem nada — elas
modificam o comportamento de `sprintx` e `runx`. O CLI avisa se você selecionar uma camada sem
base, mas nunca impede.

A `prodx` é a única que roda **antes** das outras: ela decide *se* existe trabalho; as demais
tratam de *como* fazê-lo. Sem ela, o método planeja com rigor uma feature que não deveria
existir — o desperdício mais caro de uma software house, porque passa em todos os testes.

### Build e Run são a mesma disciplina

`sprintx` e `runx` não são dois métodos: são o mesmo método com gatilhos diferentes.

| | **sprintx** (Build) | **runx** (Run) |
|---|---|---|
| **Gatilho** | feature nova, planejada do zero | ocorrência num sistema em produção |
| **Entrada** | uma ideia, um requisito | um chamado, ticket ou relato de cliente |
| **Estágios** | F1…F6 (ingestão → execução) | E1…E5 (investigação → relatório) |
| **Saída** | a feature entregue | a ocorrência encerrada, com dois relatórios |

As duas compartilham **exatamente** os mesmos contratos: base de conhecimento antes de
qualquer plano, hierarquia sprint → fase → task, TDD obrigatório com no mínimo dois testes por
task, critério de aceite verificável em toda transição, paralelismo declarado no plano e
execução autônoma guiada por um arquivo orquestrador.

**Muda o gatilho e o tamanho. Nunca o rigor.**

---

## Como as peças se encaixam

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/metodo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/metodo-light.svg">
  <img alt="O metodo Expx de ponta a ponta: o gatilho escolhe entre sprintx e runx, as camadas stackx e legadox modificam as duas, a mergex entrega e o painel le tudo" src="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/metodo-light.svg" width="100%">
</picture>

Em uma frase: **`prodx` diz se vale fazer, `stackx` diz como este projeto escreve código,
`legadox` diz o quanto ter medo, `sprintx` e `runx` fazem o trabalho, `mergex` entrega, e o
`expxdev` instala todos e mostra o andamento.**

A composição concreta, skill a skill:

| Quando a camada existe | O que muda na `sprintx` | O que muda na `runx` |
|---|---|---|
| **`docs/stack/CONVENCOES.md`** *(stackx)* | a ingestão lê as convenções; a descoberta transforma cada PROPOSTA em pergunta; o plano define caminho do teste, camada e padrão de erro **por task**, em vez de deixar para o executor; a auditoria roda a verificação de aderência | a investigação consulta o cartucho conforme o sintoma; o fix obedece o padrão de teste e o isolamento de banco |
| **`docs/legado/PERFIL.md`** *(legadox)* | cada fase ganha rigor proporcional ao raio: caracterização antes de alterar, orçamento de diff por task, plano de reversão, aprovação humana em raio ALTO | idem, sobre os cinco estágios |
| **`mergex` instalada** | abre a branch no início da F6, commita cada task, e entrega ao fim | abre a branch no início do E3, e entrega entre o E4 e o E5 |
| **`docs/produto/` com veredito assinado** *(prodx)* | a F1 recebe o `BRIEFING.md` como entrada, e o plano referencia o `PD-ID` de origem | o `BRIEFING.md` vira o `00-OCORRENCIA.md`, com o tipo já classificado e o comportamento intencional já verificado |

> **A ausência nunca quebra.** Sem `CONVENCOES.md`, sem `PERFIL.md`, sem a `mergex` ou sem a `prodx`, as
> outras skills se comportam exatamente como se comportariam sem elas. Insumo que não existe
> vira aviso do que falta — nunca invenção, e nunca um erro que trava o trabalho.

### Uma regra de precedência que evita o pior colateral

`stackx` descreve **o que deve ser seguido daqui pra frente**. `legadox` descreve **o que
existe hoje**, incluindo os dialetos conflitantes. Em projeto novo, só o `stackx` governa. **Em
projeto legado, na área tocada manda o padrão local descrito no `PERFIL.md`; o `stackx` governa
apenas código novo, em arquivo novo.**

Sem essa regra, a IA "moderniza" arquivo antigo achando que está obedecendo convenção — o
colateral mais perigoso que existe, porque vem com a justificativa de estar seguindo uma regra.

---

## As três camadas de garantia

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/camadas-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/camadas-light.svg">
  <img alt="As tres camadas que garantem o metodo: a skill instrui, o hook barra de forma deterministica, e o agente julga em contexto proprio" src="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/camadas-light.svg" width="100%">
</picture>

Uma regra escrita na skill é uma instrução — e instrução é coisa que o modelo pode esquecer na
task 14 de uma execução longa, justamente quando o trabalho é grande e o risco é maior. Por
isso o método tem três camadas, e cada uma cobre o que a anterior não garante:

- **A skill instrui.** É o método escrito: fases, contratos, regras invioláveis, templates.
- **O hook barra.** Script determinístico, executado pelo harness e não pelo modelo. Roda
  sempre, porque não depende de ninguém lembrar.
- **O agente julga.** Roda em contexto próprio, com ferramentas restritas — não vê o raciocínio
  de quem produziu o trabalho, e não tem como corrigir o que encontra.

### Todo hook de método nasce em modo aviso

| Modo | Comportamento | Quando promover |
|---|---|---|
| `aviso` | registra no rastro, não bloqueia | estado inicial de todo hook de método |
| `bloqueio` | barra a ação e devolve o motivo ao modelo | só depois de rodar semanas sem falso positivo |

A razão é prática: **hook que dá falso positivo é desinstalado, e junto com ele vão os que
funcionavam.** A exceção são os hooks de segurança, que nascem em `bloqueio` e falham fechados
— segredo commitado não tem volta, e o falso positivo ali é raro.

A promoção é decisão humana, tomada olhando as violações que o rastro acumulou. O modo de cada
hook vive em `.expx/hooks.json`, e cada skill traz um `doctor` que mostra o estado atual.

### Os agentes do ecossistema

| Agente | Usado por | Ferramentas | Papel |
|---|---|---|---|
| `auditor-plano` | sprintx F5 | **leitura apenas** | Fura o plano antes de ele virar código |
| `sprintx-revisor-testes` | sprintx F5/F6 | **leitura apenas** | Verifica se o teste discrimina a implementação errada |
| `sprintx-investigador` | sprintx F1 | leitura + busca web | Condensa bases grandes para o planejamento |
| `runx-revisor-testes` | runx E3 | leitura + rodar teste | Verifica se o teste discrimina a implementação errada |
| `runx-investigador` | runx E1 | leitura + busca + comandos | Prova causa raiz ou dimensiona o impacto |
| `qa` | runx E4 | leitura + rodar suíte | Valida contra os critérios; não corrige |
| `legadox-cartografo` | legadox | leitura + comandos + escrita | Monta o perfil legado e prova que o código está vivo |
| `avaliador-de-raio` | legadox | leitura + comandos + escrita | Calcula o raio de impacto por evidência |
| `stackx-cartografo` | stackx | leitura + histórico + comandos | Extrai convenções sem escrever o `CONVENCOES.md` |
| `revisor-diff` | mergex E3 | leitura + comandos | Classifica o diff por atenção humana |
| `analista-de-conflito` | mergex manual | **leitura apenas** | Explica a intenção de cada lado; não resolve |
| `auditor-design` | designx | **leitura apenas** | Audita conformidade visual; não corrige |
| `cartografo-visual` | designx | **leitura apenas** | Extrai do código o vocabulário visual em uso |

> Os agentes de veredito sem execução de suíte — `auditor-plano`, `sprintx-revisor-testes`,
> `analista-de-conflito` e `auditor-design` — têm acesso **somente de
> leitura**. Um agente sem restrição declarada **herda todas as ferramentas** no Claude Code,
> o que destruiria exatamente a garantia que justifica o agente existir.

**Hooks e agentes vivem hoje nos repositórios das skills**, instalados a partir de cada um. O
`init` monta o plugin com as skills e os comandos; a camada determinística de cada skill segue
o contrato `expx-eventos`, documentado abaixo.

---

## Os dois contratos compartilhados

As nove skills não se conhecem por código: elas se encontram em dois contratos escritos. É
isso que permite instalar três delas e não as outras duas, atualizar uma sem tocar nas demais,
ou escrever uma sexta amanhã.

| Contrato | O que padroniza | Quem escreve | Quem lê hoje |
|---|---|---|---|
| **[`expx-schema` v1](docs/contrato/CONTRATO-expx-schema-v1.md)** | o frontmatter YAML de todo arquivo de estado — plano, tasks, bloqueios, QA, relatórios | as skills | **o painel** |
| **[`expx-eventos` v1](docs/contrato/CONTRATO-expx-eventos.md)** | o rastro append-only `docs/eventos/<trabalho_id>.jsonl`, e o comportamento de hooks e agentes | as skills e os hooks | as próprias skills, o `doctor` e **o painel** |

> O painel lê os dois sem escrever em nenhum: usa o `expx-schema` para o estado e o
> `expx-eventos` para a linha do tempo e, quando existe, o snapshot histórico de
> modelo/esforço. Sem snapshot, o frontmatter que o `init` instalou só é fallback quando o
> evento não identifica outro harness; sem correspondência confiável, o painel informa que o histórico
> está indisponível.

**O estado responde "onde está"; o rastro responde "o que aconteceu e quando".**

```yaml
---
expx_schema: 1
expx_tool: runx          # sprintx | runx — quem escreveu
kind: tasks
trabalho_id: OC-2026-0142
atualizado_em: 2026-08-29
tasks:
  - id: T-01.01
    status: concluida
    criterio_aceite: O teste falha antes do fix e passa depois
    suite: verde
---
```

```json
{"ts":"2026-08-29T14:32:10Z","expx_eventos":1,"trabalho_id":"OC-2026-0142",
 "ferramenta":"runx","origem":"hook","evento":"task_concluida","fase":"e3",
 "task":"T-01.02","agente":"principal","resultado":"ok","detalhe":"suite verde, 14 testes"}
```

Os kinds compartilhados entre `sprintx` e `runx` — `orquestrador`, `sprint`, `fases`, `tasks`,
`bloqueios`, `base_indice` — são **idênticos campo por campo**; o campo `expx_tool` diz qual
das duas escreveu. A máquina lê o YAML e o JSONL; a pessoa lê a prosa abaixo deles.

Uma consequência que não estava prevista: o rastro dá o **esforço real por task sem ninguém
anotar nada**, e é isso que calibra a estimativa da `sprintx` nas features seguintes.

---

## O que fica no seu projeto

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/disco-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/disco-light.svg">
  <img alt="O que cada skill grava no seu projeto e quem le o que: as skills escrevem, os hooks acrescentam o rastro, e o painel apenas le" src="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/disco-light.svg" width="100%">
</picture>

`<trabalho_id>` é o mesmo identificador em todas as skills: o `<slug-da-feature>` da `sprintx`
ou o `<OC-ID>-<slug>` da `runx`. **Um trabalho, um nome, do plano até a entrega** — é o que
permite ao painel juntar o plano, o raio de impacto, a entrega e o rastro numa linha do tempo
só.

---

## Subcomandos

| Comando | O que faz |
|---|---|
| `expx init` | Instala as skills escolhidas neste projeto |
| `expx panel` | Sobe o painel de operação lendo o `docs/` do projeto |
| `expx add <skill...>` | Acrescenta skills à seleção e remonta o plugin |
| `expx remove <skill...>` | Remove skills da seleção e remonta o plugin |
| `expx update [skill...]` | Atualiza as skills instaladas |
| `expx grafo [trabalho]` | Grava o `GRAFO.svg` do plano ao lado do `ORQUESTRADOR.md` |
| `expx doctor` | Diagnostica uma instalação quebrada |
| `expx sessao <trabalho>` | Imprime o comando que abre a sessão principal na classe declarada no `00-OCORRENCIA.md` ou no `00-PLANEJAMENTO.md` (`cd '<worktree>' && claude --model … --effort …`); não grava nada |

O painel funciona **sem `init`**: ele não precisa de nada instalado.

### O grafo do plano

O painel já sabia que `T-04` depende de `T-02` — o plano declara, e a conformidade confere.
O que faltava era **ver**: a tabela de violações diz que existe um ciclo, mas não onde ele
fecha, e a lista de tasks não mostra o que de fato pode rodar em paralelo.

```bash
expx grafo              # todos os trabalhos do docs/
expx grafo memox-painel # só um
expx grafo --conferir   # calcula e relata, sem escrever nada
```

O artefato é um **SVG auto-contido** — sem script, sem fonte externa, sem imagem embutida — e
mora em `docs/<trabalho_id>/GRAFO.svg`, junto do plano que ele descreve. Isso é o que faz ele
viajar no PR: o revisor abre o grafo direto no GitHub, sem subir o painel. O tema acompanha o
do leitor, claro ou escuro.

Cada nível do desenho é uma **profundidade de dependência**: tudo que está na mesma linha pode
rodar junto de verdade. O que o grafo marca:

| Marca | O que significa |
|---|---|
| contorno laranja, aresta grossa | caminho crítico — a cadeia que nenhum paralelismo encurta |
| contorno tracejado vermelho | task em ciclo de dependências |
| aresta tracejada vermelha | `depende_de` apontando para um id que não existe |
| contorno pontilhado | declarada `paralelizavel` mas com dependência ainda aberta |

O caminho crítico é **calculado**, não lido do frontmatter: o campo `caminho_critico` do
`ORQUESTRADOR.md` é o que a skill declarou, e o grafo existe justamente para conferir a
declaração contra a estrutura real das tasks.

`--conferir` não escreve e **sai com código 1** quando encontra ciclo ou dependência
inexistente — é a forma de usá-lo em CI ou no portão de prontidão da `mergex`. Sem a flag, o
grafo de um plano defeituoso é gravado assim mesmo, com o defeito à vista: é a mesma decisão
que faz o painel mostrar violação em vez de esconder o trabalho (regra R6).

A varredura sem argumento ignora `fixtures/` e afins — material de teste não é trabalho do
projeto. Pedindo pelo id, qualquer trabalho é gerado.

O painel também serve o SVG em `/grafo.svg?trabalho=<id>`, renderizado na hora a partir do
estado em memória — nunca do arquivo em disco, que estaria velho.

Na tela, porém, o grafo **não** é essa imagem: é desenhado em SVG no próprio DOM. Uma imagem
tem estado de carregamento, e num bloco recolhido o navegador só começa a baixá-la quando o
bloco abre — num plano grande isso aparecia como ícone de imagem quebrada até o download
terminar. Desenhado na tela não existe esse intervalo, e o grafo ainda responde a mouse,
clique e zoom, que uma imagem nunca faria. As três formas partem da mesma topologia.

### Flags do `init`

A seleção é feita por flag — a escolha é declarativa, o que faz a mesma linha servir ao seu
terminal e ao CI:

Com o CLI `expx` instalado pela [release do expxdev](https://github.com/AxisGov/expxdev#instalar-a-partir-da-release):

```bash
expx init --skills sprintx,runx,mergex --harness claude,opencode --yes
```

| Flag | Efeito |
|---|---|
| `--skills <lista>` | Skills a instalar, separadas por vírgula. Repetível |
| `--harness <lista>` | `claude`, `opencode` e `codex`, separados por vírgula. Padrão: `claude`. O `codex` hoje só registra o hook de sincronização de sessão (`.codex/hooks.json` e `.codex/hooks/expx-session-sync.mjs`); os agentes do método no Codex são a F7 da orquestração, ainda não feita |
| `--yes` / `--sim` | Aplica sem exigir terminal interativo |

Todas aceitam também a forma `--flag=valor`.

**Num terminal**, `init` sem `--skills` abre a seleção interativa: skills, harness,
instalação do painel e confirmação final. Flags já informadas pulam apenas a pergunta
correspondente.

**Sem terminal**, as skills precisam vir em `--skills`. Com a seleção por flags e sem
`--yes`, o `init` imprime o que instalaria e sai **sem escrever nada** — é o modo de
simulação que protege o CI de uma instalação acidental.

---

## Anatomia do `init`, passo a passo

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/plugin-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/plugin-light.svg">
  <img alt="Anatomia do que o expx init monta: o marketplace local, o plugin expx com so as skills escolhidas, e o lock que trava versao e hash de cada arquivo" src="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/plugin-light.svg" width="100%">
</picture>

Para cada skill selecionada, em ordem:

1. **Resolve a versão alvo.** Da origem canônica, o alvo é o **commit certificado**: cada versão
   do `expxdev` grava no catálogo (`src/nucleo/catalogo.ts`, campo `certificado`) o commit de
   cada skill que ela certificou, e o `init` instala esse commit, não o topo da `main` da skill.
   Um merge na `main` de uma skill só chega aos projetos pela próxima release do `expxdev`. O
   `--to <ref>` sai do certificado de propósito. A pasta local (`EXPX_SKILLS_LOCAIS`) e a origem
   customizada não têm certificado: nelas vale a **maior tag de versão semântica** (comparada
   número a número; pré-lançamento ignorado) e, sem tag, a branch padrão, marcada como não
   travada.
2. **Busca o conteúdo** com o `git` do sistema: o commit fixado (certificado ou `--to` com SHA)
   por `git fetch` do commit, e uma tag ou branch por `git clone --depth 1 --branch <referência>`. É de propósito: assim ele aproveita a credencial já configurada na
   máquina (repositório privado funciona sem CLI nenhum saber de token) e não esbarra em
   limite de requisição de API.
3. **Detecta o layout.** Os repositórios das skills não têm todos a mesma forma: alguns trazem
   a skill embutida em `.claude/skills/<nome>/`, outros numa pasta `skill/` na raiz. O CLI não
   assume caminho: procura o **`SKILL.md` mais raso** e adota a pasta dele como raiz, depois
   confere que o `name:` do frontmatter é mesmo a skill pedida. Um layout novo passa a
   funcionar sem tocar nesta camada.
4. **Verifica os caminhos.** Recusa qualquer skill que referencie caminho **fora da própria
   pasta** — a razão está logo abaixo.
5. **Calcula o hash de cada arquivo** e registra no lock, junto com repositório, referência,
   commit e a data de resolução.

**Uma skill que falha não derruba as outras**: o erro dela é reportado nominalmente e o `init`
segue com as demais. Você fica sabendo exatamente qual não entrou e por quê.

Só depois do loop é que a escrita acontece, e ela é **atômica**: a montagem inteira ocorre numa
pasta temporária **ao lado do destino** — não em `/tmp`, porque `rename` só é atômico dentro do
mesmo sistema de arquivos — e é trocada por `rename` ao final. Se falhar no meio, o `.expx/`
anterior é devolvido ao lugar e permanece intacto.

Por fim, o harness é configurado: `.claude/settings.json` é **mesclado** — com backup datado,
preservando todo o resto, e recusando-se a "consertar" JSON inválido — e o `.opencode/` é
materializado se você escolheu o OpenCode.

> **O bit de execução dos hooks, e por que `chmod 0755` não basta.** Os hooks são registrados
> por **execução direta** (`"$CLAUDE_PROJECT_DIR"/.claude/hooks/sprintx/git-perigoso.sh`), e o
> `init` grava cada executável com 0755 no disco. Num repositório com `core.filemode=false`
> isso **não é suficiente**: o git ignora o bit do sistema de arquivos, `git add` registra
> `100644` e o commit leva `100644`. No projeto onde a instalação foi feita nada aparece —
> bytes, hashes e configuração batem, e o arquivo continua 0755 em disco — mas o primeiro
> `git clone` ou `git worktree add` materializa 0644 e o hook morre com **126 (Permission
> denied)**: a proteção desaparece em silêncio. Medido: `chmod 0755` + `git add` grava
> `100644`; só `git update-index --chmod=+x` grava `100755`.
>
> O `init` avisa e entrega o comando pronto para os executáveis **já rastreados** como
> `100644`. Para os que ainda não estão no índice ele não entrega comando nenhum: o
> `update-index` é atômico e falharia por causa deles, então o aviso pede que você os adicione
> quando decidir versioná-los e rode `expx doctor` depois. **O ExpxDev nunca roda `git add`,
> nunca roda `git update-index` e nunca prepara o índice por você** — o índice é o seu trabalho
> em curso, e um `git commit -a` posterior levaria a mudança junto de um commit alheio.
> Versionar o modo é decisão explícita, com commit explícito, e o `doctor` continua reprovando
> até o `HEAD` conter `100755`.

> **Sobre o registro do plugin.** Declarar o marketplace no `settings.json` do projeto **não
> instala** o plugin — isso foi verificado em execução, não presumido da documentação. O `init`
> chama `claude plugin marketplace add` e `claude plugin install`. Como esse registro grava um
> caminho absoluto na configuração do usuário, ele não viaja no commit: cada pessoa roda
> `expx init` na própria máquina. Sem o binário `claude` no PATH, o `.expx/` é montado
> normalmente e o CLI imprime os dois comandos para você rodar à mão.
>
> Quem não pode tocar a configuração do usuário (CI, ou por decisão do projeto) usa
> `--sem-registro` no `init` e no `update`: nenhum `claude plugin ...` roda, e o registro fica a
> cargo de quem instala. Com a política de orquestração ativa, o envelope da invocação que a
> instalação anterior gerenciava fica quando o `claude` do PATH não responde a versão; abaixo do
> piso, ele sai.

---

## A primeira coisa a rodar depois do `init`

```
/expx:onboarding
```

`stackx`, `designx`, `legadox`, `memox` e `prodx` sabem cada uma mapear a própria camada —
`stackx` descobre o dialeto técnico do repositório, `designx` cartografa o design system,
`legadox` perfila um projeto legado, `memox` indexa os artefatos já fechados, `prodx` monta o
contexto de produto. O que faltava era quem decidisse, na primeira vez que alguém abre um
projeto com várias camadas instaladas, **o que já foi mapeado, o que falta, e em que ordem
rodar o resto** — em vez da pessoa descobrir isso comando por comando.

É um comando fixo do plugin, não de uma skill: não pertence a nenhuma camada, porque só
orquestra as que já existem. Ele nunca reimplementa o critério de detecção de nenhuma delas —
só lê o artefato que cada uma produz e chama o comando de verdade.

### O que ele faz, em ordem

1. **Descobre o que está instalado**, entre as cinco camadas que produzem mapeamento inicial —
   `runx`, `sprintx`, `mergex` e `buildx` nunca entram nesta lista, porque elas só *consomem* o
   que essas cinco geram.
2. **Verifica o que já foi mapeado**, pela presença do artefato de cada camada
   (`docs/stack/CONVENCOES.md`, `docs/design-system/DESIGN-SYSTEM.md`, `docs/legado/PERFIL.md`,
   `.expx/memoria/indice.json`, `docs/produto/PRODUTO.md`). Camada já mapeada nunca é
   sobrescrita — redetecção é trabalho de cada camada (`/stackx-atualizar` e equivalentes), não
   deste comando.
3. **Monta a fila só com o que é pendente**, na ordem de dependência: `prodx` → `stackx` →
   `designx` → `legadox` → `memox`. `designx` só entra com sinal de UI no projeto; `stackx` só
   com sinal de código de verdade; `legadox` **pergunta uma vez**, porque legado é decisão de
   quem conhece o projeto — nenhuma evidência de código prova isso sozinha.
4. **Executa uma camada de cada vez**, nunca em paralelo: uma pode se apoiar no que a anterior
   deixou (`designx` referencia `stackx`, por exemplo). Uma camada que falhar é registrada e não
   derruba as outras.
5. **Fecha com uma tabela-resumo** — instalada, estado antes, ação tomada, artefato gerado — e
   uma linha dizendo o que mudou: as camadas mapeadas passam a valer de verdade para `sprintx`,
   `runx` e `mergex` na próxima vez que alguém trabalhar no projeto.

> **Onde ele vive.** `nucleo/commands/onboarding.md` neste repositório — copiado sempre para
> `commands/` na raiz de todo plugin montado, junto com as skills selecionadas, do mesmo jeito
> que o resto do `nucleo/` viaja por cópia. Por isso `/expx:onboarding` está disponível mesmo
> que você não tenha escolhido nenhuma camada de mapeamento: nesse caso ele só avisa, em uma
> linha, que não há nada para orquestrar.

---

## Instalar a partir da release

O `expxdev` publicado no npm é de outro autor: rodá-lo pelo `npx` instala o CLI dele, não o deste
repositório. A linha AxisGov não executa `npm publish`. Como o `dist/` não é versionado, use o
pacote certificado de uma GitHub Release SemVer explícita:

Requisitos para os comandos abaixo: Node ≥ 20.19.0, `git`, GitHub CLI (`gh`) autenticado e
`sha256sum` (Linux) ou `shasum` (macOS) para conferir o pacote antes de executá-lo.
A MergeX usa Git 2.36 ou mais novo para listar e remover worktrees, e `perl` com `Digest::SHA` para
a dispensa por hash. Sem eles, nada quebra: a worktree fica, e a varredura de segredo roda completa.

```bash
gh release download v0.14.39 -R AxisGov/expxdev -D ~/expx-cli/v0.14.39 &&
(
  cd ~/expx-cli/v0.14.39 || exit 1
  if command -v sha256sum >/dev/null 2>&1; then
    sha256sum -c expxdev-0.14.39.tgz.sha256
  else
    shasum -a 256 -c expxdev-0.14.39.tgz.sha256
  fi
) &&
npm install -g ~/expx-cli/v0.14.39/expxdev-0.14.39.tgz &&
expx init --skills buildx,mergex,sprintx --harness claude --yes
```

O `npm install -g` do pacote conferido põe o `expx` no PATH, e é ele que os exemplos deste README
e das skills usam (`expx init`, `expx update`, `expx doctor`). Para rodar uma vez, sem instalar,
troque as duas últimas linhas por
`npx --yes --package ~/expx-cli/v0.14.39/expxdev-0.14.39.tgz expx init --skills buildx,mergex,sprintx --harness claude --yes`.
Atualizar o CLI é baixar a release nova e repetir o `npm install -g`.

- Merge ou push comum em `main` apenas valida testes e build; não publica.
- A release exige **Actions → Release CLI → Run workflow**, versão SemVer e SHA completo da
  `main` cujos workflows `CI` e `proveniencia` estejam verdes.
- O preflight recusa divergência entre `package.json`, `package-lock.json` e metadata do tarball,
  bem como tag ou release já existente. O pacote é gerado duas vezes e os hashes devem coincidir.
- Cada release certifica um commit de cada skill: atualizar o `certificado` no catálogo (com a
  tabela de `docs/expx-cli/base/10-proveniencia-skills.md` e, para SprintX e MergeX, os
  fixtures da bancada) é um PR no `expxdev`. A preparação da release confere que cada
  certificado está na `main` da skill (`scripts/ci/test-certificados.sh`) e que o `init`
  instala exatamente esses commits (`scripts/ci/test-distribuicao-sem-segredo.sh`).
- Para disparar o workflow explícito pela CLI, rode
  `bash scripts/liberar-versao.sh 0.14.39 <sha-completo>`. O script não cria tag local e não
  publica no npm.

### Histórico de versões

- `0.7.0` é a versão interna histórica das releases AxisGov `cli-<sha7>`, que permanecem
  imutáveis — inclusive `cli-54520c5`.
- `expxdev@0.9.0` no npm pertence à distribuição anterior.
- `0.10.0` inicia a linha AxisGov pós-otimização e correção de proveniência.
- `0.11.0` incorpora o grafo operacional e sincroniza os fontes finais dos forks com os
  repositórios de Thulio, preservando as diferenças AxisGov.
- `0.11.1` corrige as dependências vulneráveis e migra o runtime das GitHub Actions oficiais
  para Node.js 24, mantém Node.js 20.19 como piso suportado pelo produto e elimina as colisões
  de agentes na instalação simultânea das nove skills.
- `0.12.0` acrescenta ao painel a linha do tempo do rastro e mostra, sem assumir valor
  histórico, a configuração atual de modelo e esforço dos agentes instalados.
- `0.12.1` corrige o portão de revisão, isola snapshots e travas operacionais e consolida
  MemoX e ProdX nos forks AxisGov, com os candidatos certificados de SprintX e MergeX
  atualizados para os commits revisados.
- `0.12.2` registra no rastro o modelo e o esforço do executor, sem atribuir configuração
  Claude a outro harness, coloca entre aspas os hooks do MemoX, restringe `--arquivos` da
  revisão à raiz do projeto, instala a ponte de hooks da RunX no OpenCode e certifica a
  SprintX com os escritores próprios atualizados e a bancada instalada corrigida.
- `0.12.3` corrige a dependência `zod` (GHSA-mrhx-c7xc-m3w5), aplica a orquestração
  multimodelo no Claude quando o projeto a declara, leva à distribuição as correções P1 que o
  Login aplicou na cópia instalada, faz o `update <skill>` deixar as outras skills no commit
  travado, deixa de criar backup do `settings.json` versionado e certifica SprintX e MergeX
  nos commits revisados.
- `0.12.4` traz a correção do E7 que a `0.12.3` anunciou e não incluiu (DM-270), tira os falsos
  positivos do `sem-segredo` no commit do update, grava o marketplace do projeto pelo caminho
  relativo e certifica SprintX e MergeX com os achados do Login.
- `0.12.5` traz os achados do conselhos #208 e #210 e do login#30: varredura de segredo no
  `pre-push`, `sem-segredo` endurecido, SprintX no fatiamento v3, correções na MemoX, RunX,
  LegadoX, StackX e BuildX, o registro do plugin numa worktree pelo checkout principal e o
  executor observado no rastro.
- `0.12.6` corrige o bloqueio da `0.12.5`: a distribuição passa pela varredura de segredo que ela
  instala (exemplos da MergeX como placeholders, suíte de teste dos hooks fora do projeto,
  referência de código fora da regra de credencial, template da BuildX corrigido), com um portão
  na release.
- `0.12.7` traz os achados da instalação da `0.12.6` no katosmv/login#34: regra de credencial mais
  larga na MergeX, auditoria da SprintX mais estrita no item 10, seed da BuildX só com
  `--demonstracao`, e a SprintX gravando só o executor observado no rastro (H10). Registra também
  a integridade final dos agentes de aprovação (F3c).
- `0.12.8` fecha os achados de segredo do conselhos#211 que seguiam abertos: senha de URL com `:`,
  `=` ou `@` no meio, valor sem aspa com `:`, e o pre-push lendo cada commit uma vez.
- `0.12.9` corrige o "task não está no plano" do katosmv/login na `0.12.7`: sob `pipefail`, a
  SprintX deixa de usar `grep -q` e `head` depois de produtor grande. Registra também o limite
  de migração da varredura de segredo e a reversão da DM-286 na MergeX.
- `0.12.10` fixa no catálogo o commit certificado de cada skill: o `init` e o `update` instalam
  esse commit, e não o topo da `main`, e o SessionStart roda o CLI da última release. Traz também
  os achados das instalações da `0.12.9` no katosmv/login#41 e no conselhos#216 e #217.
- `0.12.11` faz o repositório-fonte do CLI parar de se atualizar sozinho e de trocar o plugin
  global. Projetos consumidores não mudam.
- `0.12.12` fecha a corrida na trava do SessionStart, atesta o `dist/` do cache, confere o lock
  antes de cache e rede e descarta carimbo do futuro no lembrete.
- `0.12.13` certifica a ProdX com a máquina de estados e os ordinais da triagem corrigidos.
- `0.12.14` certifica a MergeX com a dispensa por hash de custo constante, a remoção da worktree
  entregue e a guarda de `pipefail`, e a SprintX com a Regra 21 completa.
- `0.12.15` certifica a MergeX e a SprintX com os achados do Conselhos: a evidência de revisão na
  reconciliação de base, o plano lido só no frontmatter e link fora da leitura rápida; e o
  SessionStart passa a ignorar tag local que o remoto não tem.
- `0.12.16` faz a runx funcionar ao lado da SprintX e pelo `expx init`: o plano da ocorrência é
  dela, os comandos das referências acham os hooks, os hooks não deixam `.pyc`, e a MergeX aceita o
  id curto da ocorrência. A branch nasce sem rastrear a base.
- `0.12.17` fecha a perda silenciosa no `--acrescentar`, as formas de `git clean` que não barravam e
  o destino do worktree, e o `revisar` passa a remover o snapshot deixado por um processo morto.
- `0.12.18` corrige duas regressões da `0.12.17`: o `revisar` só remove snapshot com `dono` válido, e
  a SprintX e a runx param e perguntam diante de worktree `prunable`, que pode ter sido movido.
- `0.12.19` dá caminho oficial ao fechamento da runx depois do merge: o E5 prova o merge no serviço e
  abre uma branch própria, só com os documentos, sem exceção no portão.
- `0.12.20` corrige o fechamento da runx: `branch_base` em todas as formas do E0, comando de qualquer
  pasta e a marca de quem venceu. O contrato registra que a CLI varia entre rodadas.
- `0.13.0` passa a observar a chamada de cada agente gerenciado: quem rodou, em que modelo, como terminou
  e se saiu da política. Os agentes de aprovação vão para o primeiro plano. Nada é recusado ainda.
- `0.13.1` corrige o que a 0.13.0 deixou no consumidor: o `update` entrega CLI nova com as skills em
  dia, e o `init` com a política ligada funciona com as nove skills, que agora declaram a classe dos
  agentes. Os comandos de rastro da runx rodam de subpasta.
- `0.13.2` faz o SessionStart só avisar, sem nunca aplicar, deixa de usar o `claude` do Windows no
  WSL, e certifica as buscas da designx como chamadas de Grep e Glob e a auditoria da SprintX com um
  achado por defeito de teste.
- `0.13.3` tira o falso positivo da V9 da MergeX com o merge de atualização da branch, aceita de novo
  na F5 da SprintX duas implementações erradas distintas da mesma task, leva o A9 da designx ao CSS,
  e recusa o cache Axis num ancestral do projeto.
- `0.13.4` leva o A9 da designx a `.js` e `.jsx` e à chave entre aspas do CSS-in-JS, exige
  `animation-iteration-count: 1` no reset global que protege animação, e faz a F5 da SprintX recusar o
  `[item 1]` sem task ao lado de um `fraco:ausente`.
- `0.13.5` faz a designx achar a cor hex solta em `.css`, `.scss` e no CSS-in-JS de `.ts`, e contar
  sombras e bordas separadamente, sem corte.
- `0.13.6` corrige o pre-push da MergeX na branch empilhada, faz os hooks da designx rodarem no Claude
  Code com o modo do `.expx/hooks.json`, e só conta a task do `[item 1]` da SprintX quando ela está solta.
- `0.13.7` persiste o merge do E9 e exige o terminal no E8 da MergeX, confere a ponta publicada da base
  no registro da reconciliação, mantém o envelope da invocação sem `claude` legível e traz o
  `--sem-registro` no `init` e no `update`.
- `0.13.8` leva a MergeX ao SHA-256 de ponta a ponta, confere o blob provado no `e9-merge`, aceita
  `core.autocrlf=true` no E9 e deixa de gravar `pr_estado` depois do merge na entrega por trabalho.
- `0.13.9` mede o SHA de `commits` da MergeX pelo formato do repositório da ENTREGA e fixa o pai do
  commit de método antes do `add` e a árvore logo depois.
- `0.13.10` faz o CI da MergeX barrar o PR cuja base não contém a base validada da entrega, consulta o
  servidor pela base sem ref remota no registro da reconciliação, e corrige o envelope da invocação
  (executor herdado e resolução perdida no rastro).
- `0.13.11` faz a `branch_base` em SHA valer sem rede no registro da reconciliação da MergeX, consulta a
  base por um remoto congelado, ignora o `PR_BASE_DO_PR` do shell no pre-push e confere a base do PR do
  E7 na ponta buscada.
- `0.13.12` faz a MemoX respeitar o `regressao_de` da causa raiz da runx, destrava a primeira
  reconciliação da MergeX quando a base foi trazida antes do E0, e leva a configuração da consulta da
  base para um arquivo, fora dos argumentos de processo.
- `0.13.13` faz a reconciliação da MergeX recusar quando qualquer chave da configuração congelada, ou
  o remoto da base, muda entre a consulta e a trava, e dá a busca da base com o refspec explícito,
  que funciona num clone `--single-branch`.
- `0.13.14` faz as recusas da reconciliação da MergeX sugerirem a busca no remoto certo: com o remoto
  da branch trocado, sem URL ou com `/` no nome.
- `0.13.15` fecha a F4 da orquestração: as skills declaram o `papel:` dos agentes, o `init` o projeta
  em `.expx/papeis.tsv`, e a integridade final e o primeiro plano decidem por ele, não pelo nome. Traz
  também a DM-327 da MergeX: nenhum braço da recusa da reconciliação sugere busca em remoto sem URL.
- `0.13.16` é a F5 da orquestração: o Detalhe do painel mostra, por invocação, a classe declarada, a
  resolução e o executor observado lado a lado, com a integridade final e a divergência destacada.
  Só o painel muda.
- `0.13.17` faz os leitores das projeções `.expx/papeis.tsv` e `.expx/orquestracao-rastro.tsv`
  recusarem o arquivo inteiro com um NUL em qualquer ponto, nos hooks em shell e no do envelope, que
  antes discordavam (conselhos#274).
- `0.13.18` faz cada leitor em shell dessas projeções abrir o arquivo uma vez só: a conferência do
  NUL e o parse leem os mesmos bytes, e a troca concorrente no meio da leitura não entra (login#69).
- `0.13.19` faz os hooks do núcleo acharem o trabalho já no planejamento da sprintx e no E1 da runx,
  e gravarem a ocorrência da runx pelo id do frontmatter, o mesmo do painel.
- `0.13.20` põe a revisão por task no E3 da runx e na F6 da sprintx, antes do commit da task, e
  faz o hook ler o `trabalho_id` com comentário YAML como o painel (conselhos, OC-2026-0009 e #283).
- `0.13.21` corrige o que a instalação da 0.13.20 achou no conselhos (#292): a OC nova não recebe mais
  os eventos de uma aberta que veio da `main`, e o comentário depois do `trabalho_id` é lido como no painel.
- `0.13.22` junta os achados do login#73 e do conselhos#293, a evidência da revisão no
  `task-so-fecha-verde`, a regra do modo subagente e o `expx sessao`, que imprime o comando de
  abertura da sessão principal na classe declarada do trabalho.
- `0.13.23` corrige o que a instalação da 0.13.22 achou no conselhos (#296) e no Login (#75): o
  `task-so-fecha-verde` lê o `status` e o id como o YAML, e o `criar` da sprintx não perde mais uma
  corrida.
- `0.13.24` corrige o que a instalação da 0.13.23 achou no conselhos (#298): o hook lê o `status`
  entre aspas, o CRLF e o tab, e um comentário não abre mais escalar em bloco.
- `0.13.25` corrige o que a 1ª prova real da revisão por task achou no Login: o arquivo declarado
  e não alterado fica `sem-alteracao` (antes, `incompleta:faltante`), não se revisa de novo depois de
  um `rejeitar` que sai `ok`, e o "lock não atualizado" é falso positivo conhecido.
- `0.13.26` não conta código só movido como linha alterada, deixa a runx e a sprintx rodarem como
  subagente isolado do Claude Code e corrige o que a instalação da 0.13.24 achou no Login (#77).
- `0.13.27` corrige o que a instalação da 0.13.26 achou no Login (#78): o `rejeitar` recusa a evidência
  desatualizada, e a retomada na worktree do agente grava o caminho real.
- `0.14.0` escala a revisão por task para o Codex quando a CodeAnt está fora (evidência v3), fecha a corrida
  do `rejeitar` (login#79) e faz a runx parar quando o pedido nomeia uma base (conselhos#312).
- `0.14.1` tira o gancho de teste que trocava o Codex no núcleo instalado (conselhos#315), grava o executável que
  revisou e passa à `derivacao: 3`, que não lê arquivo fora da task.
- `0.14.2` põe a mensagem do Codex na identidade do achado: dois defeitos na mesma linha, com mensagens diferentes, não colidem mais (login#81).
- `0.14.3` tira do ambiente do Codex o que injeta código (`LD_*`, `DYLD_*`, `GIT_*`, `BASH_ENV`...; login#83), e a
  runx e a sprintx refazem testes e revisão quando um arquivo muda durante a revisão (runx#27).
- `0.14.4` tira o npm e o Yarn do ambiente do Codex, leva o bit de executável ao snapshot e dá `blob-ilegivel`
  no lugar do `L2` quando o git não lê o blob (conselhos#315 e #316).
- `0.14.5` não deixa o link simbólico chegar executável ao snapshot (login#85) e declara o limite da mudança de
  modo depois do `revisar` (conselhos#315).
- `0.14.6` lê com `/` os caminhos que a CLI do CodeAnt escreve com `\` no Windows: o 403 em todo lote volta a
  escalar para o Codex, e a reconciliação aceita a revisão (conselhos-municipais-91).
- `0.14.7` grava a plataforma na evidência, para a do Windows conferir fora dele (login#88). Traz as skills com
  os bytes do commit e mantém no `.gitattributes` o bloco que tira os arquivos instalados da conversão de fim de
  linha (conselhos-municipais, Windows).
- `0.14.8` remove do projeto as cópias antigas dos comandos em `.claude/commands/` quando são versões que o fork
  publicou, tira do CLI e das skills o `npx` do pacote `expxdev` (o do npm é do upstream), e certifica a MergeX (escopo do
  portão por sprint e checkpoint `e0-abertura`), a SprintX (o teto da F6 não se amplia) e a BuildX
  (conselhos-municipais, onda 2).
- `0.14.9` certifica a MergeX com os achados do CodeAnt no login#93 (V11 e V12 no planejamento, link em `sprint-NN`,
  `e0-abertura` sem abertura, trailers fora do bloco), a parada do E0 com `core.hooksPath` no dispositivo nulo e o
  aviso do `por_sprint` sem PR de planejamento, e a SprintX com a migração do plano legado no `defeito_de_plano`
  (conselhos-municipais).
- `0.14.10` torna opcional o PR de planejamento na entrega por sprint, tira dos hooks de aviso da SprintX e da RunX
  os caminhos que não são do projeto (85% dos avisos no conselhos) e certifica os achados do CodeAnt no login#95
  (escopo por link, base `~`, recusa terminal relida sob a trava, comandos com caminho).
- `0.14.11` certifica a MergeX com a remoção da worktree entregue que só tem `dist/` e `coverage/` ignorados, e a
  parada que lista o que se perderia (login).
- `0.14.12` certifica a MergeX e a SprintX com os achados do CodeAnt no conselhos#346 (pre-push no
  dispositivo nulo, e0-abertura sem ENTREGA.md em HEAD, trava da F6 que não se monta, links simbólicos nos hooks).
- `0.14.13` certifica a MergeX e a SprintX com os achados do CodeAnt no conselhos#350 e as travas com dono
  exclusivo (o `mkdir` do uutils, no Ubuntu 26.04, não exclui).
- `0.14.14` certifica a MergeX e a SprintX com os achados do conselhos#354 e do login#100, o pre-push que
  guardava o caminho absoluto da worktree e as travas restantes com dono exclusivo.
- `0.14.15` certifica a MergeX e a SprintX com os achados do conselhos#356, do sprintx#89 e do login#101:
  a trava que não fica órfã quando o PID não se escreve e o `docs/eventos/` real que sai junto com a worktree.
- `0.14.16` certifica a MergeX e a SprintX com o `--remover` que tira a casca de junctions que o Git for
  Windows deixa depois de remover a worktree (relato do login) e os achados do conselhos#360, entre eles a
  trava da rotação do rastro no núcleo.
- `0.14.17` certifica a MergeX e a SprintX com os achados do conselhos#361 e do mergex#107: o `--remover`
  que não tira a worktree onde mora o `core.hooksPath` e a trava da entrega que não fica órfã com sinal.
- `0.14.18` certifica a MergeX e a SprintX com o relato do conselhos#359 (o merge do plano anterior ao E0
  não trava o registro da reconciliação) e os achados do conselhos#365.
- `0.14.19` certifica a MergeX com o achado do conselhos#368: o registro da reconciliação também acha a
  abertura da primeira sprint reancorada depois do PR de planejamento.
- `0.14.20` certifica a MergeX e a SprintX com os achados do conselhos#371 e o relato do conselhos#367:
  a V9 desconta o merge da main que só repete o PR fechado, e um sinal no registro de predecessores
  nunca sai como sucesso.
- `0.14.21` certifica a MergeX com os achados do conselhos#373: o sinal que mata o `mkdir` não deixa a
  trava do ENTREGA.md órfã, e o histórico truncado na busca da abertura para o registro.
- `0.14.22` certifica a MergeX com o relato da Onda 5 do conselhos: o registro de um merge aceita o
  arquivo da pasta do próprio trabalho que veio da feature sem mudança e que a base não tocou (DM-345).
- `0.14.23` traz a revisão retroativa pedida pela Onda 4 do conselhos: o núcleo revisa, depois do
  fechamento, os commits já registrados de uma task (`revisar --retroativa --commits`), e a MergeX
  grava essa revisão num commit só de evidências que a V12 confere (DM-346). No Windows, o Codex da
  revisão passa a receber o `windows.sandbox` da configuração do usuário.
- `0.14.24` certifica a MergeX com o relato da Onda 5 do conselhos: na verificação da reconciliação
  de base, o caminho que voltou a ser igual à base atual, em conteúdo e modo, sai da cobertura sem
  reprovar (DM-347).
- `0.14.25` torna a revisão retroativa mais estrita (a árvore do commit criado é a provada, e o
  commit só traz evidências), dá evidência à task que só toca caminhos excluídos e certifica a
  MergeX com o registro do planejamento externo na entrega por trabalho (DM-348).
- `0.14.26` certifica a MergeX com o `e9-merge` que aceita o registro do planejamento externo
  (DM-349) e com o `registrar-atencao.sh`, que grava a atenção do E3, a faixa por arquivo e o
  diff real no `ENTREGA.md` (DM-350).
- `0.14.27` corrige a revisão retroativa (a evidência antiga da task sai de `arquivos`), tira
  `docs/manutencao/` da revisão por task e certifica a SprintX com o `sessao_ambigua` que só avisa
  em modo `aviso` (DS-236).
- `0.14.28` certifica a MergeX com o registro do merge de entrega que não é da runx: o
  `fechamento-pos-merge.sh --trabalho <id>` grava `POS-MERGE.md` numa branch própria, sem tocar o
  `ENTREGA.md` (DM-351).
- `0.14.29` certifica a MergeX com o `--pr` do registro depois do merge, para PR aberto fora do
  fluxo (DM-352), e corrige textos da SprintX e da RunX.
- `0.14.39` certifica a MergeX da DM-364: a V9 aceita a entrega por sprint reconciliada
  na sprint 01 sem PR de planejamento, antes de qualquer PR fechado.
- `0.14.38` certifica a MergeX e a SprintX dos achados do conselhos#445: o commit-por-task
  segue --git-dir/--work-tree, e a DS-242 dá a ordem completa da base.
- `0.14.37` certifica a MergeX do falso positivo do pre-push no merge de integração: o merge
  é varrido só pelas linhas novas em relação a todos os pais.
- `0.14.36` certifica a MergeX e a SprintX do caso da predecessora sem PR: o hook de commit
  enxerga `git -C`/`-c` e as demais opções globais, e a sprint sem PR tem rota de sucessor pela base.
- `0.14.35` certifica a MergeX e a SprintX da segunda triagem do conselhos#414: hook e V2
  leem igual a lista em fluxo, a cerquilha entre aspas e a plataforma desconhecida.
- `0.14.34` certifica a MergeX e a SprintX da triagem do conselhos#414: a lista de ambiente
  alterada na entrega aparece no AVISO e a revisão da task sem arquivos entra no histórico.
- `0.14.33` certifica a MergeX e a SprintX que leem o id de task e o caminho de `suite_falhas`
  entre aspas, e o painel que relê a lista de falhas de ambiente quando ela muda.
- `0.14.32` certifica a MergeX em que a task com `cria: []` e `altera: []` explícitos dispensa
  commit na V11 e a suíte vermelha só por ambiente listado vira aviso na V2, a SprintX com o mesmo
  contrato e o painel que deixa de acusar essa task.
- `0.14.31` certifica a MergeX em que, sem `cygpath`, o caminho `F:/` segue relativo como o Git do
  Linux o lê, e a SprintX em que a escrita do rastro que falha no meio é desfeita; o site passa a
  dizer que o `npx` não deixa o `expx` no `PATH`.
- `0.14.30` certifica a MergeX com o registro que aceita o rebase merge provado pelo serviço,
  recusa PR de fork (DM-353) e lê o caminho `F:/` no `sem-segredo` (DM-354), e corrige um texto
  da SprintX.

Consulte [`CHANGELOG.md`](CHANGELOG.md).

---

## Versão, lock e atualização

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/lock-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/lock-light.svg">
  <img alt="Instalacao travada por lock; atualizacao explicita que nunca sobrescreve trabalho local" src="https://raw.githubusercontent.com/AxisGov/expxdev/main/.github/assets/lock-light.svg" width="100%">
</picture>

O `expx-lock.json` guarda, por skill: o repositório, a referência resolvida, se ela está
travada em versão publicada, o commit exato, a data e **o hash de cada arquivo**. É esse
último campo que permite detectar modificação local sem consultar a rede.

### O que o `update` faz

1. Descobre a versão alvo de cada skill instalada
2. Compara com o lock — skill já em dia é reportada e **não é tocada**
3. **Detecta modificação local**: se os arquivos divergirem do lock, não sobrescreve
4. Mostra o resumo por skill: versão atual, versão nova, e o que mudou
5. Bloqueia skill que exija uma versão de `expx-schema` maior que a suportada
6. Pede confirmação e aplica
7. Remonta o plugin do zero, reescreve o lock e valida

| Flag | Efeito |
|---|---|
| *(sem argumento)* | Atualiza todas as skills instaladas |
| `<skill...>` | Atualiza apenas as nomeadas |
| `--check` | Só mostra o que mudaria, não aplica nada |
| `--to <ref>` | Fixa uma skill numa tag ou commit específico — exige nomear exatamente uma skill |
| `--yes` / `--sim` | Aplica sem exigir terminal interativo |
| `--json` | Só com `--check`: um objeto JSON numa linha, com as chaves `ok`, `pendente`, `pendencias` e `bloqueadas`, que o SessionStart lê |
| `--sem-registro` | Não roda nenhum `claude plugin ...`: grava tudo e sai pelo resultado da atualização, com um aviso de que o Claude Code pode seguir com a cópia anterior em cache até o registro. Vale também no `init` |

> **CLI nova, skills em dia.** O plugin e os hooks do núcleo vêm da CLI. Com o lock gravado
> por uma CLI anterior, o `update` remonta a instalação com as mesmas skills, nos mesmos
> commits, mesmo que todas estejam em dia, e o `doctor` avisa `instalacao-de-cli-anterior`
> até isso acontecer. Até a 0.13.0, o `update` dizia `em dia` e não entregava o núcleo novo:
> nessas versões, use `expx init` com as skills do lock.

> **Comandos antigos em `.claude/commands/` (0.14.8).** Projetos que copiaram à mão a pasta
> `.claude/` das skills, antes do `expxdev`, guardam comandos sem prefixo que rodam o texto antigo
> (`/mergex-check` com 11 verificações, enquanto `/expx:mergex-check` tem 12). Com o harness
> `claude`, o `init` e o `update` removem cada um desses arquivos quando o homônimo está no plugin
> **e** o conteúdo é uma versão que o fork AxisGov publicou daquele comando (um manifesto embarcado
> no CLI, gerado por `scripts/comandos-legados.sh`), e só depois de a instalação terminar. A saída
> diz `removido: ...; desfaca com git restore -- ...`. Conteúdo editado fica, com o aviso
> `mantido: ...`. O comando sem homônimo no plugin é da pessoa e nunca é tocado. O lock não
> autoriza essa remoção: ele é editável.

A aplicação **remonta o plugin do zero** com a seleção inteira do lock, em vez de editar a
árvore montada. É mais lento e é de propósito: editar no lugar deixa arquivo órfão quando uma
skill encolhe entre versões.

> `--latest` é aceito pelo parser mas **não altera o comportamento**: o alvo continua sendo o
> commit certificado por esta versão do CLI. Os hooks instalados antes da 0.12.10 chamam
> `update --latest --yes` e seguem, assim, o catálogo.

> **Certificado, normalização e recuo.** O `update` compara o commit instalado com o
> certificado. Já no certificado, com um lock de antes dele (`main` não travada, ou uma tag), só
> o lock é regravado ("normalizacao pendente"), sem remontar a árvore. Instalado adiante do
> certificado (o topo da `main` antes da release), a skill **recua** para ele, e a saída diz
> "recuo para o certificado" e quantas mudanças desfaz.

> **SessionStart só avisa (0.13.2).** O hook roda o `expx update --check --json` do CLI da
> **última release** do `expxdev`, nunca a ponta da `main`, e diz o que há a instalar; nada é
> aplicado. A instalação é sempre o `expx update --yes` de quem vai commitar o resultado. Até a
> 0.13.1, o hook aplicava sozinho, e ele continua assim no projeto até a 0.13.2 ser instalada.

> **Rollback.** Como `.expx/` é commitado, desfazer uma atualização é revertê-lo pelo
> versionador (`git checkout -- .expx`). O `update` diz isso em toda execução que aplica.

> **O commit da atualização e a varredura de segredo.** Quem julga o commit que instala a versão
> nova é o hook `sem-segredo` da versão **antiga** (um hook do agente, `PreToolUse`), ainda
> instalado. Quando a tabela de segredo mudou entre as duas versões, ele pode acusar arquivos que
> a própria instalação escreve. Foi o caso da migração da 0.12.5 para a 0.12.8 no
> katosmv/conselhos-municipais: 38 achados, todos em arquivos do framework, e nenhum com a tabela
> nova. A exceção é estrita e vale só para essa situação:
>
> 1. depois do `expx update`, `git add -A`; `git diff` vazio (nada fora do índice, então o disco é
>    o que vai no commit); `git status` mostra **apenas** os arquivos que o `expx update` escreveu;
>    e o hash de cada um bate com o que o `.expx/expx-lock.json` registra (`expx doctor` sem
>    divergência);
> 2. a tabela da versão nova, já instalada, não acusa nada nesse diff.
>
> Se tudo confere, o commit é feito à mão, fora do agente: ele não passa pelo `sem-segredo`
> antigo, e o `--no-verify` não muda nada nesse caso. Não altere `.expx/hooks.json` e **não use
> `git push --no-verify`**: o `pre-push` da versão nova continua varrendo o que o push publica, e é
> ele o controle efetivo. Qualquer arquivo, alteração ou achado fora do conjunto esperado
> interrompe o procedimento. Não o classifique como inofensivo nem como segredo por exclusão:
> investigue antes de commitar. O lock prova que o arquivo é o instalado, não que o conteúdo seja
> inofensivo.

### Fim de linha no Windows

O lock guarda o hash dos **bytes** de cada arquivo instalado. Um checkout com `core.autocrlf=true`, o
padrão do Git para Windows, converte esses arquivos para CRLF. O hash deixa de bater, o `update`
recusa "modificacao local" e o `doctor` acusa artefato alterado, sem que ninguém tenha mexido em
nada. Desde a 0.14.7:

- a busca das skills traz os bytes do commit, qualquer que seja a config global do git. Antes, o
  `update` no Windows gravava no lock o hash das cópias em CRLF, e o projeto, commitado em LF, dava
  "modificacao local" em qualquer outra máquina;
- o `init` e o `update` mantêm no `.gitattributes` da raiz um bloco entre `# >>> expx` e `# <<< expx`
  que marca `-text` nas pastas que o expx escreve (`.expx/`, `.claude/skills/`, `.claude/hooks/`,
  `.claude/agents/`, `.opencode/commands/`, `.opencode/plugins/`, `.codex/hooks/`). Sem conversão, o
  que está no commit é o que chega ao disco, em qualquer máquina. As regras fora do bloco são suas e
  ficam onde estão; o lock trava o hash do bloco, e o `doctor` acusa `gitattributes-sem-bloco`.

**Migração de um checkout que já está em CRLF.** O `update` recusa e diz que a modificação é **só de
fim de linha**. Para sair dela:

1. traga o bloco: faça o `expx update` num clone em que o checkout não converte (WSL, Linux ou
   macOS), commite e integre; ou copie o bloco do `.gitattributes` de um projeto já na 0.14.7 e
   commite;
2. no checkout do Windows, depois do `git pull`, os arquivos instalados aparecem modificados no
   `git status`. Confira que nada além do fim de linha mudou, por exemplo com
   `git diff --ignore-cr-at-eol --stat -- .expx .claude .opencode .codex`, e restaure-os:
   `git restore -- .expx .claude/skills .claude/hooks .claude/agents .opencode/commands .opencode/plugins .codex/hooks`,
   só com as pastas que existem.
   O `git restore` descarta o que não foi commitado nesses caminhos, e a conferência do passo
   anterior é o que garante que só havia fim de linha.

---

## O que o `doctor` verifica

```bash
expx doctor
```

Trinta e sete verificações, cada uma com severidade e correção sugerida. Achado de severidade
`aviso` não derruba a saída; `erro` sim.

| Verificação | Severidade |
|---|---|
| `.gitignore` não ignora o `.expx/` | erro |
| `.expx/` existe | erro |
| lock legível | erro |
| lock não é de uma versão futura do CLI | erro |
| lock gravado por um CLI anterior: plugin e hooks do núcleo podem estar velhos | aviso |
| `plugin.json` válido | erro |
| `marketplace.json` válido | erro |
| skill do lock presente em disco | erro |
| nenhuma skill referencia caminho **fora da própria pasta** | erro |
| `.claude/settings.json` presente | erro |
| plugin habilitado no `settings.json` | erro |
| sem colisão de nome entre Claude Code e OpenCode | erro |
| nenhum arquivo instalado foi removido | erro |
| nenhum arquivo instalado foi alterado (hash de cada um) | erro |
| o próprio lock não foi adulterado | erro |
| as entradas de hook do `settings.json` são as que o lock travou | erro |
| o `.gitattributes` tem o bloco do expx que o lock travou (desde a 0.14.7); com o `.expx/` no índice do git e o bloco fora dele, aviso | erro |
| `.expx/hooks.json` presente quando o lock declara modos | erro |
| `.expx/hooks.json` é o composto que foi escrito | erro |
| hook instalado tem o motor da skill ao lado | erro |
| executável gerenciado **rastreado como `100644`** no índice do git | erro |
| executável gerenciado com `100755` no índice e **ainda não no `HEAD`** | erro |
| executável gerenciado **sem o bit de execução no disco** | erro |
| `.expx/fatiamento.json`, se existe, é válido para o leitor do núcleo | erro |
| `.expx/fatiamento.json` existe e o núcleo instalado tem o leitor | erro |
| nenhuma `FATIA_*` no ambiente (reservadas pela emenda de 2026-10-19) | erro |
| disco não divergiu do lock (modificação local) | aviso |
| skill travada em versão publicada | aviso |
| modo de um hook alterado localmente em `.expx/hooks.json` | aviso |
| consulta do modo commitado ao `HEAD` respondeu | aviso |
| rastro dentro do contrato `expx-eventos` | aviso |
| rastro sem chave não declarada | aviso |
| nenhuma integridade final de agente de aprovação divergente ou ausente no rastro | aviso |
| com a integridade final instalada, `docs/eventos/` ignorado pelo git e sem arquivo versionado | aviso |
| com a política de orquestração ativa, Claude Code em 2.1.310 ou superior | aviso |
| com a política de orquestração ativa, a versão do Claude Code legível no PATH | aviso |
| com a política de orquestração ativa, o hook do envelope da invocação instalado | aviso |

> **Os três achados de modo executável, e por que são três.** Os reparos são diferentes, e um
> reparo errado não conserta nada. `100644` no índice → `git update-index --chmod=+x`, com a
> lista exata na mensagem, rodado **por você** e commitado; `expx init` regrava o bit no disco
> mas **não** o modo versionado, e a mensagem diz isso. `100755` no índice e não no `HEAD` → o
> que falta é **commitar**: clone e `git worktree add` materializam a partir do `HEAD`, não do
> índice, e sem o commit a worktree nova continua nascendo 0644. Bit ausente no disco →
> `expx init`, e este só é cobrado onde a resposta é confiável: a raiz do projeto precisa provar
> que distingue executável de não executável, numa sonda de dois tempos escrita **ali** (nunca
> em `/tmp`, que pode estar em outro sistema de arquivos). Windows nativo e WSL/DrvFs reprovam a
> sonda e o disco não é cobrado — é assim que o falso positivo é evitado. A sonda só roda
> quando há candidato: no caminho saudável o `doctor` não escreve nada no seu projeto.
>
> Quando a consulta ao `HEAD` falha por motivo inesperado, o achado é **aviso**, não erro:
> acusar sem prova seria pior, e calar deixaria a verificação inconclusiva sem ninguém saber.

> **Por que "hook sem motor" é erro.** Todo caminho de falha dos hooks do memox termina em
> `exit 0`, de propósito: falha aberta nunca trava o prompt de quem está trabalhando. O preço é
> que uma instalação quebrada fica indistinguível de um projeto sem artefatos — silêncio dos
> dois lados. O `doctor` é o único lugar onde a diferença aparece.

> **Por que "caminho fora da própria pasta" importa.** Ao instalar, o Claude Code **copia** o
> plugin para `~/.claude/plugins/cache/<marketplace>/<plugin>/<versão>/`, e só a pasta do
> plugin vai junto. Qualquer `../` dentro de uma skill sai da árvore copiada e deixa de
> resolver — silenciosamente. O CLI recusa instalar uma skill assim, tanto no `init` quanto no
> `doctor`.

---

## O painel

```bash
expx panel
```

Lê a pasta `docs/` do projeto, descobre os trabalhos gravados pelas skills e mostra no
navegador o que foi planejado, o que aconteceu, o que está em execução, o que travou e o
histórico do que já foi entregue. O estado vem do frontmatter YAML sob o `expx-schema`;
a atividade e, quando presentes, os snapshots de modelo/esforço vêm do JSONL append-only sob
o `expx-eventos`. Sem snapshot, o fallback atual vem dos agentes instalados em
`.claude/agents/` somente quando o evento não identifica outro harness; sem correspondência confiável, o histórico
é exibido como indisponível.

**Somente leitura, e não só por convenção.** Qualquer requisição que não seja `GET` recebe
`405` com a mensagem `o painel e somente leitura`. O servidor escuta exclusivamente em
`127.0.0.1` — o host é constante no código, sem flag, opção ou variável de ambiente que mude
isso.

Ele observa os arquivos relevantes e atualiza sozinho: quando um deles muda, o navegador recebe
novo por websocket, sem recarregar a página. A cada mudança o projeto é **relido inteiro**, não
em pedaços — as regras de conformidade cruzam referências entre arquivos, e uma leitura parcial
produziria violação falsa.

O painel é uma **projeção descartável**, não outro motor do método:

- dependência e paralelismo pertencem ao plano escrito por `sprintx` ou `runx`;
- início, conclusão, bloqueio e agente pertencem ao rastro escrito pelas skills e hooks;
- modelo e esforço históricos pertencem ao evento; sem snapshot, o fallback atual só vale quando
  o evento não identifica outro harness e pertence ao agente materializado pelo `init`, já com o override do projeto;
  sem uma configuração compatível, o painel mostra o histórico como indisponível.

Se o painel for removido, nada da execução muda. Ele não reimplementa o orquestrador, não
escolhe qual agente roda e não acrescenta campos ao contrato dos nove projetos.

### O que ele reconhece

O painel não varre todo `.md` do projeto: procura **os nomes de arquivo do contrato** —
`ORQUESTRADOR.md`, `tasks.md`, `fases.md`, `sprint.md`, `01-CAUSA-RAIZ.md`, `QA.md`,
`tecnico.md`, `uso.md` e os demais. A razão é que muitos `.md` legítimos não têm frontmatter, e
varrer por extensão encheria a tela de "fora do schema" com ruído.

Um trabalho é uma pasta com `ORQUESTRADOR.md` de frontmatter válido — a regra é sobre o
conteúdo, não sobre o caminho. Pasta sem orquestrador é ignorada em silêncio.

Além do estado, o painel lê o índice da [`memox`](#a-memória-do-projeto), quando ele existe, e
o mostra na seção **Memória** — o que já se sabe sobre cada arquivo antes de alguém mexer nele.
Ele **não** observa `.expx/`: é lá que o índice é gravado, e observá-lo faria a reindexação
realimentar a recarga da tela sem dado novo nenhum.

No detalhe há também uma linha do tempo dos eventos válidos, incluindo fase, task, agente,
resultado e detalhe. Quando um evento registra `model` e `effort`, o painel mostra esse snapshot
ao lado da atividade e no nó da task. O gravador comum já emite as duas chaves; escritores próprios
das skills podem omiti-las e aparecem como **sem snapshot**. Nesse caso, a configuração instalada
atual só é fallback quando o evento não identifica outro harness; nos demais, o painel
informa **histórico indisponível**, sem atribuir a execução a outro runtime.

No detalhe de cada trabalho há o [grafo do plano](#o-grafo-do-plano), desenhado na própria
tela. Ele é **interativo**: passar o mouse num nó apaga tudo que não é vizinho dele, clicar
leva à linha da task no plano abaixo, `⌘`/`Ctrl` + rolagem aproxima, arrastar move, e os
filtros mostram só o que falta ou só o caminho crítico.

E é **vivo**: o painel já recebe o estado inteiro por websocket a cada gravação da skill, então
o grafo se redesenha sozinho quando o plano muda em disco — sem recarregar a página.

O bloco vem recolhido, **exceto** quando o plano tem defeito estrutural (ciclo, dependência
inexistente ou paralelismo que a estrutura não sustenta). Nesses casos abre expandido e o
cabeçalho diz o que procurar: é justamente quando o grafo é a resposta, e mantê-lo fechado
esconderia o único caso em que ele vale a tela.

### Ele também aponta violações do método

Além de mostrar o andamento, o painel confere o que leu contra as regras do método e lista o
que não bate:

| Violação | O que significa |
|---|---|
| `teste_ausente` | task sem teste de integração ou funcional declarado |
| `regressao_ausente` | ocorrência do tipo `bug` sem o teste que reproduz |
| `concluida_sem_verde` | task marcada como concluída sem a suíte verde |
| `paralela_com_dependencia` | task declarada paralelizável mas com dependência aberta |
| `sem_criterio_saida` | fase ou sprint sem critério de saída |
| `dependencia_inexistente` | task que depende de um id que não existe |
| `ciclo_dependencia` | duas ou mais tasks que se esperam em círculo |
| `estagio_incoerente` | estágio declarado que não combina com o estado dos arquivos |
| `bloqueio_antigo` | bloqueio parado há mais dias que o limite configurado |

A distinção importa e tem duas telas separadas:

- **Violação** — o painel *leu* o arquivo, e o conteúdo desobedece uma regra do método. Isso é
  um achado sobre o trabalho.
- **Rejeição** — o painel *não conseguiu* ler: sem frontmatter, YAML inválido, `kind`
  desconhecido, ou versão de schema mais nova que a suportada. Isso é um achado sobre o
  arquivo, e ele fica de fora do painel até ser corrigido.

Cada regra tem escopo estreito de propósito, porque violação falsa é pior que violação
ausente: regressão não é cobrada de trabalho da `sprintx` nem de ocorrência que não é bug, e
critério de saída não é exigido de fase que não o declara por não existir.

| Flag | Padrão | O que faz |
|---|---|---|
| `--porta <n>` | `4000` | porta do servidor local |
| `--dir <caminho>` | `./docs` | pasta de documentação a observar |
| `--no-open` | — | não abre o navegador |
| `--dias-bloqueio <n>` | `7` | dias a partir dos quais um bloqueio é antigo |

---

## A memória do projeto

Uma software house resolve o mesmo tipo de problema repetidamente. Bug de arredondamento numa
faixa de peso hoje; bug parecido no cálculo de comissão em três meses. Quem lembra do primeiro
resolve o segundo em vinte minutos — e quem não lembra não sabe que deveria perguntar.

A [`memox`](https://github.com/AxisGov/MemoX) resolve isso indexando o que as outras
skills já gravaram. Ela é um **índice invertido**, não uma busca semântica: a pergunta real não
é "o que é parecido com isto", é "quem já mexeu neste arquivo e por quê" — e isso é uma string
exata. Resposta de índice aponta artefato e data, então dá para abrir e conferir; recuperação
semântica erra em silêncio, devolvendo algo plausível com a mesma confiança do certo.

O índice fica em `.expx/memoria/indice.json`, é **local e gitignorado**, e se reconstrói do
zero a qualquer momento:

```bash
python3 .claude/skills/memox/assets/memox.py indexar
```

### O que o painel mostra

A seção **Memória** do painel lê esse índice e mostra quatro coisas:

| Seção | O que responde |
|---|---|
| **Arquivos de risco** | quais arquivos acumulam sinal, ordenados por **regressões**, depois reprovações de QA, depois número de trabalhos |
| **Regressões** | onde um trabalho reabriu o que outro já tinha alterado — com a evidência e os dois artefatos de origem |
| **Coincidências de arquivo** | vínculos que **não** viraram regressão, com o motivo |
| **Artefatos contaminados** | onde o memox detectou segredo, para você ir corrigir na origem |

A ordenação por regressão, e não por movimento, é deliberada: um arquivo central é tocado por
dezenas de trabalhos sem nunca ter falhado. Ordenar por contagem colocaria justamente ele no
topo, enterrando embaixo o arquivo que já quebrou duas vezes.

**Coincidência não vira regressão por parecer plausível.** Um vínculo só é registrado como
regressão quando as três condições valem juntas: um arquivo apontado pela causa raiz do
trabalho posterior está entre os que o anterior alterou; a ordem cronológica está estabelecida;
e a causa do posterior é **comprovada**, não hipótese. Faltando qualquer uma, o vínculo aparece
na tabela de coincidências com o motivo escrito — é isso que impede o sinal mais valioso do
índice de virar ruído.

**Esta seção não respeita o filtro de período**, ao contrário das demais. O valor do sinal é
justamente o antigo: um arquivo que regrediu há dois anos continua sendo um arquivo que regride.

### Quando não há índice

Este é o caso **comum**, não um erro: o índice é local e não vai para o repositório, então um
clone recém-feito não tem nenhum. A tela mostra o comando que o gera e não reclama de nada. O
painel nunca invoca o motor — ele é Python, roda fora do painel, e o painel é somente leitura.

Índice corrompido (lido no instante em que o motor o reescreve) ou gravado numa versão de
formato desconhecida cai no mesmo estado: a memória fica vazia, o resto do painel segue
funcionando. Degradar mostrando, nunca quebrar.

## Segurança e limites

- **Nunca pede nem armazena credencial.** Repositório privado usa a credencial de git já
  configurada na máquina.
- **Nunca escreve fora da raiz do projeto.**
- **Nunca escreve uma skill.** O CLI busca e empacota; jamais edita conteúdo de skill.
- **Escrita atômica.** A montagem acontece em pasta temporária e é trocada por `rename` ao
  final: se falhar no meio, o `.expx/` anterior permanece intacto.
- **O painel é somente leitura**, e escuta apenas em `127.0.0.1`.
- Toda escrita destrutiva pede confirmação, com flag para pular em ambiente não interativo.

---

## Desenvolvimento

```bash
npm install
npm test          # sem acesso à rede, em nenhum teste
npm run typecheck
npm run build
```

TypeScript strict + ESM, Node ≥ 20.19, Vitest em quatro projetos (`servidor`, `watch-ink`, `cli`, `ui`). A
suíte roda contra repositórios git locais criados em tempo de teste — nenhum teste depende de
rede nem do estado do GitHub.

Arquitetura em camadas isoladas, uma pasta por responsabilidade. **Nenhuma regra de negócio
vive no código de linha de comando:**

```
src/
  nucleo/     catálogo das skills, resolução de versão, busca, layout, lock, integridade
  plugin/     montagem do plugin e dos manifestos, com escrita atômica
  harness/    configuração de Claude Code e OpenCode, merge de settings, backup
  doctor/     os verificadores e o efeito de cada achado
  update/     comparação com o lock, detecção de modificação local, compatibilidade de schema
  parser/     leitura do expx-schema e expx-eventos — frontmatter, JSONL, descoberta,
              conformidade e índice da memox, sempre com falha aberta
  servidor/   projeções do painel: HTTP, websocket, rastro e configuração instalada
              dos agentes (somente leitura)
  cli/        linha de comando: roteamento de subcomando, flags e seleção interativa
ui/           a interface do painel (React + Vite)
docs/contrato/  os dois contratos compartilhados pelas nove skills
```

Este projeto foi planejado e executado com o próprio método — o plano completo, a base de
conhecimento e as decisões estão em [`docs/expx-cli/`](docs/expx-cli/), e a integração da
memória em [`docs/memox-painel/`](docs/memox-painel/).

---

## Licença

MIT

---

<div align="center">
<sub>Parte do método <strong>Expx</strong> ·
expxdev ·
<a href="https://github.com/AxisGov/sprintx">sprintx</a> ·
<a href="https://github.com/AxisGov/runx">runx</a> ·
<a href="https://github.com/AxisGov/legadox">legadox</a> ·
<a href="https://github.com/AxisGov/stackx">stackx</a> ·
<a href="https://github.com/AxisGov/mergex">mergex</a> ·
<a href="https://github.com/AxisGov/MemoX">memox</a> ·
<a href="https://github.com/AxisGov/prodx">prodx</a> ·
<a href="https://github.com/AxisGov/buildx">buildx</a> ·
<a href="https://github.com/AxisGov/designx">designx</a></sub>
</div>
