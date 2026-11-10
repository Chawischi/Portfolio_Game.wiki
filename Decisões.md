<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Decisões Importantes</h1>
<p>Registro das principais decisões tomadas ao longo do projeto, com data e justificativa. Esta página acompanha a evolução do design e serve como histórico para avaliação acadêmica.</p>
<hr>

Data | Decisão | Motivo
-- | -- | --
Abril/2026 | Pixel art como estilo visual | Domínio da ferramenta (Aseprite); coerente com as referências
Abril/2026 | Godot 4 como engine | Open source, leve, exportação simples para várias plataformas, GDScript acessível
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
Junho/2026 | Lógica do final isolada do resto do jogo | Separa a lógica de desfecho do restante; facilita teste e manutenção
Junho/2026 | Game over sem botões — retorno automático ao checkpoint | Mantém o ritmo sem interrupção desnecessária; o jogador sai do jogo apenas pelo menu de pausa
Julho/2026 | Sistema de trechos (sub-segmentação de fases com câmera desacoplada) | Necessário para controlar a câmera de forma estável em fases grandes, evitando problemas técnicos de zonas de câmera fixas
Agosto/2026 | Pulo e dash recalculados matematicamente (altura/distância/tempo) | Maior controle e previsibilidade sobre o feel do movimento, facilitando ajustes futuros sem quebrar o level design já feito
Agosto/2026 | Dash reformulado como omnidirecional, com curva de aceleração/desaceleração e preservação de momentum | Dar mais vocabulário de movimento ao jogador, aproximando do feel de referências como Celeste
Agosto/2026 | Wall jump sem leitura de direção diagonal (impulso sempre fixo) | Mantém o desafio focado no timing da execução, não na precisão de ângulo
Agosto/2026 | Escalada com botão dedicado, não automática por proximidade | Evita agarrar em paredes sem intenção do jogador, especialmente com o dash omnidirecional
Agosto/2026 | Separação entre "pontos de respawn" (silenciosos, por trecho) e "checkpoints" (narrativos, com sonho) | Reduz a punição por erro, mantendo o ritmo ágil, sem abrir mão da estrutura narrativa dos checkpoints
Agosto/2026 | Enxame de morcegos reinterpretado como sequência de fuga forçada, em vez de IA de perseguição em grupo | IA de perseguição em grupo gerava comportamento imprevisível e difícil de calibrar como desafio justo
Agosto/2026 | Estalagmite causa dano em qualquer contato, mesmo presa no teto | Reforça o cuidado necessário ao se aproximar do inimigo
Agosto/2026 | Plataformas ambientais definidas como flutuantes, sem cordas ou suportes visíveis | Simplifica o escopo de arte e comportamento
Agosto/2026 | 1 flor por fase (5 no total), sem Álbum de Memórias no escopo atual | Álbum de Memórias representava trabalho de UI desproporcional ao prazo disponível
Setembro/2026 | Reversão da decisão de "suporte apenas a teclado": adicionado suporte completo a controle | Necessidade prática visando a apresentação em demoday
Setembro/2026 | Substituição da tela de game over por efeito de transição visual (íris via shader) | Mantém o ritmo do jogo sem interromper com uma tela dedicada
Setembro/2026 | Fase 1 estruturada em 2 partes (não 3, como as demais fases) | Papel estritamente introdutório, sem necessidade de uma terceira parte de consolidação
Outubro/2026 | Save em arquivo JSON local e botão Continuar a partir do último checkpoint | Permite retomar o jogo sem depender de nuvem, dentro do escopo do TCC
Outubro/2026 | Opções salvas em arquivo próprio, separado do save do jogo | Configurações persistem mesmo ao iniciar um Novo jogo
Outubro/2026 | Mecânica de parede revisada após o playtest (tolerância de pulo, encaixe na parede, sprite por lado) | O autor já havia notado o problema e um tester o confirmou
Novembro/2026 | Sem modo fácil ou assistido; sem mecânica nova para originalidade | Quatro testers elogiaram o desafio; não há tempo até a entrega para criar e testar mecânica nova
Novembro/2026 | Distribuição para Windows e Linux (sem build Web) | Foco em duas builds nativas testadas, publicadas no itch.io
Novembro/2026 | Botão B do controle reservado para voltar e cancelar, sem poder ser remapeado | Mantém o B como botão de voltar dos menus; remapeá-lo exigiria tratar o cancelar de outro jeito durante o remapeamento
Novembro/2026 | Dash no analógico com faixa de ângulo maior para a diagonal | Nos testes com controle, a diagonal saía reta com frequência
Novembro/2026 | Enxame de morcegos removido da Fase 5 (o enxame existe apenas na Fase 3) | A Fase 5 termina direto na cena final, sem o susto do enxame


<hr></body></html><!--EndFragment-->
</body>
</html>