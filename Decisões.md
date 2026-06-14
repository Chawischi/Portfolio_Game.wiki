<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Decisões Importantes</h1>
<p>Registro das principais decisões tomadas ao longo do projeto, com data e justificativa. Esta página acompanha a evolução do design e serve como histórico para avaliação acadêmica.</p>
<hr>

Data | Decisão | Motivo
-- | -- | --
Abril/2026 | Pixel art como estilo visual | Domínio da ferramenta (Aseprite); coerente com as referências
Abril/2026 | Godot 4 como engine | Open source, leve, excelente exportação WebGL, GDScript acessível
Abril/2026 | 5 fases como escopo | Equilíbrio entre conteúdo satisfatório e viabilidade para TCC solo
Abril/2026 | Fase 5 sem inimigos até a saída | Metáfora intencional: o caminho final é de contemplação; o enxame final é um susto narrativo
Abril/2026 | Tom leve na superfície, emoção pesada por baixo | O impacto emocional é maior quando o jogador é pego de surpresa (tática Disney)
Maio/2026 | Flashbacks substituídos por sonhos nos checkpoints | Mais imersivo; elimina cenas estáticas desenhadas (escopo menor); tela preta é mais direta emocionalmente
Maio/2026 | Todas as habilidades disponíveis desde o início | O level design ensina as mecânicas organicamente; o jogador não é bloqueado artificialmente
Maio/2026 | Estrutura de 3 partes por fase (estilo Nintendo) | Apresenta, mistura e desafia de forma clara; facilita o level design
Maio/2026 | Suporte apenas a teclado | Foco no escopo; simplifica controles e testes
Maio/2026 | Sonho exibido apenas na primeira ativação do checkpoint | Respawn silencioso preserva o ritmo ágil; morrer repetidamente não força rever o mesmo diálogo
Maio/2026 | Dash sem i-frames | Mantém coerência do sistema de colisão; o dash não funciona como escape garantido de inimigos
Maio/2026 | Stomp válido apenas em morcego isolado | Recompensa precisão e leitura de cenário; enxame é ameaça distinta que exige outra abordagem
Maio/2026 | Feedback de resistência da escalada via sprite (sem barra) | HUD limpo; feedback integrado ao personagem é mais imersivo; coerente com o estilo de Celeste
Junho/2026 | Dois finais determinados pela coleta de lírios | Dá peso real à coleta: não é opcional, define se Eugene cumpre ou não a promessa
Junho/2026 | PlayerController implementado como FSM | Controle rigoroso das transições de estado; evita comportamentos indefinidos em combinações de entrada
Junho/2026 | EndingManager como sistema isolado | Separa a lógica de desfecho do resto do jogo; facilita teste e manutenção
Junho/2026 | Game over sem botões — retorno automático ao checkpoint | Mantém o ritmo sem interrupção desnecessária; o jogador sai do jogo apenas pelo menu de pausa


<hr>
<p><em>← <a href="https://claude.ai/chat/Arquitetura">Arquitetura</a> · <a href="https://claude.ai/chat/Setup">Setup →</a></em></p></body></html><!--EndFragment-->
</body>
</html># Decisões Importantes

Registro das principais decisões tomadas ao longo do projeto, com data e justificativa. Esta página acompanha a evolução do design e serve como histórico para avaliação acadêmica.

---

| Data | Decisão | Motivo |
|---|---|---|
| Abril/2026 | Pixel art como estilo visual | Domínio da ferramenta (Aseprite); coerente com as referências |
| Abril/2026 | Godot 4 como engine | Open source, leve, excelente exportação WebGL, GDScript acessível |
| Abril/2026 | 5 fases como escopo | Equilíbrio entre conteúdo satisfatório e viabilidade para TCC solo |
| Abril/2026 | Fase 5 sem inimigos até a saída | Metáfora intencional: o caminho final é de contemplação; o enxame final é um susto narrativo |
| Abril/2026 | Tom leve na superfície, emoção pesada por baixo | O impacto emocional é maior quando o jogador é pego de surpresa (tática Disney) |
| Maio/2026 | Flashbacks substituídos por sonhos nos checkpoints | Mais imersivo; elimina cenas estáticas desenhadas (escopo menor); tela preta é mais direta emocionalmente |
| Maio/2026 | Todas as habilidades disponíveis desde o início | O level design ensina as mecânicas organicamente; o jogador não é bloqueado artificialmente |
| Maio/2026 | Estrutura de 3 partes por fase (estilo Nintendo) | Apresenta, mistura e desafia de forma clara; facilita o level design |
| Maio/2026 | Suporte apenas a teclado | Foco no escopo; simplifica controles e testes |
| Maio/2026 | Sonho exibido apenas na primeira ativação do checkpoint | Respawn silencioso preserva o ritmo ágil; morrer repetidamente não força rever o mesmo diálogo |
| Maio/2026 | Dash sem i-frames | Mantém coerência do sistema de colisão; o dash não funciona como escape garantido de inimigos |
| Maio/2026 | Stomp válido apenas em morcego isolado | Recompensa precisão e leitura de cenário; enxame é ameaça distinta que exige outra abordagem |
| Maio/2026 | Feedback de resistência da escalada via sprite (sem barra) | HUD limpo; feedback integrado ao personagem é mais imersivo; coerente com o estilo de Celeste |
| Junho/2026 | Dois finais determinados pela coleta de lírios | Dá peso real à coleta: não é opcional, define se Eugene cumpre ou não a promessa |
| Junho/2026 | `PlayerController` implementado como FSM | Controle rigoroso das transições de estado; evita comportamentos indefinidos em combinações de entrada |
| Junho/2026 | `EndingManager` como sistema isolado | Separa a lógica de desfecho do resto do jogo; facilita teste e manutenção |
| Junho/2026 | Game over sem botões — retorno automático ao checkpoint | Mantém o ritmo sem interrupção desnecessária; o jogador sai do jogo apenas pelo menu de pausa |

---

*← [[Arquitetura](https://claude.ai/chat/Arquitetura)](Arquitetura) · [[Setup →](https://claude.ai/chat/Setup)](Setup)*