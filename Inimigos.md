<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Inimigos e Obstáculos</h1>
<hr>
<h2>Inimigos</h2>

Inimigo | Fase(s) | Comportamento | Regras de colisão
-- | -- | -- | --
Morcego (sozinho) | 2, 4 | Patrulha lateral no ar dentro de uma área delimitada; ao detectar o jogador, exibe um breve indicativo visual de alerta antes de avançar em linha reta | Pular em cima elimina o morcego sem causar dano (stomp). Contato lateral causa dano.
Enxame de morcegos | 3 | Sequência de fuga: uma "parede" representando o enxame avança continuamente, forçando o jogador a se manter à frente dela | Nenhuma forma de stomp válida — qualquer contato causa dano/reinício da sequência.
Estalagmite instável | 3, 4, 5 | Estática no teto; vibra ao jogador se aproximar, cai após alguns segundos | Causa dano em qualquer contato, tanto presa no teto quanto durante a queda.


<hr>
<h2>Regras Gerais de Colisão</h2>
<ul>
<li>O <strong>dash não possui i-frames</strong> — qualquer contato com inimigo durante o dash causa dano normalmente.</li>
<li><strong>Stomp</strong> (pular em cima) funciona apenas em morcegos isolados, nunca no enxame.</li>
<li>A estalagmite causa dano em qualquer contato, esteja ela presa no teto ou caindo — não há momento seguro para tocá-la.</li>
<li>Os <strong>espinhos</strong> também causam dano em qualquer contato.</li>
</ul>
<hr>
<h2>Obstáculos Ambientais</h2>
<ul>
<li>Abismos entre plataformas</li>
<li><strong>Espinhos</strong> (todas as fases): o contato causa dano e reposiciona o jogador no ponto de respawn do trecho, com um leve empurrão para cima</li>
<li><strong>Plataformas flutuantes</strong> (fases 4 e 5): sem cordas ou suportes visíveis; se desfazem pouco depois de o jogador pisar e voltam a aparecer depois de um tempo, exigindo que o jogador não pare sobre elas</li>
<li>Trechos de parede para wall jump obrigatório</li>
</ul>
<hr>
<h2>Derrota e Respawn</h2>
<p>Ao entrar em contato com um inimigo ou cair em um abismo, Eugene é reposicionado no ponto de respawn mais próximo dentro do trecho atual — de forma silenciosa, sem tela de Game Over. Em vez de uma tela preta simples, o momento é marcado por um efeito visual de transição (íris fechando e reabrindo).</p>
<blockquote>
<p><strong>Nota:</strong> pontos de respawn (silenciosos, um por trecho) são diferentes dos checkpoints narrativos (descritos em [[Sonhos-e-Checkpoints]]). Morrer não necessariamente te leva de volta ao último checkpoint com sonho — te leva ao ponto de respawn mais próximo de onde você morreu.</p>
</blockquote>
<hr></body></html><!--EndFragment-->
</body>
</html>