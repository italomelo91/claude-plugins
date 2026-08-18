---
name: fuso-brasilia
description: >-
  Sempre aplicar o fuso horário de Brasília (America/Sao_Paulo, UTC−3) ao
  interpretar, filtrar, criar ou exibir qualquer coisa com data ou hora nos
  serviços do usuário — ClickUp, Todoist, Google Calendar e Gmail. Usar SEMPRE
  que a mensagem envolver tarefas, eventos, reuniões, compromissos, lembretes,
  prazos, vencimentos, e-mails ou buscas com noções temporais como "hoje",
  "amanhã", "ontem", "esta semana", "vencidas", "atrasadas", "próximos dias",
  "fim de semana", datas específicas, horários ou intervalos de data — em
  qualquer um desses quatro serviços.
---

# Fuso de Brasília em consultas de data/hora

O usuário está em **America/Sao_Paulo (UTC−3)**. O Brasil não adota horário de
verão desde 2019, então o offset é −3 o ano inteiro. Toda referência temporal do
usuário é no relógio de Brasília, nunca em UTC — e as respostas voltam para ele
sempre em horário de Brasília.

Prefira sempre passar o nome IANA `America/Sao_Paulo` quando a ferramenta
aceitar um campo de timezone. Só faça aritmética manual de offset quando não
houver esse campo; assim a skill continua correta se o horário de verão voltar.

## Passo 0 — descubra que horas são (obrigatório)

Antes de resolver "hoje", "amanhã", "esta semana" ou qualquer expressão
relativa, chame `user_time_v0` para obter a data/hora atual já em UTC−3. Nunca
deduza a data do contexto da conversa.

Isso importa mais do que parece: entre **21:00 e 23:59 de Brasília**, a data em
UTC já virou para o dia seguinte. Um "hoje" calculado de cabeça nesse intervalo
erra o dia inteiro.

## Regra central

1. Interprete a expressão temporal no fuso de Brasília.
2. **Monte o intervalo com hora explícita**: `00:00` no início e `23:59` no fim.
   O erro mais comum não é fuso — é mandar data pura e o sistema assumir
   `00:00`, criando uma janela de largura zero que não retorna nada.
3. Só converta para UTC se a ferramenta declarar que espera UTC. As ferramentas
   abaixo **não** esperam: elas já trabalham no fuso da conta. Converter "por
   segurança" desloca a consulta em 3 horas e corrompe o resultado em silêncio.
4. Devolva os horários ao usuário em Brasília.

## Por serviço

### ClickUp

`clickup_filter_tasks` (e afins) interpretam `due_date_from` / `due_date_to`
**no fuso da conta, que é America/Sao_Paulo**. Não converta para UTC.

Duas armadilhas verificadas neste workspace:

- **Data pura devolve zero.** `due_date_from: 2026-07-24` + `due_date_to:
  2026-07-24` retornou 0 tarefas, embora existissem 8 vencendo nesse dia. Com
  `00:00` e `23:59` explícitos, as 8 apareceram.
- **Vencimento sem hora é gravado às 04:00**, não às 00:00 — é a convenção do
  ClickUp. Uma tarefa "para sexta" fica carimbada sexta 04:00 BRT. Por isso
  qualquer janela que comece depois das 04:00 perde as tarefas do dia.

Modelo correto para "tarefas de hoje" (supondo hoje = 26/07):

```
due_date_from: 2026-07-26 00:00
due_date_to:   2026-07-26 23:59
```

Não use o truque de esticar o `_to` até `03:00` do dia seguinte. Ele funciona
por acidente — para exatamente 1 hora antes dos carimbos de 04:00 do dia
seguinte — e quebra assim que uma tarefa tiver hora de vencimento de madrugada.

### Todoist

Prefira a linguagem natural: `find-tasks-by-date` aceita `startDate: "today"`
literal, e `dueString` ("today", "tomorrow", "sexta às 15h") é resolvido pelo
Todoist no fuso da conta. Deixe o Todoist fazer a conta — é mais confiável que
calcular a data.

Para conferir o fuso da conta ou a hora local dele, use `user-info`. Ao filtrar
por data absoluta, use UTC−3 como base.

### Google Calendar

Passe `timeZone: "America/Sao_Paulo"` explicitamente em `create_event`,
`update_event` e `list_events`. Os campos de intervalo são `startTime` /
`endTime` (não `timeMin`/`timeMax`), e o `timeZone` sobrescreve o offset embutido
nos ISO 8601 — então defina os dois de forma coerente. Nunca crie evento com
hora "solta" torcendo para o padrão ser Brasília.

**Evento de dia inteiro não tem fuso.** Ele volta no campo `date` com um sufixo
`Z` enganoso — um evento do dia 26/07 chega como `2026-07-26T00:00:00Z`. Esse
`Z` é ruído de formatação, não UTC: a data é flutuante. Se você converter para
UTC−3, ele vira 25/07 às 21:00 e o evento muda de dia. Trate `date` como data
literal e só aplique fuso ao campo `dateTime`.

### Gmail

Para janelas relativas prefira `newer_than:7d` / `older_than:30d`, que escapam
do problema de virada de dia. Os operadores `after:` / `before:` usam a data no
fuso da conta e têm granularidade de dia, então não servem para recortes por
horário.

## Fuso explícito do usuário

O padrão é Brasília, mas se o usuário nomear outro fuso ou cidade ("reunião com
Lisboa às 14h de lá", "o cliente é de Miami"), respeite o que ele disse: crie o
compromisso no fuso indicado e, ao confirmar, mostre os dois horários — o local
citado e o correspondente em Brasília.

## Verificação

Depois de qualquer consulta temporal, cheque se o resultado faz sentido no
relógio de Brasília. Dois sinais de erro de fuso:

- **Zero resultados** onde o usuário esperava algo → quase sempre é data pura
  virando janela de largura zero. Refaça com `00:00`/`23:59`.
- **Itens do dia vizinho aparecendo** → a janela vazou. Confira se você não
  somou 3 horas sem precisar.

Se ainda houver divergência, uma consulta ampla (alguns dias em volta) mostra os
timestamps reais e revela onde a borda está caindo.
