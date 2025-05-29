<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
</head>
<body>

<h1>Zepto - Editor di testo minimale in C</h1>

<p><strong>Zepto</strong> è un editor di testo da terminale, scritto interamente in C, progettato per essere <strong>estremamente leggero</strong>, <strong>auto-contenuto</strong> e <strong>senza dipendenze esterne</strong>.<br>
Non utilizza librerie come <code>ncurses</code>, ma si affida direttamente alle <strong>sequenze di escape ANSI</strong> e al <strong>raw mode del terminale</strong> per ottenere una gestione precisa e minimale dell’interfaccia.</p>

<hr>

<h2>🎯 Obiettivo del Progetto</h2>
<p>Lo scopo principale di Zepto è fornire un editor di testo:</p>
<ul>
  <li>Compatto: dimensioni <strong>inferiori a 20 KB</strong></li>
  <li>Portabile: funziona ovunque esista una shell POSIX compatibile</li>
  <li>Funzionale: include <strong>undo/redo</strong>, <strong>copia/incolla</strong>, <strong>evidenziazione della sintassi</strong>, <strong>barra di stato</strong>, <strong>numeri di linea</strong>, <strong>selezione del testo</strong></li>
  <li>Accessibile: scritto in puro C, facilmente leggibile e modificabile</li>
</ul>

<hr>

<h2>🔧 Funzionalità principali</h2>

<h3>Modalità terminale raw</h3>
<p>Zepto imposta il terminale in modalità <strong>raw</strong>, disabilitando la canonica interpretazione dei caratteri (<code>ICANON</code>) e l'eco (<code>ECHO</code>).<br>
Questo permette di leggere i tasti <strong>uno per uno</strong>, inclusi i caratteri di controllo (<code>Ctrl+X</code>, <code>Esc</code>, ecc.), senza aspettare un <code>\n</code>.</p>

<pre><code>tcgetattr(0, &orig);
cfmakeraw(&raw);
tcsetattr(0, TCSANOW, &raw);
</code></pre>

<h3>Gestione del cursore e colori con escape ANSI</h3>
<p>Tutto il disegno dello schermo avviene manualmente con <strong>codici di escape ANSI</strong>:</p>

