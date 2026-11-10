<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Arquitetura de Software</h1>
<p>O projeto é estruturado em <strong>Godot 4</strong> com <strong>GDScript</strong>, seguindo separação de responsabilidades por scripts e Autoloads para sistemas globais.</p>
<hr>
<h2>Sistemas</h2>

Sistema | Tipo | Responsabilidades
-- | -- | --
GameManager | Autoload | Estado global: flores coletadas, checkpoints ativados, contador de mortes e controle do final
SaveManager | Autoload | Grava e carrega o progresso em arquivo JSON local (user://save_game.json); habilita o botão Continuar
SettingsManager | Autoload | Guarda e aplica as opções (áudio, vídeo, contador de mortes e remapeamento de controles) em user://settings.cfg
AudioManager | Autoload | Reprodução e mistura de músicas e efeitos sonoros
TransitionEffect | Autoload | Efeito visual de transição (íris via shader), usado em respawn, troca de trecho e abertura do jogo
DialogManager e DreamOverlay | Autoloads | Diálogo com efeito de digitação (placas e eventos pontuais) e sequência visual e textual do sonho no checkpoint
Menus e HUD | Autoloads | Menu principal, pausa e opções (com remapeamento de controles); HUD com flores e contador de mortes
PlayerController | Script (FSM) | Input, física e animações de Eugene, como Máquina de Estados Finitos (FSM) para controle rigoroso das transições de estado
TrechoOrquestrador | Script | Divide cada fase em trechos, instanciados e destruídos dinamicamente; define respawn e limites de cada trecho
CameraController | Script | Câmera 2D desacoplada do player, com limites e offset por trecho, e perseguição durante a fuga do enxame
SwarmThreat | Script | Controla a sequência de fuga (Fase 3): o enxame avança continuamente e causa dano ao contato
Checkpoint | Script (por instância) | Detecção de proximidade, interação, sonho na primeira ativação, bloqueio de controle e gravação do progresso
Flower e zona segura | Scripts | Coleta de flores e zona onde a flor fica protegida; contagem centralizada no GameManager
Final do jogo | Scripts | Cena do cume (Final Verdadeiro ou Trágico conforme as flores), tela de final com estatísticas e créditos
EnemyBase | Script (base) | Classe base para inimigos. O morcego herda desta classe
Hazards | Script (via grupo "hazard") | Dano padronizado por contato (espinhos e outros perigos), reutilizável em qualquer objeto do cenário

</body></html><!--EndFragment-->
</body>
</html># Arquitetura de Software

O projeto é estruturado em **Godot 4** com **GDScript**, seguindo separação de responsabilidades por scripts e Autoloads para sistemas globais.

---

## Sistemas

| Sistema | Tipo | Responsabilidades |
|---|---|---|
| GameManager | Autoload | Estado global: flores coletadas, checkpoints ativados, contador de mortes e controle do final |
| SaveManager | Autoload | Grava e carrega o progresso em arquivo JSON local (`user://save_game.json`); habilita o botão Continuar |
| SettingsManager | Autoload | Guarda e aplica as opções (áudio, vídeo, contador de mortes e remapeamento de controles) em `user://settings.cfg` |
| AudioManager | Autoload | Reprodução e mistura de músicas e efeitos sonoros |
| TransitionEffect | Autoload | Efeito visual de transição (íris via shader), usado em respawn, troca de trecho e abertura do jogo |
| DialogManager e DreamOverlay | Autoloads | Diálogo com efeito de digitação (placas e eventos pontuais) e sequência visual e textual do sonho no checkpoint |
| Menus e HUD | Autoloads | Menu principal, pausa e opções (com remapeamento de controles); HUD com flores e contador de mortes |
| PlayerController | Script (FSM) | Input, física e animações de Eugene, como Máquina de Estados Finitos (FSM) para controle rigoroso das transições de estado |
| TrechoOrquestrador | Script | Divide cada fase em trechos, instanciados e destruídos dinamicamente; define respawn e limites de cada trecho |
| CameraController | Script | Câmera 2D desacoplada do player, com limites e offset por trecho, e perseguição durante a fuga do enxame |
| SwarmThreat | Script | Controla a sequência de fuga (Fase 3): o enxame avança continuamente e causa dano ao contato |
| Checkpoint | Script (por instância) | Detecção de proximidade, interação, sonho na primeira ativação, bloqueio de controle e gravação do progresso |
| Flower e zona segura | Scripts | Coleta de flores e zona onde a flor fica protegida; contagem centralizada no GameManager |
| Final do jogo | Scripts | Cena do cume (Final Verdadeiro ou Trágico conforme as flores), tela de final com estatísticas e créditos |
| EnemyBase | Script (base) | Classe base para inimigos. O morcego herda desta classe |
| Hazards | Script (via grupo `"hazard"`) | Dano padronizado por contato (espinhos e outros perigos), reutilizável em qualquer objeto do cenário |

---

## Padrões de Projeto Aplicados

### FSM — `PlayerController` e inimigos
O PlayerController (e o Morcego) são implementados como Máquina de Estados Finitos, garantindo que apenas um estado de movimentação esteja ativo por vez e que as transições sejam controladas e previsíveis.

**Estados do PlayerController:** `Idle` · `Run` · `Jump Up` · `Jump Fall` · `Dash` · `Climb` · `Wall Slide`

### Observer — Signals do Godot
Usado extensivamente no projeto: `DialogManager` e `DreamOverlay` emitem sinais de conclusão (`conversation_finished`, por exemplo) que outros sistemas aguardam (`await`) antes de continuar sua própria lógica. Checkpoints e flores comunicam eventos ao `GameManager` e ao HUD sem acoplamento direto — nenhum deles precisa conhecer os detalhes internos uns dos outros.

### Singleton — Autoloads
`GameManager`, `SaveManager`, `SettingsManager`, `AudioManager`, `DialogManager`, `DreamOverlay`, `TransitionEffect`, `HUD` e os menus são registrados como Autoloads no Godot, tornando-os acessíveis globalmente de qualquer cena sem necessidade de referência explícita.

### Reutilização via Grupos
O sistema de Hazards utiliza grupos do Godot (`"hazard"`) para permitir que qualquer objeto do cenário cause dano de forma padronizada, sem precisar herdar de uma classe específica — basta adicionar o objeto ao grupo certo.

---

## Diagrama de Dependências

![[arquitetura_one_last_climb](https://github.com/user-attachments/assets/0bd533b6-fcc8-4d69-943c-5c1e8bb1ddea)](https://github.com/user-attachments/assets/0bd533b6-fcc8-4d69-943c-5c1e8bb1ddea)

*Seta = chamada direta (principais dependências). GameManager e AudioManager são usados por quase todos os sistemas; as setas deles foram omitidas para clareza.*

---

## Tecnologias

| Categoria | Ferramenta |
|---|---|
| Engine | Godot 4.6.1 |
| Linguagem | GDScript |
| Versionamento | Git + GitHub |
| Arte / Sprites | Aseprite (pixel art) |
| Áudio | Audacity / assets livres de royalties |
| Distribuição | Exportação do Godot para Windows e Linux → itch.io |