# Setup — Como rodar o projeto

---

## Requisitos

- [Godot 4.6.1](https://godotengine.org/download) (a versão usada no projeto)
- Git instalado
- Sistema operacional: Windows 10 ou superior, ou Linux
- Controle (Xbox/PlayStation) — opcional, o jogo também é totalmente jogável no teclado

---

## 1. Clonar o repositório

```bash
git clone https://github.com/Chawischi/Portfolio_Game.git
cd Portfolio_Game
```

---

## 2. Abrir no Godot

1. Abra o **Godot 4**
2. Na tela de projetos, clique em **Import**
3. Navegue até a pasta `Portfolio_Game/` que você clonou
4. Selecione o arquivo `project.godot`
5. Clique em **Import & Edit**

---

## 3. Rodar o projeto

- Pressione **F5** ou clique no botão **▶ Play** no canto superior direito
- A cena principal (Menu Principal) será carregada automaticamente

---

## 4. Controles — Teclado e Controle

| Ação | Teclado | Controle |
|---|---|---|
| Mover | A / D ou setas | Analógico esquerdo / D-Pad |
| Mover para cima/baixo (escalada e direção do dash) | W / S | Analógico esquerdo |
| Pular / Pulo duplo | Espaço | Botão A / Cross |
| Dash | Shift | Gatilho (LT ou RT, configurável) |
| Escalada | Ctrl (ou tecla configurável) | Gatilho (LT ou RT, configurável) |
| Wall jump | Pulo, pressionado ao encostar na parede | Botão A / Cross, pressionado ao encostar na parede |
| Interagir (checkpoint, placas) | E | Botão Triângulo / Y |
| Pausar | Esc | Botão Start / Options |

> Todos os controles são remapeáveis pela tela de Opções, tanto no teclado quanto no controle.

---

## Estrutura de pastas

```
Portfolio_Game/
├── Docs/          → GDD, mockups, wireframes e diagramas
├── Scenes/        → cenas do Godot (.tscn)
├── Scripts/       → scripts GDScript (.gd)
├── Sprites/       → assets visuais (pixel art)
├── Audio/         → músicas e efeitos sonoros
├── Fonts/         → fonte pixel art customizada
└── project.godot  → arquivo de projeto do Godot
```

---

## Exportar o jogo (Windows e Linux)

Para gerar as builds distribuídas no itch.io:

1. No Godot, vá em **Project → Export**
2. Selecione o preset **Windows Desktop** ou **Linux**
3. Clique em **Export Project**
4. Faça o upload do arquivo gerado no [itch.io](https://itch.io/)

> O link da build jogável será adicionado aqui quando disponível.

---

## Configurações de Pixel Art (já aplicadas no projeto)

As configurações abaixo já estão definidas no `project.godot` e não precisam ser alteradas manualmente:

| Configuração | Valor |
|---|---|
| Resolução base | 320×180 |
| Filtro de textura | Nearest |
| Stretch Mode | viewport |
| Stretch Aspect | keep |
| Snap 2D Transforms | **Desativado** |
| Snap 2D Vertices | Ativo |

> **Nota:** Snap 2D Transforms foi desativado deliberadamente para corrigir um tremor visual no sprite do player durante movimentos contínuos (Run, Wall Slide), causado por conflito com a física fracionária. Snap 2D Vertices permanece ativo, preservando a nitidez de tiles e formas geométricas.

---

## Nota importante ao criar novos TileMapLayers

Ao configurar a colisão de um novo `TileMapLayer` (paredes escaláveis, principalmente), ajuste o campo **Physics Quadrant Size** (Inspector → Physics) para um valor alto (ex: `999`), em vez do padrão (`16`). O valor padrão cria fronteiras internas de colisão a cada 128px, causando travamentos aleatórios durante escalada contínua.