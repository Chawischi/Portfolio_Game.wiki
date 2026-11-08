<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Setup — Como rodar o projeto</h1>
<hr>
<h2>Requisitos</h2>
<ul>
<li><a href="https://godotengine.org/download">Godot 4.6.1</a> (a versão usada no projeto)</li>
<li>Git instalado</li>
<li>Sistema operacional: Windows 10 ou superior, ou Linux</li>
<li>Controle (Xbox/PlayStation) — opcional, o jogo também é totalmente jogável no teclado</li>
</ul>
<hr>
<h2>1. Clonar o repositório</h2>
<pre><code class="language-bash">git clone https://github.com/Chawischi/Portfolio_Game.git
cd Portfolio_Game
</code></pre>
<hr>
<h2>2. Abrir no Godot</h2>
<ol>
<li>Abra o <strong>Godot 4</strong></li>
<li>Na tela de projetos, clique em <strong>Import</strong></li>
<li>Navegue até a pasta <code>Portfolio_Game/</code> que você clonou</li>
<li>Selecione o arquivo <code>project.godot</code></li>
<li>Clique em <strong>Import &amp; Edit</strong></li>
</ol>
<hr>
<h2>3. Rodar o projeto</h2>
<ul>
<li>Pressione <strong>F5</strong> ou clique no botão <strong>▶ Play</strong> no canto superior direito</li>
<li>A cena principal (Menu Principal) será carregada automaticamente</li>
</ul>
<hr>
<h2>4. Controles — Teclado e Controle</h2>

Ação | Teclado | Controle
-- | -- | --
Mover | Setas | Analógico esquerdo / D-Pad
Pular / Pulo duplo | C | Botão A (Xbox) / Cross (PlayStation)
Dash | X + direcional | Gatilho direito, RT (R2 no PlayStation) + direcional
Mover para cima/baixo (escalada e direção do dash) | Setas cima/baixo | Analógico esquerdo
Escalada | Z, segurado junto à superfície + direcional | Gatilho esquerdo, LT (L2 no PlayStation)
Wall jump | Pulo (C), pressionado ao encostar na parede | Botão A, pressionado ao encostar na parede
Interagir (checkpoint, placas) | E | Botão A
Pausar | Esc | Botão Start / Options


<blockquote>
<p><strong>Nota:</strong> Snap 2D Transforms foi desativado deliberadamente para corrigir um tremor visual no sprite do player durante movimentos contínuos (Run, Wall Slide), causado por conflito com a física fracionária. Snap 2D Vertices permanece ativo, preservando a nitidez de tiles e formas geométricas.</p>
</blockquote>
<hr>
<h2>Nota importante ao criar novos TileMapLayers</h2>
<p>Ao configurar a colisão de um novo <code>TileMapLayer</code> (paredes escaláveis, principalmente), ajuste o campo <strong>Physics Quadrant Size</strong> (Inspector → Physics) para um valor alto (ex: <code>999</code>), em vez do padrão (<code>16</code>). O valor padrão cria fronteiras internas de colisão a cada 128px, causando travamentos aleatórios durante escalada contínua.</p></body></html><!--EndFragment-->
</body>
</html># Setup — Como rodar o projeto

---

## Requisitos

- [[Godot 4.6.1](https://godotengine.org/download)](https://godotengine.org/download) (a versão usada no projeto)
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
| Mover | Setas | Analógico esquerdo / D-Pad |
| Pular / Pulo duplo | C | Botão A (Xbox) / Cross (PlayStation) |
| Dash | X + direcional | Gatilho direito, RT (R2 no PlayStation) + direcional |
| Mover para cima/baixo (escalada e direção do dash) | Setas cima/baixo | Analógico esquerdo |
| Escalada | Z, segurado junto à superfície + direcional | Gatilho esquerdo, LT (L2 no PlayStation) |
| Wall jump | Pulo (C), pressionado ao encostar na parede | Botão A, pressionado ao encostar na parede |
| Interagir (checkpoint, placas) | E | Botão A |
| Pausar | Esc | Botão Start / Options |

> Todos os controles são remapeáveis pela tela de Opções, tanto no teclado quanto no controle. No controle, o botão B é reservado para voltar e cancelar nos menus e não pode ser atribuído a uma ação.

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

Para gerar as builds distribuídas no [itch.io](https://itch.io/):

1. No Godot, vá em **Project → Export**
2. Selecione o preset **Windows Desktop** ou **Linux**
3. Clique em **Export Project**
4. Faça o upload do arquivo gerado no [[itch.io](https://f3lic.itch.io/one-last-climb)](https://itch.io/)

> A build jogável (Windows e Linux) está disponível em [itch.io](https://f3lic.itch.io/one-last-climb).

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