<table border="1">
  <thead>
    <tr><th>Funzione</th><th>Codice ANSI</th></tr>
  </thead>
  <tbody>
    <tr><td>Spostamento cursore</td><td><code>\033[H</code>, <code>\033[&lt;r&gt;;&lt;c&gt;H</code></td></tr>
    <tr><td>Cancellazione linea</td><td><code>\033[K</code></td></tr>
    <tr><td>Inversione colore (selez.)</td><td><code>\033[7m</code>, <code>\033[0m</code></td></tr>
    <tr><td>Colori testo</td><td><code>\033[31m</code>, <code>\033[34m</code></td></tr>
    <tr><td>Nascondi/mostra cursore</td><td><code>\033[?25l</code>, <code>\033[?25h</code></td></tr>
  </tbody>
</table>

<h3>Evidenziazione della sintassi</h3>
<p>La sintassi è definita tramite <strong>file di configurazione</strong> nella cartella:</p>
<pre><code>~/.config/zepto/language/</code></pre>

<p>Ogni file ha estensione <code>.config</code> e contiene righe del tipo:</p>
<pre><code>if 31
while 34
return 32</code></pre>

<p>Quando Zepto rileva l'estensione del file (es. <code>.c</code>, <code>.py</code>...), carica il file relativo (<code>c.config</code>, <code>python.config</code>, ecc.) e applica il colore corrispondente alle parole chiave trovate nel testo.</p>

<p>L'evidenziazione è <strong>al volo</strong>, integrata nel rendering del buffer, senza modificare il contenuto originale.</p>

<h3>Sistema di Undo/Redo</h3>
<p>Le modifiche sono registrate in uno stack di strutture <code>change</code>, che memorizzano:</p>
<ul>
  <li>Posizione</li>
  <li>Contenuto precedente e successivo</li>
  <li>Lunghezza prima/dopo la modifica</li>
</ul>

<p>La funzione <code>record_change()</code> è chiamata ogni volta che il buffer viene modificato.<br>
Con <code>Ctrl+Z</code> si effettua l’<strong>undo</strong>, con <code>Ctrl+Y</code> il <strong>redo</strong>.</p>

<h3>Selezione e Copia/Incolla</h3>
<p>Zepto supporta la <strong>selezione di testo</strong> tramite <code>Shift + Frecce</code>.</p>

<p>Comandi:</p>
<ul>
  <li><code>Ctrl+C</code> → copia</li>
  <li><code>Ctrl+X</code> → taglia</li>
  <li><code>Ctrl+V</code> → incolla</li>
</ul>

<p>La selezione è visualizzata in modalità <strong>inversa</strong> (<code>\033[7m</code>).</p>

<h3>Altre funzionalità</h3>
<ul>
  <li><strong>Ricerca nel testo</strong>: con <code>F7</code>, viene richiesto l’input nella barra di stato</li>
  <li><strong>Salvataggio</strong>: <code>F2</code> salva, <code>F10</code> salva ed esce</li>
  <li><strong>Navigazione avanzata</strong>: <code>Home</code>, <code>End</code>, <code>PageUp</code>, <code>PageDown</code>, <code>Ctrl+Frecce</code></li>
  <li><strong>Numeri di riga</strong>: margine sinistro colorato con il numero della riga corrente</li>
</ul>

<hr>

<h2>🛠️ Compilazione</h2>
<p>Per compilare Zepto, è sufficiente lanciare:</p>
<pre><code>./build</code></pre>

<p>Il file <code>build</code> è uno script minimale che compila <code>zepto.c</code> in un binario:</p>
<pre><code>gcc -Os -o zepto zepto.c</code></pre>

<hr>

<h2>📥 Installazione</h2>
<p>Per installare il binario e i file di sintassi nel sistema locale, eseguire:</p>
<pre><code>./install</code></pre>

<p>Copia:</p>
<ul>
  <li><code>zepto</code> in <code>/usr/local/bin</code></li>
  <li><code>language/</code> in <code>~/.config/zepto/language/</code></li>
</ul>

<hr>

<h2>📂 Struttura dei file</h2>
<ul>
  <li><code>zepto.c</code> – sorgente principale</li>
  <li><code>build</code> – script di compilazione</li>
  <li><code>install</code> – script di installazione/configurazione</li>
  <li><code>language/</code> – file <code>.config</code> per evidenziazione sintassi</li>
</ul>

<hr>

<h2>⌨️ Mappatura tasti</h2>
<table border="1">
  <thead>
    <tr><th>Tasto</th><th>Azione</th></tr>
  </thead>
  <tbody>
    <tr><td>Esc</td><td>Esce senza salvare</td></tr>
    <tr><td>F2</td><td>Salva</td></tr>
    <tr><td>F10</td><td>Salva ed esce</td></tr>
    <tr><td>F7</td><td>Ricerca</td></tr>
    <tr><td>Ctrl+Z / Ctrl+Y</td><td>Undo / Redo</td></tr>
    <tr><td>Ctrl+C / Ctrl+X / Ctrl+V</td><td>Copia / Taglia / Incolla</td></tr>
    <tr><td>Shift + ←→</td><td>Selezione testo</td></tr>
    <tr><td>PgUp / PgDn</td><td>Scroll verticale</td></tr>
  </tbody>
</table>

<hr>

<h2>📜 Licenza</h2>
<p>Zepto è rilasciato sotto licenza <strong>MIT</strong>.<br>
Puoi usarlo, modificarlo e distribuirlo liberamente.</p>

<hr>

<h2>🧠 Conclusioni</h2>
<p>Zepto non è un clone di <code>nano</code>, <code>vi</code> o <code>micro</code>. È un editor <strong>dichiaratamente minimale</strong> e progettato per:</p>
<ul>
  <li>Ambienti di recupero</li>
  <li>Shell embedded</li>
  <li>Sviluppatori nostalgici dei sistemi testuali</li>
  <li>Chi cerca un editor C davvero didattico</li>
</ul>

<p>Se vuoi contribuire, segnalare bug o proporre miglioramenti, sentiti libero di aprire una issue o una pull request.</p>

<p><strong>Buona scrittura!</strong></p>

</body>
</html>
