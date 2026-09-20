# Arquitetura de Software

O projeto é estruturado em **Godot 4** com **GDScript**, seguindo separação de responsabilidades por scripts e Autoloads para sistemas globais.

---

## Sistemas

| Sistema | Tipo | Responsabilidades |
|---|---|---|
| GameManager | Autoload | Estado global do jogo, transições de fase, progresso do jogador, contagem de flores coletadas, checkpoints ativados |
| PlayerController | Script (FSM) | Input, física e animações de Eugene. Implementado como Máquina de Estados Finitos (FSM) para controle rigoroso das transições de estado |
| Sistema de Trechos | Scripts (Orquestrador + Trigger) | Divide cada fase em sub-segmentos (trechos), instanciados e destruídos dinamicamente conforme o jogador avança/retrocede |
| CameraController | Script | Câmera 2D desacoplada do player, com limites e offset configuráveis por trecho |
| EnemyBase | Script (base) | Classe base para inimigos. Morcego herda desta classe |
| Sistema de Enxame | Script | Controla a sequência de fuga forçada (Fases 3 e 5), avançando continuamente e detectando contato com o jogador |
| Sistema de Checkpoint | Script (por instância) | Detecção de proximidade, interação, ativação de sonho na primeira vez, bloqueio/desbloqueio de controle |
| DreamOverlay | Autoload | Sequência visual e textual do sonho no checkpoint (fade de tela, texto com efeito de digitação) |
| DialogManager | Autoload | Sistema de diálogo genérico com efeito de digitação, reutilizado em placas informativas e em eventos narrativos pontuais |
| Sistema de Hazards | Script (genérico, via grupos) | Detecção padronizada de dano por contato, reutilizável em qualquer objeto do cenário |
| FlowerSystem | Script + GameManager | Coleta de flores (uma por fase), contagem centralizada, exibição no HUD |
| EndingManager | *(pendente)* | Verificação do buquê completo ao atingir o cume e disparo do final correto (Verdadeiro ou Trágico) |
| TransitionEffect | Autoload | Efeito visual de transição (íris via shader), usado em respawn, troca de trecho, troca de fase e abertura do jogo |
| UIManager | Scripts distintos (MainMenu, PauseMenu, OptionsMenu, HUD) | HUD, menus, opções (incluindo remapeamento de controles), pausa |
| AudioManager | *(pendente)* | Reprodução e mistura de músicas e efeitos sonoros |

---

## Padrões de Projeto Aplicados

### FSM — `PlayerController` e inimigos
O PlayerController (e o Morcego) são implementados como Máquina de Estados Finitos, garantindo que apenas um estado de movimentação esteja ativo por vez e que as transições sejam controladas e previsíveis.

**Estados do PlayerController:** `Idle` · `Run` · `Jump Up` · `Jump Fall` · `Dash` · `Climb` · `Wall Slide`

### Observer — Signals do Godot
Usado extensivamente no projeto: `DialogManager` e `DreamOverlay` emitem sinais de conclusão (`conversation_finished`, por exemplo) que outros sistemas aguardam (`await`) antes de continuar sua própria lógica. Checkpoints e flores comunicam eventos ao `GameManager` e ao HUD sem acoplamento direto — nenhum deles precisa conhecer os detalhes internos uns dos outros.

### Singleton — Autoloads
`GameManager`, `DialogManager`, `DreamOverlay`, `TransitionEffect`, `HUD`, `PauseMenu` e `OptionsMenu` são registrados como Autoloads no Godot, tornando-os acessíveis globalmente de qualquer cena sem necessidade de referência explícita.

### Reutilização via Grupos
O Sistema de Hazards utiliza grupos do Godot (`"hazard"`) para permitir que qualquer objeto do cenário cause dano de forma padronizada, sem precisar herdar de uma classe específica — basta adicionar o objeto ao grupo certo.

---

## Diagrama de Dependências

![arch_diagram](https://github.com/user-attachments/assets/bc3e8a24-9bef-405b-b66f-2c35371de0ac)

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