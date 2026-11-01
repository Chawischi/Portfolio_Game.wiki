# Playtest

Resultados do playtest realizado na noite oficial de **26/10/2026**, com **10 testers** jogando a versão **v1.0.0-beta** (repositório no GitHub). Cada tester respondeu a um formulário em papel; os formulários preenchidos e o gráfico de barras acompanham o relatório de playtest.

---

## Resumo

O jogo foi bem avaliado: a mediana foi 5 em cinco das oito perguntas da escala, e 9 de 10 testers se divertiram (nota 4 ou 5). O ponto fraco foi a originalidade, com mediana 3. O problema mais citado foi a frustração com mortes repetidas (6 de 10), e nenhum tester ficou sem conseguir continuar.

---

## Como o playtest foi feito

| Item | Descrição |
|---|---|
| Data | 26/10/2026 (noite oficial de playtest) |
| Versão testada | Tag v1.0.0-beta, repositório GitHub Chawischi/Portfolio_Game |
| Antes de jogar | O autor apresentou a história do jogo e deu dicas de jogabilidade |
| Durante a partida | O autor observou as partidas. Na primeira flor, ajudou explicando o que fazer |
| Limite de tentativas | Como havia muitos testers esperando, o autor impôs um limite próprio de tentativas por pessoa. O jogo em si não tem limite de mortes |

Duas condições do dia afetam a leitura dos resultados:

- **Explicação prévia.** A introdução da história, as dicas e a ajuda na primeira flor podem ter elevado as notas da pergunta "entendi o objetivo sem ajuda".
- **Limite de tentativas.** Ele pode ter impedido testers de avançar. Nenhum dos 10 terminou o jogo, e dois testers comentaram o limite no formulário.

---

## Participantes

| Pergunta | Respostas (quantidade de testers) |
|---|---|
| Perfil | colega de turma: 6 · aluno de outro curso: 0 · pessoa de fora da faculdade: 3 · sem resposta: 1 |
| Frequência com que joga | nunca: 0 · raramente: 1 · todo mês: 1 · toda semana: 4 · todo dia: 2 · sem resposta: 2 |
| Costuma jogar o gênero | sim: 4 · não: 4 · sem resposta: 2 |
| Até onde chegou | parei logo no início: 0 · joguei uma parte: 4 · completei uma fase ou ciclo: 6 · terminei o jogo: 0 |
| Tempo de jogo | menos de 5 min: 1 · de 5 a 10 min: 0 · de 10 a 20 min: 8 · mais de 20 min: 1 |

---

## Resultados da escala de 1 a 5

| Pergunta | Mediana | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Entendi o objetivo sem ajuda | 5 | 1 | 0 | 1 | 1 | 7 |
| Controles responderam como esperado | 5 | 1 | 0 | 0 | 1 | 8 |
| Mecânicas interessantes | 5 | 1 | 0 | 0 | 2 | 7 |
| Dificuldade adequada | 4,5 | 1 | 0 | 2 | 2 | 5 |
| Enredo me interessou | 4 | 1 | 0 | 0 | 5 | 4 |
| Algo de original | 3 | 1 | 2 | 3 | 2 | 2 |
| Visual me agradou | 5 | 1 | 0 | 1 | 1 | 7 |
| Me diverti jogando | 5 | 1 | 0 | 0 | 0 | 9 |

Os "1" de todas as linhas vêm de um único tester, que jogou menos de 5 minutos e marcou 1 em tudo; a resposta foi mantida na análise. A pergunta sobre entender o objetivo pode estar inflada pela explicação prévia.

---

## Principais feedbacks

O tema mais citado foi a dificuldade: 6 de 10 testers apontaram mortes repetidas como ponto de frustração, e 4 de 10 disseram que esse mesmo desafio foi o que mais os motivou.

**O que funcionou**

