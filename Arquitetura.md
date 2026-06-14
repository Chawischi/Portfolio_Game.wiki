<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Arquitetura de Software</h1>
<p>O projeto é estruturado em <strong>Godot 4</strong> com <strong>GDScript</strong>, seguindo separação de responsabilidades por scripts e Autoloads para sistemas globais.</p>
<hr>
<h2>Sistemas</h2>

Sistema | Tipo | Responsabilidades
-- | -- | --
GameManager | Autoload | Estado global do jogo, transições de cena, progresso e contagem de lírios coletados
PlayerController | Script (FSM) | Input, física e animações de Eugene. Implementado como Máquina de Estados Finitos (FSM) para controle rigoroso das transições de estado
EnemyBase | Script (base) | Classe base para inimigos. Morcego e Estalagmite herdam desta classe
CheckpointSystem | Script | Ativação de checkpoints, disparo dos sonhos na primeira visita e controle de respawn silencioso
FlowerSystem | Script | Coleta de lírios, álbum de memórias e verificação da condição para o Final Verdadeiro
EndingManager | Script | Verificação do buquê completo ao atingir o cume e disparo do final correto (Verdadeiro ou Trágico)
UIManager | Script | HUD, menus, álbum de memórias e transições de tela
AudioManager | Autoload | Reprodução e mistura de músicas e efeitos sonoros


<hr>
<p><em>← <a href="https://claude.ai/chat/Sonhos-e-Checkpoints">Sonhos e Checkpoints</a> · <a href="https://claude.ai/chat/Decisoes">Decisões →</a></em></p></body></html><!--EndFragment-->
</body>
</html># Arquitetura de Software

O projeto é estruturado em **Godot 4** com **GDScript**, seguindo separação de responsabilidades por scripts e Autoloads para sistemas globais.

---

## Sistemas

| Sistema | Tipo | Responsabilidades |
|---|---|---|
| `GameManager` | Autoload | Estado global do jogo, transições de cena, progresso e contagem de lírios coletados |
| `PlayerController` | Script (FSM) | Input, física e animações de Eugene. Implementado como **Máquina de Estados Finitos (FSM)** para controle rigoroso das transições de estado |
| `EnemyBase` | Script (base) | Classe base para inimigos. Morcego e Estalagmite herdam desta classe |
| `CheckpointSystem` | Script | Ativação de checkpoints, disparo dos sonhos na primeira visita e controle de respawn silencioso |
| `FlowerSystem` | Script | Coleta de lírios, álbum de memórias e verificação da condição para o Final Verdadeiro |
| `EndingManager` | Script | Verificação do buquê completo ao atingir o cume e disparo do final correto (Verdadeiro ou Trágico) |
| `UIManager` | Script | HUD, menus, álbum de memórias e transições de tela |
| `AudioManager` | Autoload | Reprodução e mistura de músicas e efeitos sonoros |

---

## Padrões de Projeto Aplicados

### FSM — `PlayerController`
O PlayerController é implementado como uma Máquina de Estados Finitos para garantir que apenas um estado de movimentação esteja ativo por vez e que as transições sejam controladas e previsíveis.

**Estados:** `Idle` · `Walk` · `Jump` · `DoubleJump` · `Dash` · `WallSlide` · `Climb` · `Hurt` · `Dead`

### Observer — Signals do Godot
O `CheckpointSystem` emite um signal ao ser ativado. O `AudioManager` e o `UIManager` reagem a esse signal sem acoplamento direto — nenhum deles precisa conhecer o CheckpointSystem diretamente.

### Singleton — Autoloads
`GameManager` e `AudioManager` são registrados como Autoloads no Godot, tornando-os acessíveis globalmente de qualquer cena sem necessidade de referência explícita.

---

## Diagrama de Dependências

![arch_diagram](https://github.com/user-attachments/assets/2f563ed1-dcf0-47a6-8d25-e934adafa743)

*Linha sólida = chamada direta. Linha tracejada = signal (Observer do Godot).*

---

## Tecnologias

| Categoria | Ferramenta |
|---|---|
| Engine | Godot 4.x |
| Linguagem | GDScript |
| Versionamento | Git + GitHub |
| Arte / Sprites | Aseprite (pixel art) |
| Áudio | Audacity / assets livres de royalties |
| Build Web | Exportação WebGL do Godot → itch.io |

---

*← [[Sonhos e Checkpoints](https://claude.ai/chat/Sonhos-e-Checkpoints)](Sonhos-e-Checkpoints) · [[Decisões →](https://claude.ai/chat/Decisoes)](Decisoes)*