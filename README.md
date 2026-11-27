# Pulso — Planejamento de Produto

**Trabalho da disciplina Fundamentos de Gestão de Projetos** — Faculdade de Tecnologia Rocketseat / UniFECAF
*Do Problema ao Produto: Planejamento de um Produto Digital com IA, MVP e Roadmap*
Paulo Henrique de Oliveira · novembro de 2026

---

## Links da entrega

| O quê | Onde |
|---|---|
| **Parte teórica** (itens 1.1 a 1.6, ABNT) | https://docs.google.com/document/d/1kyjHY57vmSssNtIL4K1YIFGwLJHI6tXIwmIMNYr9-CE/edit |
| **Artefatos da parte prática** (Notion, público) | https://vast-nation-404.notion.site/Pulso-Planejamento-de-Produto-425713d213aa816586abcbc26ffa626a |
| **Prints dos artefatos** | Apêndice A do documento acima |

---

## O caso

Um startup studio está incubando um produto digital apoiado em IA generativa para um cliente de
SaaS B2B. O time interno de atendimento acumula um volume enorme de interações — tickets, chats e
e-mails — e não consegue priorizar temas críticos nem gerar planos de ação rápidos.

Meu papel no trabalho é de Product Manager. O enunciado pede explicitamente para **planejar, não
construir**: por isso não há código, protótipo nem telas aqui.

## O produto: Pulso

O gestor carrega o histórico de atendimento. O Pulso agrupa as interações em temas recorrentes,
pontua cada tema por impacto no negócio e entrega um painel semanal com os temas críticos e um
plano de ação para cada um.

---

## A lógica do planejamento

Tudo neste trabalho decorre de **uma decisão**, e é por ela que recomendo começar a leitura:

> **A IA não fala com o cliente. Ela lê o passado e pauta a reunião do time.**

Chatbot de atendimento é mercado saturado, erra na frente do cliente final e leva meses para
provar valor. Copiloto de decisão para o gestor é barato de validar, erra em ambiente controlado e
mostra valor na primeira semana.

Dessa decisão saíram, em cadeia:

1. **O recorte de público** — gestores de CS em SaaS B2B de 50 a 500 funcionários, acima de 2.000
   interações/mês. Quem tem menos volume lê tudo e não tem o problema; quem tem mais já tem time
   de dados.
2. **O MVP** — se o produto é um copiloto de decisão, o valor está em *ver o tema certo e saber o
   que fazer*. Entrou só o que serve a isso.
3. **Os riscos** — a maior parte deles é sobre confiança no agrupamento, não sobre o modelo.
4. **A posição competitiva** — a base de temas corrigidos por gestores reais é o ativo que não se
   copia com código.

### As duas decisões que eu defenderia primeiro

**CSV em vez de integração por API.** Integração são semanas de trabalho e depende da aprovação do
TI do cliente. O CSV põe o produto na frente do gestor em dias. O que está em teste é se o painel
muda a decisão do time — não se o dado entra sozinho.

**Revisão humana como obrigatória, e não como refinamento futuro.** Nenhum agrupamento automático
acerta sempre. Um tema errado visível no painel, sem como corrigir, derruba a credibilidade do
produto inteiro na primeira reunião.

---

## Como interpretar cada artefato

### 1 · Lean Canvas
Os nove blocos na página do Notion. Leia na ordem numerada (1 Problema → 9 Vantagem injusta), que
é a ordem de preenchimento do Lean Canvas, e não a ordem visual da esquerda para a direita.
**O que olhar:** o bloco 1 traz as *alternativas existentes* — é contra elas que o produto compete
de verdade, não contra outro software.

### 2 · Documento de MVP
Base do Notion com 13 linhas. As sete **F1 a F7** entram no produto; as seis **X1 a X6** ficam
fora, de propósito.
**O que olhar:** a coluna *Justificativa* das linhas X. O que ficou de fora é metade do argumento
de priorização — e X3 (chatbot) está fora por decisão estratégica, não por falta de tempo.
A coluna *Critério de aceitação* é verificável em todas as linhas: nenhum critério diz "funciona
bem".

### 3 · Roadmap
Quatro fases em linha do tempo, do marco zero em 30/11/2026 até meados de 2027.
**O que olhar:** a coluna *Critério para avançar*. O roadmap não é um calendário — nenhuma fase
começa porque a anterior acabou no prazo, e sim porque uma evidência numérica foi atingida.

### 4 · Matriz de riscos
Oito riscos (o enunciado pede cinco), com probabilidade, impacto, severidade, mitigação e
responsável.
**O que olhar:** a severidade segue uma regra declarada, descrita na própria coluna, em vez de ser
atribuída por opinião. E vale reparar na ligação entre **R8** (resistência do time por medo de
vigilância) e o escopo do MVP: é por causa desse risco que o produto não produz nenhuma métrica
individual de atendente. Um risco organizacional mudou o que o produto faz.

---

## Como os artefatos se amarram

Este é o teste que apliquei ao final, e é o que sugiro para avaliar a coerência do conjunto:

- O que está no **canvas** aparece no **MVP** — as seis linhas do bloco *Solução* são F1 a F6.
- O que está no **MVP** aparece no **roadmap** — F1 a F6 na fase 2, F7 na fase 3.
- Os **riscos** endereçam as decisões tomadas — R1 é mitigado por F6, R7 pelo critério de
  aceitação de F5, R8 pelo que o MVP deliberadamente não mede.
- O **ciclo de vida** usa as mesmas quatro fases do roadmap, mas responde outra pergunta: o
  roadmap diz *o quê e quando*, o ciclo de vida diz *o que precisa ser verdade para avançar, quem
  decide e o que acontece se reprovar*.

---

## Onde estão os prints

Os cinco prints dos artefatos estão no **Apêndice A** do documento da parte teórica, em tamanho
cheio e com legenda:

| Figura | O que mostra |
|---|---|
| 1 | Lean Canvas: problema, solução e proposta de valor única |
| 2 | Lean Canvas: segmentos, métricas-chave, vantagem injusta, canais, custos e receita |
| 3 | Documento de MVP: as 7 funcionalidades que entram e as 6 que ficam fora |
| 4 | Roadmap: as 4 fases com objetivo, entregáveis e critério de avanço |
| 5 | Matriz de riscos: os 8 riscos com severidade e responsável |

Saíram da página pública do Notion, no estado em que ela está na entrega. O roadmap aparece em
tabela, e não na linha do tempo, porque a tabela mostra as quatro fases de uma vez; a linha do
tempo está na página.

## Fontes

- PROJECT MANAGEMENT INSTITUTE — https://www.pmi.org
- Scrum Guide (2020) — https://scrumguides.org
- MAURYA, Ash. *Running Lean*. 2. ed. O'Reilly Media, 2012.