- **Desafio que dá vontade de superar** (4 de 10): "A parte que fiquei morrendo, me deu vontade de conseguir passar"
- **Progredir e terminar fases** (2 de 10)
- **Jogo divertido em geral** (2 de 10): "Todas achei bem divertido"
- **Velocidade, visual e mecânica** (1 de 10): "Velocidade e visual, a mecânica está bem estruturada"

**Onde os jogadores travaram**

- **Mortes repetidas e dificuldade** (6 de 10): "Quando morri mais de 20 vezes no mesmo lugar"
- **Fase 2 como ponto difícil** (3 de 10)
- **Dash confuso em alguns pontos** (1 de 10): "Fiquei um pouco confuso na parte de usar o dash em certos pontos, mas depois peguei o ritmo"

---

## Problemas identificados

Gravidade: **impede** (não dá para continuar jogando), **atrapalha** (dá para continuar, com frustração) ou **detalhe**.

| # | Problema | Quantos relataram | Gravidade |
|---|---|---|---|
| P1 | Frustração por morrer muitas vezes no mesmo ponto (espinhos, última fase) | 6 de 10 | atrapalha |
| P2 | Fase 2 é um pico de dificuldade, sobretudo para quem não conhece o gênero | 3 de 10 | atrapalha |
| P3 | Dash confuso em alguns pontos | 1 de 10 | detalhe |
| P4 | Agarrar na parede pede revisão | 1 de 10 | detalhe |
| P5 | Sensação de leve atraso nos controles ("talvez tenha sido apenas impressão") | 1 de 10 | detalhe |
| P6 | Pouca originalidade percebida | 3 de 10 | detalhe |

Os controles tiveram mediana 5 e 9 de 10 notas 4 ou 5, o que indica que as mortes repetidas vieram do desafio das fases, e não de controles que não respondem.

**Bugs.** Nenhum bug reproduzível foi relatado.

---

## Melhorias

| Problema | Melhoria | Status |
|---|---|---|
| P4 | Nova detecção de parede com tempo de tolerância para o pulo, encaixe do Eugene na parede ao deslizar e escalar, e ajuste do sprite por lado | ✅ Implementada |
| P1 e P2 | Design do Trecho 2 do Level 2 refeito para melhorar o fluxo de jogo | ✅ Implementada |
| P1 e P2 | Revisão da posição dos checkpoints nas fases mais difíceis (Fase 2 e última fase) | 🔶 Planejada até a entrega final (30/11/2026) |

**O que não será feito**

- **Modo fácil ou assistido.** Quatro testers elogiaram justamente o desafio, e um deles escreveu que a dificuldade é parte da proposta do jogo.
- **Mecânica nova para aumentar a originalidade (P6).** Não há tempo até 30/11 para criar e testar uma mecânica nova; a prioridade é a dificuldade, que teve mais relatos.

---

## Hipóteses de design

Nenhuma das cinco hipóteses do GDD pôde ser confirmada ou refutada: o formulário não tinha perguntas sobre empatia, flores ou sonhos, e nenhum tester chegou à cena final.

| Hipótese | Resultado | Por quê |
|---|---|---|
| Jogadores se conectam emocionalmente com personagens idosos | Inconclusiva | O formulário não perguntou sobre empatia. O enredo teve 9 de 10 notas 4 ou 5, mas isso mede interesse na história |
| Os lírios recompensam a atenção ao cenário | Inconclusiva | Nenhum formulário cita as flores, e o autor explicou a primeira flor durante a partida |
| A estrutura mostrar → misturar → desafiar ensina sem tutorial | Inconclusiva | As tentativas por parte não foram medidas; houve introdução e dicas antes da partida |
| Os sonhos nos checkpoints não interrompem o ritmo | Inconclusiva | Nenhum tester citou os sonhos e o formulário não perguntava |
| O tom leve potencializa o impacto emocional | Inconclusiva | Nenhum dos 10 testers terminou o jogo |

Veja as hipóteses completas e os critérios em [[Game-Design]].