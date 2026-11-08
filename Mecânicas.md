<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Mecânicas</h1>
<p>Todas as habilidades estão disponíveis desde o início do jogo. O level design de cada fase é responsável por apresentar, misturar e desafiar o jogador com cada mecânica progressivamente — sem texto explicativo, sem tutorial explícito.</p>
<hr>
<h2>Habilidades de Movimentação</h2>

Mecânica | Descrição
-- | --
Pulo simples | Responsivo e preciso — base de toda a movimentação.
Pulo duplo | Segundo pulo no ar para alcançar plataformas mais altas. Abre novas possibilidades de rota.
Dash | Impulso omnidirecional (8 direções), com curva de aceleração e desaceleração calculada matematicamente a partir de distância e duração desejadas, preservação parcial de momentum ao final e efeito visual de rastro. No controle, o analógico é travado nas 8 direções, com uma faixa de ângulo maior para a diagonal, o que facilita acertá-la. Não possui i-frames — qualquer contato com inimigo durante o dash causa dano normalmente.
Wall jump | Saltar entre paredes em sequência rápida. O impulso é sempre numa diagonal fixa, para longe da parede — não lê direção do jogador, mantendo o desafio focado no timing. Exige timing e recompensa o domínio.
Escalada | Agarrar e subir superfícies verticais através de um botão dedicado (não é automática por proximidade). Possui limite de resistência: quando esgotado, Eugene começa a tremer e escorrega até cair. O feedback é visual no sprite (tremor e leve mudança de cor) — sem barra explícita no HUD.


<blockquote>
<p><strong>Nota:</strong> todas as ações podem ser remapeadas em Opções → Controles, tanto no teclado quanto no controle. No controle, o botão B é reservado para voltar e cancelar nos menus e não pode ser atribuído a uma ação.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Mecânicas

Todas as habilidades estão disponíveis desde o início do jogo. O level design de cada fase é responsável por apresentar, misturar e desafiar o jogador com cada mecânica progressivamente — sem texto explicativo, sem tutorial explícito.

---

## Habilidades de Movimentação

| Mecânica | Descrição |
|---|---|
| Pulo simples | Responsivo e preciso — base de toda a movimentação. |
| Pulo duplo | Segundo pulo no ar para alcançar plataformas mais altas. Abre novas possibilidades de rota. |
| Dash | Impulso omnidirecional (8 direções), com curva de aceleração e desaceleração calculada matematicamente a partir de distância e duração desejadas, preservação parcial de momentum ao final e efeito visual de rastro. No controle, o analógico é travado nas 8 direções, com uma faixa de ângulo maior para a diagonal, o que facilita acertá-la. Não possui i-frames — qualquer contato com inimigo durante o dash causa dano normalmente. |
| Wall jump | Saltar entre paredes em sequência rápida. O impulso é sempre numa diagonal fixa, para longe da parede — não lê direção do jogador, mantendo o desafio focado no timing. Exige timing e recompensa o domínio. |
| Escalada | Agarrar e subir superfícies verticais através de um botão dedicado (não é automática por proximidade). Possui limite de resistência: quando esgotado, Eugene começa a tremer e escorrega até cair. O feedback é visual no sprite (tremor e leve mudança de cor) — sem barra explícita no HUD. |

---

## Câmera

Lateral 2D com scroll suave, seguindo o player via câmera desacoplada. Offsets verticais antecipam plataformas acima.

---

## Mockups das Mecânicas

### Andar
![[Mockup de Mecânica de andar](https://github.com/user-attachments/assets/6ea9627d-c101-4f3a-b059-066fa60b57be)](https://github.com/user-attachments/assets/6ea9627d-c101-4f3a-b059-066fa60b57be)

### Pulo
![[Mockup de Mecânica de pulo](https://github.com/user-attachments/assets/eba0fdc3-3983-4de7-ae82-c294b752d013)](https://github.com/user-attachments/assets/eba0fdc3-3983-4de7-ae82-c294b752d013)

### Pulo duplo
![[Mockup de Mecânica de pulo duplo](https://github.com/user-attachments/assets/026e3c85-4339-4ea3-96d2-3867a73ee955)](https://github.com/user-attachments/assets/026e3c85-4339-4ea3-96d2-3867a73ee955)

### Dash
![[Mockup de Mecânica de dash](https://github.com/user-attachments/assets/898c44f8-23b4-45ca-8bcd-c30578b43328)](https://github.com/user-attachments/assets/898c44f8-23b4-45ca-8bcd-c30578b43328)

### Escalar
![[Mockup de Mecânica de escalar](https://github.com/user-attachments/assets/6dd31a5c-7f5b-4193-8075-3d343bfa5471)](https://github.com/user-attachments/assets/6dd31a5c-7f5b-4193-8075-3d343bfa5471)

### Wall jump
![[Mockup de Mecânica de wall-jump](https://github.com/user-attachments/assets/171caa12-c121-438d-b966-d0c64e30e4c3)](https://github.com/user-attachments/assets/171caa12-c121-438d-b966-d0c64e30e4c3)

---

## Controles — Teclado e Controle

| Ação | Teclado | Controle |
|---|---|---|
| Mover | Setas | Analógico esquerdo / D-Pad |
| Pular / Pulo duplo | C | Botão A (Xbox) / Cross (PlayStation) |
| Dash | X + direcional | Gatilho direito, RT (R2 no PlayStation) + direcional |
| Mover para cima/baixo (escalada e direção do dash) | Setas cima/baixo | Analógico esquerdo |
| Escalada | Z, segurado junto à superfície + direcional | Gatilho esquerdo, LT (L2 no PlayStation) |
| Wall jump | Pulo (C), pressionado ao encostar na parede | Botão A, pressionado ao encostar na parede |
| Interagir (checkpoint, placas) | E | Botão A |
| Pausar | Esc | Botão Start / Options |

> **Nota:** todas as ações podem ser remapeadas em Opções → Controles, tanto no teclado quanto no controle. No controle, o botão B é reservado para voltar e cancelar nos menus e não pode ser atribuído a uma ação.