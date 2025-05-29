<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <title>Zepto – Documentazione per sviluppatori</title>
</head>
<body>

<h1>Documentazione per Sviluppatori - Zepto</h1>

<p>Questa pagina è pensata per chi vuole <strong>modificare o estendere Zepto</strong>, l’editor testuale minimale scritto in C.  
Contiene una descrizione dettagliata delle funzioni, delle scelte progettuali, dei problemi affrontati durante lo sviluppo, e delle possibilità di estensione.</p>

<hr>

<h2>📦 Struttura del Codice</h2>
<ul>
  <li><strong>main()</strong> – Punto di ingresso. Inizializza il terminale, carica il file, chiama <code>editor()</code>.</li>
  <li><strong>editor()</strong> – Ciclo principale. Legge input, aggiorna lo schermo, modifica il buffer.</li>
  <li><strong>draw()</strong> – Ridisegna il contenuto del buffer e la barra di stato.</li>
  <li><strong>read_key()</strong> – Legge i tasti con interpretazione delle sequenze di escape.</li>
  <li><strong>record_change(), undo(), redo()</strong> – Gestione della cronologia delle modifiche.</li>
  <li><strong>load_keywords()</strong> – Carica le parole chiave per la sintassi colorata.</li>
  <li><strong>match_and_print_keyword()</strong> – Riconosce e stampa parole chiave con colore ANSI.</li>
</ul>

<hr>

<h2>🧪 Problemi affrontati</h2>

<h3>1. Gestione delle sequenze di escape</h3>
<p>Molti terminali inviano sequenze complicate (es. <code>ESC [ 1 ; 2 A</code>) per tasti come <code>Shift+Freccia</code>.  
La funzione <code>read_key()</code> decodifica queste sequenze manualmente con <code>getchar()</code> non bloccante.</p>

<h3>2. Undo/Redo efficiente</h3>
<p>Per limitare la memoria, ogni modifica è rappresentata da una struct <code>change</code> con massimo 64 caratteri.  
È un compromesso per supportare cambiamenti piccoli e frequenti senza compromettere la dimensione binaria.</p>

<h3>3. Evidenziazione al volo</h3>
<p>Inizialmente si voleva modificare il buffer inserendo i codici di colore.  
Soluzione scartata: rompe l’editing.  
Ora i codici ANSI sono stampati solo a video con <code>match_and_print_keyword()</code>.</p>

<h3>4. Selezione e input raw</h3>
<p>È stato necessario implementare selezione testuale usando <code>Shift + Frecce</code> e gestire tutto in raw mode, senza dipendere da ncurses.  
Il terminale raw non fornisce direttamente lo stato dei tasti modificatori (es. Shift), quindi è stato fatto parsing diretto delle sequenze.</p>

<hr>

<h2>📌 Estensioni future suggerite</h2>
<ul>
  <li>Supporto per configurazione tramite file di opzioni</li>
  <li>Supporto per più file aperti con switch</li>
  <li>Salvataggio della cronologia</li>
  <li>Evidenziazione sintattica multilingua contemporanea</li>
</ul>

<hr>

<h2>📫 Suggerimenti</h2>
<p>Il progetto è stato pensato per essere leggibile e modificabile da chiunque conosca C base.  
Evita volutamente strutture complesse, puntatori a funzione, e macro invasive.</p>

<p><strong>Contribuisci con una pull request o apri una issue su GitHub!</strong></p>

</body>
</html>
