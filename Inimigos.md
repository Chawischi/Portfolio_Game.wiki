# Inimigos e Obstáculos

---

## Inimigos

| Inimigo | Fase(s) | Comportamento | Regras de colisão |
|---|---|---|---|
| Morcego (sozinho) | 2, 4 | Patrulha lateral no ar dentro de uma área delimitada; ao detectar o jogador, exibe um breve indicativo visual de alerta antes de avançar em linha reta | Pular em cima elimina o morcego sem causar dano (stomp). Contato lateral causa dano. |
| Enxame de morcegos | 3, 5 | Sequência de fuga: uma "parede" representando o enxame avança continuamente, forçando o jogador a se manter à frente dela | Nenhuma forma de stomp válida — qualquer contato causa dano/reinício da sequência. |
| Estalagmite instável | 3, 4, 5 | Estática no teto; vibra ao jogador se aproximar, cai após alguns segundos | Causa dano em qualquer contato, tanto presa no teto quanto durante a queda. |

---

## Regras Gerais de Colisão

- O **dash não possui i-frames** — qualquer contato com inimigo durante o dash causa dano normalmente.
- **Stomp** (pular em cima) funciona apenas em morcegos isolados, nunca no enxame.
- A estalagmite causa dano em qualquer contato, esteja ela presa no teto ou caindo — não há momento seguro para tocá-la.
- Os **espinhos** também causam dano em qualquer contato.

---

## Obstáculos Ambientais

- Abismos entre plataformas
- **Espinhos** (todas as fases): o contato causa dano e reposiciona o jogador no ponto de respawn do trecho, com um leve empurrão para cima
- **Plataformas que desmoronam** (fases 4 e 5): se desfazem pouco depois de o jogador pisar e voltam a aparecer depois de um tempo, exigindo que o jogador não pare sobre elas
- Plataformas flutuantes (sem cordas ou suportes visíveis), presentes nas fases 2, 3, 4 e 5
- Trechos de parede para wall jump obrigatório

---

## Derrota e Respawn

Ao entrar em contato com um inimigo ou cair em um abismo, Eugene é reposicionado no ponto de respawn mais próximo dentro do trecho atual — de forma silenciosa, sem tela de Game Over. Em vez de uma tela preta simples, o momento é marcado por um efeito visual de transição (íris fechando e reabrindo).

> **Nota:** pontos de respawn (silenciosos, um por trecho) são diferentes dos checkpoints narrativos (descritos em [[Sonhos-e-Checkpoints]]). Morrer não necessariamente te leva de volta ao último checkpoint com sonho — te leva ao ponto de respawn mais próximo de onde você morreu.

---