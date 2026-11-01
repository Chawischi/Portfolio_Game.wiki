# Game Design
 
## Elevator Pitch
 
One Last Climb é um jogo de plataforma 2D com movimentação ágil e progressiva. O jogo é divertido primeiro: saltar, dar dash e escalar paredes com precisão é o coração da experiência. A narrativa emocional entra pelas beiradas — nas flores que Eugene coleta pelo caminho e nos sonhos que ele tem nos checkpoints, onde ouve a voz de Liliana. O jogador começa achando que está jogando uma aventura leve de um velhinho cabeçudo. Só lá na frente percebe que estava sendo partido aos poucos.
 
---
 
## Personagens
 
### Eugene — O Protagonista
 
Idoso teimoso e determinado a cumprir a última vontade da esposa: levar as cinzas de Liliana ao topo de uma montanha. Como o caminho oficial está bloqueado, Eugene enfrenta a trilha interna — sozinho e sem pedir ajuda para ninguém, porque é exatamente esse tipo de velho.
 
Sua jornada é tanto física (escalar a montanha) quanto emocional (superar a perda e honrar a memória de Liliana).
 
### Liliana — A Esposa
 
Presente no jogo apenas através das memórias, das flores e das frases que surgem nos sonhos de Eugene nos checkpoints. Nunca aparece diretamente no gameplay — sua presença é construída pela ausência.
 
- Nome de origem latina (*lilium*) — significa lírio, a flor central do jogo
- Apaixonada por história e literatura, o que justifica as citações que ela deixou na vida de Eugene
 
---
 
## Core Loop
 
> Avançar pela fase superando obstáculos → ativar checkpoint → Eugene dorme → ouve Liliana → resmuga ao acordar → continuar avançando → repetir
 
**Loops secundários:**
- Coletar todos os lírios da fase para completar o buquê e desbloquear o Final Verdadeiro
- Dominar o encadeamento das habilidades de movimentação
 
---
 
## Sistema de Dois Finais
 
O desfecho do jogo é determinado pela coleta dos lírios ao longo das fases:
 
| Final | Condição | O que acontece |
|---|---|---|
| **Final Verdadeiro (Feliz)** | Jogador coletou todos os lírios | Eugene chega ao topo, realiza o ritual completo e espalha as cinzas com o buquê. Cena de encerramento emocionante e reconfortante. |
| **Final Trágico** | Jogador não coletou todos os lírios | Eugene chega ao topo, mas antes de completar o ritual sofre um ataque do coração e cai. Morre no cume sem cumprir a promessa — sozinho, sem o buquê, sem o ritual. |
 
> A existência de dois finais dá peso real à coleta dos lírios: não é opcional, é a diferença entre Eugene cumprir ou não a sua última promessa.
 
---
 
## Pilares do Jogo
 
- **Gameplay divertido primeiro** — movimento ágil, responsivo e satisfatório é a base de tudo.
- **Leveza como veículo da emoção** — assuntos sérios embalados com superfície leve (tática Disney). O impacto emocional é maior quando o jogador é pego de surpresa.
- **Progressão orgânica** — cada fase ensina, mistura e desafia pelo level design, não por texto.
- **Contemplação e descoberta** — o ambiente recompensa quem explora.
 
---
 
## Referências
 
| Jogo | O que inspirou |
|---|---|
| Celeste | Estrutura mostrar → misturar → desafiar por fase; feedback visual preciso |
| Hollow Knight | Atmosfera subterrânea; expressão emocional via sprite pequeno |
| A Short Hike | Estrutura de subida de montanha; ritmo contemplativo |
 
### Mood Board
 
![moodboard](https://github.com/user-attachments/assets/f0852070-2789-4655-a53d-e289e971b551)
 
---
 
## Direção Visual
 
### Paleta de Cores — Jornada do Jogador
 
A paleta muda conforme Eugene avança pela montanha, reforçando o tom narrativo de cada zona.
 
![palette](https://github.com/user-attachments/assets/41f64bd2-6782-4bb7-9161-434cbc9a9e7e)
 
---
 
## Interface
 
### Fluxo de Telas
 
![menu_flow](https://github.com/user-attachments/assets/a3267136-496e-418f-b9bf-3ed0e5b1e834)
 
*Não existe tela de Game Over: ao morrer, Eugene reaparece no último checkpoint após a transição de íris.*
 
### Wireframes de Menus e HUD
 
![wireframe](https://github.com/user-attachments/assets/8058860f-bcec-474a-8319-a1207d31644a)