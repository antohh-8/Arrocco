# L’ARROCCO (STORIA E IMPORTANZA)

## Introduzione

Questa breve lezione parlerà dell’arrocco, una mossa legale del re che gli permette di muoversi di due caselle verso una delle due torri per rifugiarsi in un angolo.

#### I DUE TIPI DI ARROCCO:

L’arrocco può essere 

- corto: l’arrocco corto è scritto come 0-0 e tra le due è il più comune e più veloce da fare, visto che (nel minimo teorico) richiede una mossa in meno di quello lungo. Il re si sposta da e1 a g1 se con il bianco e da e8 a g8 se con il nero. Invece la torre si mette al fianco del re, f1 con il bianco e f8 con il nero. Per essere considerato come una mossa legale né il re né la torre possono essere stati mossi prima.
- lungo: l’arrocco lungo è scritto come 0-0-0 ed è l’arrocco che porta il re nell’ala della regina, è più lungo rispetto a quello corto perché richiede di sviluppare 3 pezzi, uno in più dell’arrocco corto, sul piano tattico può essere molto più aggressivo dell’arrocco corto perché prevede un’attivazione molto più centralizzata della torre. Il Re si sposta di due caselle verso l'ala di Donna (da *e1* a *c1* per il Bianco; da *e8* a *c8* per il Nero) e la Torre la scavalca spostandosi di tre caselle (da *a1* a *d1*, oppure da *a8* a *d8*). Come sempre, va mosso prima il Re.

### LA STORIA

