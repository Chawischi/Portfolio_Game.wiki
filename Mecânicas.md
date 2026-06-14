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
Dash | Impulso horizontal rápido e satisfatório. Não possui i-frames — qualquer contato com inimigo durante o dash causa dano normalmente.
Wall jump | Saltar entre paredes em sequência rápida. Exige timing e recompensa o domínio.
Escalada | Agarrar e subir superfícies verticais. Possui limite de resistência: quando esgotado, Eugene começa a tremer e escorrega até cair. O feedback é visual no sprite (tremor e leve mudança de cor) — sem barra explícita no HUD.


<hr>
<h2>Câmera</h2>
<p>Lateral 2D com scroll automático suave seguindo o personagem. Pequenos offsets verticais antecipam plataformas acima. A tela escurece suavemente ao ativar um checkpoint pela primeira vez.</p>
<hr>
<p><em>← <a href="https://claude.ai/chat/Home">Home</a> · <a href="https://claude.ai/chat/Fases">Fases →</a></em></p></body></html><!--EndFragment-->
</body>
</html># Mecânicas

Todas as habilidades estão disponíveis desde o início do jogo. O level design de cada fase é responsável por apresentar, misturar e desafiar o jogador com cada mecânica progressivamente — sem texto explicativo, sem tutorial explícito.

---

## Habilidades de Movimentação

| Mecânica | Descrição |
|---|---|
| **Pulo simples** | Responsivo e preciso — base de toda a movimentação. |
| **Pulo duplo** | Segundo pulo no ar para alcançar plataformas mais altas. Abre novas possibilidades de rota. |
| **Dash** | Impulso horizontal rápido e satisfatório. **Não possui i-frames** — qualquer contato com inimigo durante o dash causa dano normalmente. |
| **Wall jump** | Saltar entre paredes em sequência rápida. Exige timing e recompensa o domínio. |
| **Escalada** | Agarrar e subir superfícies verticais. Possui limite de resistência: quando esgotado, Eugene começa a tremer e escorrega até cair. O feedback é visual no sprite (tremor e leve mudança de cor) — sem barra explícita no HUD. |

---

## Mockups das Mecânicas

> As imagens abaixo ilustram o comportamento esperado de cada mecânica.

### Andar
![Mockup — Mecânica de andar](../Docs/mockup_andar.png)

### Pulo
![Mockup — Mecânica de pulo](../Docs/mockup_pulo.png)

### Pulo duplo
![Mockup — Mecânica de pulo duplo](../Docs/mockup_pulo_duplo.png)

### Dash
![Mockup — Mecânica de dash](../Docs/mockup_dash.png)

### Escalar
![Mockup — Mecânica de escalar](../Docs/mockup_escalar.png)

### Wall jump
![Mockup — Mecânica de wall jump](../Docs/mockup_walljump.png)

---

## Controles — Teclado

| Ação | Tecla |
|---|---|
| Mover | A / D ou setas |
| Pular / Pulo duplo | Espaço / W / seta cima |
| Dash | E ou Shift + direcional |
| Wall jump | Pulo ao encostar na parede |
| Escalada | Aproximar da superfície + direcional |
| Pausar | Esc |

---

## Câmera

Lateral 2D com scroll automático suave seguindo o personagem. Pequenos offsets verticais antecipam plataformas acima. A tela escurece suavemente ao ativar um checkpoint pela primeira vez.

---

*← [[Home](https://claude.ai/chat/Home)](Home) · [[Fases →](https://claude.ai/chat/Fases)](Fases)*