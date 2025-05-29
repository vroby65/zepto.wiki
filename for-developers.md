<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Zepto – Developer Documentation</title>
</head>
<body>

<h1>Developer Documentation – Zepto</h1>

<p>This page is aimed at developers who want to <strong>modify or extend Zepto</strong>, the ultra-minimal text editor written in C.  
It includes a detailed description of functions, design decisions, encountered problems, and extensibility options.</p>

<hr>

<h2>📦 Code Structure</h2>
<ul>
  <li><strong>main()</strong> – Entry point. Sets up terminal, loads file, calls <code>editor()</code>.</li>
  <li><strong>editor()</strong> – Main loop. Reads input, updates screen, edits buffer.</li>
  <li><strong>draw()</strong> – Renders buffer and status bar.</li>
  <li><strong>read_key()</strong> – Reads keys, parses escape sequences.</li>
  <li><strong>record_change(), undo(), redo()</strong> – Change history system.</li>
  <li><strong>load_keywords()</strong> – Loads syntax keywords from config files.</li>
  <li><strong>match_and_print_keyword()</strong> – Highlights matching keywords using ANSI colors.</li>
</ul>

<hr>

<h2>🧪 Challenges Faced</h2>

<h3>1. Escape sequence parsing</h3>
<p>Many terminals send complex sequences (e.g., <code>ESC [ 1 ; 2 A</code>) for keys like <code>Shift+Arrow</code>.  
<code>read_key()</code> manually decodes these using non-blocking <code>getchar()</code>.</p>

<h3>2. Efficient undo/redo</h3>
<p>To limit memory, each change is represented as a <code>change</code> struct limited to 64 bytes.  
This balances memory use with frequent small edits.</p>

<h3>3. Live syntax highlighting</h3>
<p>Initially we tried injecting ANSI codes into the buffer.  
That broke editing logic.  
The final version prints colors live during rendering only via <code>match_and_print_keyword()</code>.</p>

<h3>4. Selection and raw input</h3>
<p>Text selection with <code>Shift + Arrows</code> had to be implemented manually in raw mode, with escape parsing since modifier keys are not directly reported in raw input.</p>

<hr>

<h2>📌 Suggested Extensions</h2>
<ul>
  <li>Configurable settings via file</li>
  <li>Multiple file tabs</li>
  <li>Undo history saved to disk</li>
  <li>Multilanguage syntax support</li>
</ul>

<hr>

<h2>📫 Contributing Tips</h2>
<p>The project was designed to be readable and editable by anyone with basic C knowledge.  
Complex constructs and deep abstraction are deliberately avoided.</p>

<p><strong>Send a pull request or open an issue on GitHub to contribute!</strong></p>

</body>
</html>