negli scacchi antichi l’arrocco non esisteva e il gioco risultava piuttosto lento visto che regina e alfiere si potevano muovere di pochissime caselle. Intorno al [XIII](https://en.wikipedia.org/wiki/Castling#History) secolo in Europa apparve il salto del re, ossia per velocizzare la partita il re una volta per partita aveva il diritto di muoversi di due caselle al posto di una. 

Nel [1400](https://it.wikipedia.org/wiki/Storia_degli_scacchi#Origini_del_gioco_moderno) invece accadde quella che è definita l’inizio dell’era moderna degli scacchi, ossia l’introduzione della regina e degli alfieri come li conosciamo oggi. 

Nel [XVI](https://en.wikipedia.org/wiki/G%C3%B6ttingen_manuscript) secolo invece venne creato l’arrocco a due mosse, ossia prima si spostava la torre e dopo il re, questo metodo però richiedeva due mosse. 

Intorno al [1620](https://en.wikipedia.org/wiki/Castling#History) in Francia o Inghilterra queste due mosse vennero unificate in una sola creando così l’arrocco moderno. 

 in Italia sopravvisse fino alla fine dell'Ottocento una variante molto particolare. Il giocatore poteva scegliere liberamente su quali caselle fermare Re e Torre lungo la prima traversa (purché il Re scavalcasse la Torre), arrivando a **16 possibili combinazioni diverse.**

Con la nascita dei primi tornei ufficiali (Londra 1851) la coesistenza tra  [l’arrocco libero](https://en.wikipedia.org/wiki/Castling#History) e l’arrocco franco-inglese generò diversi problemi agli scacchisti Italiani che furono formalmente obbligati a usare l’arrocco franco-inglese. 

Intorno all’1880 anche l’Italia abbandonò l’arrocco libero e iniziò a usare l’arrocco ufficiale. 

### QUANDO È LEGALE

L’arrocco è possibile solo se:

- il re e la torre coinvolta non si sono mai mossi;
- non ci sono pezzi tra il re e la torre;
- il re non è sotto scacco;
- il re non attraversa né raggiunge una casella attaccata.

## GLI SCOPI PRINCIPALI

 Ha due scopi, 

1. Mettere il re in sicurezza nell’angolo della scacchiera lontano dalla zona di fuoco
2. Attivare la torre mettendola preferibilmente su una colonna aperta 

# QUANDO SCEGLIERE IL LATO

L’arrocco corto è generalmente più veloce da fare perché richiede  una mossa in meno per prepararlo, però l’arrocco lungo porta la torre su una colonna centrale e importante come la d, che spesso è libera ma dipende dall’apertura giocata o dalle scelte tattiche applicate nel mediogioco. 

## PAROLA DALL’AUTORE

Spero che questa breve guida vi sia piaciuta :) <3 

## SULL’AUTORE/ABOUT THE AUTHOR

L’autore ha deciso di tenere privato il proprio nome, lo scrittore ha un rating di 1400 su [chess.com](http://chess.com) (rapid e bullet). E di 1800 su [lichess.org](http://lichess.org) (Rapid e Hyperbullet)  

## NOTA DALL’AUTORE

Questa breve guida è stata scritta senza l’uso di intelligenza artificiale, le fonti storiche sono state trovate da wikipedia, come si può notare dai link ipertestuali nelle date 
<button id="theme-toggle" onclick="toggleTheme()">🌙 Tema scuro</button>

<script>
  const btn = document.getElementById('theme-toggle');
  if (localStorage.getItem('theme') === 'dark') {
    document.body.classList.add('dark-mode');
    btn.textContent = '☀️ Tema chiaro';
  }

  function toggleTheme() {
    document.body.classList.toggle('dark-mode');
    const isDark = document.body.classList.contains('dark-mode');
    btn.textContent = isDark ? '☀️ Tema chiaro' : '🌙 Tema scuro';
    localStorage.setItem('theme', isDark ? 'dark' : 'light');
  }
</script>
<canvas id="chess-canvas" style="position:fixed;top:0;left:0;width:100%;height:100%;pointer-events:none;z-index:99999;"></canvas>

<script>
  // 1. Parte se qualcuno seleziona la parola "scacchi" nel testo
  document.addEventListener('selectionchange', () => {
    const selected = window.getSelection().toString().trim().toLowerCase();
    if (selected === 'scacchi') {
      startChessRain();
    }
  });

  // 2. Parte anche se qualcuno fa triplo clic (o 3 tap veloci da telefono) ovunque nella pagina
  window.addEventListener('click', (e) => {
    if (e.detail === 3) {
      startChessRain();
    }
  });

  let isRaining = false;
  function startChessRain() {
    if (isRaining) return;
    isRaining = true;

    const c = document.getElementById('chess-canvas');
    const ctx = c.getContext('2d');
    c.width = window.innerWidth;
    c.height = window.innerHeight;

    const piecesList = ['♟', '♟', '♟', '♞', '♝', '♜', '♛', '♚'];
    const items = Array.from({ length: 70 }, () => ({
      char: piecesList[Math.floor(Math.random() * piecesList.length)],
      x: Math.random() * c.width,
      y: Math.random() * -c.height,
      size: Math.random() * 24 + 22,
      speed: Math.random() * 4 + 2.5,
      angle: Math.random() * Math.PI * 2,
      spin: (Math.random() - 0.5) * 0.08
    }));

    const interval = setInterval(() => {
      ctx.clearRect(0, 0, c.width, c.height);
      const isDark = document.body.classList.contains('dark-mode');
      ctx.fillStyle = isDark ? '#ffffff' : '#191919';

      items.forEach(p => {
        ctx.save();
        ctx.translate(p.x, p.y);
        ctx.rotate(p.angle);
        ctx.font = `${p.size}px serif`;
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(p.char, 0, 0);
        ctx.restore();

        p.y += p.speed;
        p.angle += p.spin;
      });
    }, 20);

    setTimeout(() => {
      clearInterval(interval);
      ctx.clearRect(0, 0, c.width, c.height);
      isRaining = false;
    }, 6000);
  }
</script>
<div id="reading-bar"></div>

<style>
  #reading-bar {
    position: fixed;
    top: 0;
    left: 0;
    height: 4px;
    width: 0%;
    background: linear-gradient(90deg, #00f2fe, #4facfe, #a855f7);
    box-shadow: 0 0 10px #4facfe, 0 0 20px #a855f7;
    z-index: 100000;
    transition: width 0.08s ease-out;
  }
</style>

<script>
  window.addEventListener('scroll', () => {
    const scrollTop = window.scrollY || document.documentElement.scrollTop;
    const docHeight = document.documentElement.scrollHeight - document.documentElement.clientHeight;
    const scrollPercent = docHeight > 0 ? (scrollTop / docHeight) * 100 : 0;
    document.getElementById('reading-bar').style.width = scrollPercent + '%';
  });
</script>
<div id="spotify-box" style="display:none;position:fixed;bottom:20px;right:20px;z-index:100000;width:300px;border-radius:12px;overflow:hidden;box-shadow:0 8px 24px rgba(0,0,0,0.45);background:#121212;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:6px 12px;background:#191919;color:#1DB954;font-family:sans-serif;font-size:12px;font-weight:bold;">
    <span>🎵 Vibe nascosta</span>
    <button onclick="document.getElementById('spotify-box').style.display='none'" style="background:none;border:none;color:#fff;cursor:pointer;font-size:14px;">✕</button>
  </div>
  <iframe style="border-radius:0 0 12px 12px;display:block;" src="https://spotify.com" width="100%" height="80" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>
</div>

<script>
  window.addEventListener('keydown', (e) => {
    // Si apre/chiude premendo Alt + S (oppure Ctrl + Shift + S)
    if ((e.altKey && e.key.toLowerCase() === 's') || (e.ctrlKey && e.shiftKey && e.key.toLowerCase() === 's')) {
      e.preventDefault();
      const box = document.getElementById('spotify-box');
      box.style.display = (box.style.display === 'none') ? 'block' : 'none';
    }
  });
</script>


  
