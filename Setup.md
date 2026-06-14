<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Setup — Como rodar o projeto</h1>
<hr>
<h2>Requisitos</h2>
<ul>
<li><a href="https://godotengine.org/download">Godot 4.x</a> (versão estável mais recente)</li>
<li>Git instalado</li>
<li>Sistema operacional: Windows 10 ou superior</li>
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
<li>A cena principal será carregada automaticamente</li>
</ul>
<hr>
<h2>4. Controles</h2>

Ação | Tecla
-- | --
Mover | A / D ou setas
Pular / Pulo duplo | Espaço / W / seta cima
Dash | E ou Shift + direcional
Wall jump | Pulo ao encostar na parede
Escalada | Aproximar da superfície + direcional
Pausar | Esc


<hr>
<h2>Estrutura de pastas</h2>
<pre><code>Portfolio_Game/
├── Docs/          → GDD, mockups, wireframes e diagramas
├── Scenes/        → cenas do Godot (.tscn)
├── Scripts/       → scripts GDScript (.gd)
├── Sprites/       → assets visuais (pixel art)
├── Audio/         → músicas e efeitos sonoros
└── project.godot  → arquivo de projeto do Godot
</code></pre>
<hr>
<h2>Build Web (itch.io)</h2>
<p>Para exportar como WebGL:</p>
<ol>
<li>No Godot, vá em <strong>Project → Export</strong></li>
<li>Selecione o preset <strong>Web</strong></li>
<li>Clique em <strong>Export Project</strong></li>
<li>Faça o upload da pasta gerada no <a href="https://itch.io/">itch.io</a></li>
</ol>
<blockquote>
<p>O link da build jogável será adicionado aqui quando disponível.</p>
</blockquote>
<hr>
</body>
</html>

---

## Configurações de Pixel Art (já aplicadas no projeto)

As configurações abaixo já estão definidas no `project.godot` e não precisam ser alteradas manualmente:

| Configuração | Valor |
|---|---|
| Resolução base | 320×180 |
| Filtro de textura | Nearest |
| Stretch Mode | viewport |
| Stretch Aspect | keep |
| Snap 2D Transforms | Ativo |
| Snap 2D Vertices | Ativo |

*← [[Decisões](https://claude.ai/chat/Decisoes)](Decisoes) · [[Home](https://claude.ai/chat/Home)](Home)*