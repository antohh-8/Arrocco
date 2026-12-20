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
