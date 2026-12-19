---
marp: true
theme: default
size: 16:9
paginate: true
footer: "Informatica · Classe 1ª — Gli algoritmi"
style: |
  :root {
    --bg: #fafafa;
    --surface: #ffffff;
    --ink: #171717;
    --muted: #666666;
    --line: #e5e5e5;
    --accent: #2563eb;
    --accent-soft: #eff6ff;
    --ok: #15803d;
    --ok-soft: #dcfce7;
    --err: #b91c1c;
    --err-soft: #fee2e2;
    --warn: #b45309;
    --warn-soft: #fef3c7;
  }
  section {
    background: var(--bg);
    color: var(--ink);
    font-family: 'Inter', 'Segoe UI', system-ui, -apple-system, sans-serif;
    padding: 58px 76px 52px;
    font-size: 24px;
    line-height: 1.45;
    justify-content: flex-start;
  }
  section::after {
    font-size: 13px;
    color: #999999;
    right: 76px;
    bottom: 24px;
  }
  footer {
    left: 76px;
    bottom: 24px;
    font-size: 13px;
    color: #999999;
  }
  section.lead {
    justify-content: center;
    padding: 76px 96px;
  }
  section.lead footer,
  section.lead::after {
    display: none;
  }
  h1 {
    font-size: 72px;
    font-weight: 700;
    letter-spacing: -0.04em;
    line-height: 1.05;
    margin: 0 0 18px;
    color: var(--ink);
  }
  h2 {
    font-size: 38px;
    font-weight: 650;
    letter-spacing: -0.03em;
    line-height: 1.15;
    margin: 0 0 26px;
    color: var(--ink);
  }
  h3 {
    font-size: 20px;
    font-weight: 600;
    margin: 0 0 8px;
    color: var(--ink);
  }
  p {
    margin: 0 0 14px;
  }
  .eyebrow {
    font-size: 13px;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--accent);
    margin: 0 0 14px;
  }
  .subtitle {
    font-size: 28px;
    color: var(--muted);
    font-weight: 400;
    max-width: 720px;
    margin: 0 0 36px;
  }
  .meta {
    font-size: 16px;
    color: var(--muted);
    border-top: 1px solid var(--line);
    padding-top: 18px;
    display: inline-block;
  }
  .big-quote {
    font-size: 36px;
    font-weight: 500;
    line-height: 1.32;
    letter-spacing: -0.02em;
    border-left: 4px solid var(--accent);
    padding-left: 28px;
    margin: 18px 0 40px;
    max-width: 960px;
  }
  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
  }
  .grid-3 {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
  }
  .grid-4 {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
  }
  .card {
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 22px 24px;
  }
  .card-muted {
    background: transparent;
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 22px 24px;
  }
  .card p, .card-muted p {
    font-size: 18px;
    color: var(--muted);
    margin: 0;
  }
  .num {
    font-family: 'JetBrains Mono', 'Cascadia Code', ui-monospace, monospace;
    font-size: 14px;
    font-weight: 600;
    color: var(--accent);
    margin-bottom: 10px;
    display: block;
  }
  .pill {
    display: inline-block;
    font-size: 14px;
    font-weight: 600;
    color: var(--accent);
    background: var(--accent-soft);
    padding: 4px 12px;
    border-radius: 999px;
    margin-right: 8px;
  }
  .pill-dark {
    background: var(--ink);
    color: #fff;
  }
  .flow-row {
    display: flex;
    align-items: center;
    gap: 18px;
    margin: 18px 0 34px;
  }
  .flow-box {
    flex: 1;
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 20px;
    text-align: center;
  }
  .flow-box.accent {
    border-color: var(--accent);
    background: var(--accent-soft);
  }
  .flow-box strong {
    display: block;
    font-size: 22px;
    margin-bottom: 4px;
  }
  .flow-box span {
    font-size: 15px;
    color: var(--muted);
  }
  .flow-arrow {
    color: var(--muted);
    font-size: 28px;
    font-weight: 300;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 18px;
    background: var(--surface);
    border-radius: 10px;
    overflow: hidden;
  }
  th, td {
    text-align: left;
    padding: 13px 18px;
    border-bottom: 1px solid var(--line);
  }
  th {
    font-size: 13px;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--muted);
    font-weight: 600;
    background: #f5f5f5;
  }
  tr:last-child td {
    border-bottom: none;
  }
  .code-block {
    font-family: 'JetBrains Mono', 'Cascadia Code', ui-monospace, monospace;
    font-size: 16px;
    line-height: 1.7;
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 16px 20px;
    color: var(--ink);
    white-space: pre;
  }
  .note-strip {
    margin-top: 22px;
    font-size: 16px;
    color: var(--muted);
    border-left: 2px solid var(--line);
    padding-left: 14px;
  }
  /* Interactive base */
  .interactive-wrap {
    margin-top: 6px;
  }
  .btn {
    appearance: none;
    border: 1px solid var(--line);
    background: var(--surface);
    color: var(--ink);
    font-family: inherit;
    font-size: 15px;
    font-weight: 600;
    padding: 9px 16px;
    border-radius: 8px;
    cursor: pointer;
    transition: background 0.15s, border-color 0.15s, color 0.15s;
  }
  .btn:hover {
    border-color: #a3a3a3;
    background: #f3f3f3;
  }
  .btn:disabled {
    opacity: 0.45;
    cursor: not-allowed;
  }
  .btn-primary {
    background: var(--accent);
    border-color: var(--accent);
    color: #fff;
  }
  .btn-primary:hover {
    background: #1d4ed8;
    border-color: #1d4ed8;
  }
  .btn-sm {
    padding: 4px 10px;
    font-size: 14px;
    border-radius: 6px;
  }
  .btn-row {
    display: flex;
    gap: 10px;
    align-items: center;
    flex-wrap: wrap;
    margin-top: 14px;
  }
  .feedback {
    font-size: 16px;
    font-weight: 500;
    padding: 8px 14px;
    border-radius: 8px;
    display: inline-block;
    min-height: 20px;
  }
  .feedback.ok { background: var(--ok-soft); color: var(--ok); }
  .feedback.err { background: var(--err-soft); color: var(--err); }
  .feedback.warn { background: var(--warn-soft); color: var(--warn); }
  .feedback.info { background: var(--accent-soft); color: var(--accent); }
  /* Widget 1: Reorder pasta */
  .step-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
    max-width: 820px;
  }
  .step-item {
    display: flex;
    align-items: center;
    gap: 14px;
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 11px 16px;
    font-size: 19px;
    transition: border-color 0.15s, background 0.15s;
  }
  .step-item.correct { border-color: var(--ok); background: var(--ok-soft); }
  .step-item.wrong { border-color: var(--err); background: var(--err-soft); }
  .step-idx {
    font-family: 'JetBrains Mono', ui-monospace, monospace;
    font-size: 14px;
    font-weight: 700;
    color: var(--muted);
    width: 24px;
  }
  .step-text { flex: 1; }
  .step-actions { display: flex; gap: 6px; }
  /* Widget 2: Ambiguity quiz */
  .quiz-list {
    display: flex;
    flex-direction: column;
    gap: 14px;
  }
  .quiz-card {
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 16px 20px;
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 10px 20px;
    align-items: center;
  }
  .quiz-phrase {
    font-size: 20px;
    font-weight: 500;
  }
  .quiz-btns {
    display: flex;
    gap: 8px;
  }
  .quiz-msg {
    grid-column: 1 / -1;
    font-size: 15px;
    color: var(--muted);
    display: none;
    padding-top: 6px;
    border-top: 1px solid var(--line);
  }
  .quiz-msg.show { display: block; }
  .quiz-card.ok { border-color: var(--ok); background: #f0fdf4; }
  .quiz-card.err { border-color: var(--err); background: #fef2f2; }
  /* Widget 3: Robot grid */
  .robot-layout {
    display: grid;
    grid-template-columns: 330px 1fr;
    gap: 36px;
    align-items: start;
  }
  .robot-grid {
    display: grid;
    grid-template-columns: repeat(5, 62px);
    grid-template-rows: repeat(5, 62px);
    gap: 4px;
    background: var(--line);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 4px;
    width: fit-content;
  }
  .cell {
    background: var(--surface);
    border-radius: 6px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 24px;
    position: relative;
  }
  .cell.wall { background: #262626; }
  .cell.goal { background: #fef9c3; }
  .cell.visited { background: var(--accent-soft); }
  .bot {
    width: 34px;
    height: 34px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--accent);
    color: #fff;
    border-radius: 8px;
    font-size: 18px;
    font-weight: 700;
    transition: transform 0.22s ease;
  }
  .queue-box {
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 12px 14px;
    min-height: 92px;
    margin-top: 12px;
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    align-content: flex-start;
  }
  .q-chip {
    font-family: 'JetBrains Mono', ui-monospace, monospace;
    font-size: 13px;
    padding: 4px 10px;
    border-radius: 6px;
    background: #f5f5f5;
    border: 1px solid var(--line);
  }
  .q-chip.active {
    background: var(--accent);
    border-color: var(--accent);
    color: #fff;
  }
  .q-chip.fail {
    background: var(--err);
    border-color: var(--err);
    color: #fff;
  }
  .lvl-toggle {
    display: flex;
    gap: 6px;
    margin-bottom: 12px;
  }
  .lvl-toggle .btn.active {
    background: var(--ink);
    border-color: var(--ink);
    color: #fff;
  }
  /* Widget 4: Max debugger */
  .dbg-layout {
    display: grid;
    grid-template-columns: 1.05fr 0.95fr;
    gap: 32px;
    align-items: start;
  }
  .pseudo {
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 14px 10px;
    font-family: 'JetBrains Mono', 'Cascadia Code', ui-monospace, monospace;
    font-size: 16px;
    line-height: 1.55;
  }
  .p-line {
    padding: 5px 14px;
    border-radius: 6px;
    white-space: pre;
    color: #333;
    transition: background 0.15s;
  }
  .p-line.active {
    background: var(--accent-soft);
    color: var(--accent);
    font-weight: 600;
  }
  .nums-row {
    display: flex;
    gap: 12px;
    margin: 12px 0 20px;
  }
  .num-tile {
    width: 68px;
    height: 68px;
    border-radius: 12px;
    border: 2px solid var(--line);
    background: var(--surface);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    font-size: 26px;
    font-weight: 700;
    position: relative;
  }
  .num-tile small {
    font-size: 11px;
    font-weight: 600;
    color: var(--muted);
    position: absolute;
    bottom: 5px;
  }
  .num-tile.curr {
    border-color: var(--accent);
    background: var(--accent-soft);
  }
  .num-tile.done {
    opacity: 0.55;
  }
  .vars-row {
    display: flex;
    gap: 14px;
    margin-bottom: 14px;
  }
  .var-box {
    flex: 1;
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 12px 16px;
  }
  .var-label {
    font-family: 'JetBrains Mono', ui-monospace, monospace;
    font-size: 13px;
    color: var(--muted);
  }
  .var-val {
    font-family: 'JetBrains Mono', ui-monospace, monospace;
    font-size: 28px;
    font-weight: 700;
    color: var(--ink);
  }
  .var-box.changed {
    border-color: var(--ok);
    background: var(--ok-soft);
  }
  .dbg-explain {
    font-size: 16px;
    color: var(--muted);
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 12px 16px;
    min-height: 54px;
  }
  .takeaways {
    display: flex;
    flex-direction: column;
    gap: 18px;
    margin-top: 12px;
  }
  .takeaway {
    display: grid;
    grid-template-columns: 64px 1fr;
    gap: 20px;
    align-items: baseline;
    padding-bottom: 18px;
    border-bottom: 1px solid var(--line);
  }
  .takeaway:last-child { border-bottom: none; }
  .takeaway .big-num {
    font-family: 'JetBrains Mono', ui-monospace, monospace;
    font-size: 28px;
    font-weight: 700;
    color: var(--accent);
  }
  .takeaway strong {
    display: block;
    font-size: 24px;
    margin-bottom: 4px;
  }
  .takeaway span {
    font-size: 18px;
    color: var(--muted);
  }
  .timeline {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 0;
    margin-top: 38px;
    border-top: 2px solid var(--line);
    padding-top: 22px;
  }
  .t-step { padding-right: 24px; }
  .t-year {
    font-family: 'JetBrains Mono', ui-monospace, monospace;
    font-size: 15px;
    font-weight: 700;
    color: var(--accent);
    margin-bottom: 6px;
  }
  .t-word { font-size: 24px; font-weight: 650; margin-bottom: 4px; }
  .t-desc { font-size: 16px; color: var(--muted); }
---

<!-- _class: lead -->

<p class="eyebrow">Informatica · Classe 1ª Superiore</p>

# Algoritmi

<p class="subtitle">L'arte di risolvere problemi, passo dopo passo — prima ancora di scrivere una riga di codice.</p>

<span class="meta">Lezione introduttiva · 45–60 min · Include attività interattive</span>

<!-- Note docente (1 min): Accogli i ragazzi e chiarisci che oggi non si scriverà codice: si impara a pensare in modo ordinato e preciso. -->

---

<p class="eyebrow">01 · Per iniziare</p>

## Cosa hanno in comune queste tre cose?

<div class="grid-3" style="margin-top: 46px;">
  <div class="card">
    <span class="num">A</span>
    <h3>Una ricetta di cucina</h3>
    <p>Ingredienti, dosi e passaggi precisi per arrivare a un piatto.</p>
  </div>
  <div class="card">
    <span class="num">B</span>
    <h3>Google Maps</h3>
    <p>Partenza, traffico e strade per calcolare il percorso migliore.</p>
  </div>
  <div class="card">
    <span class="num">C</span>
    <h3>Il feed di TikTok</h3>
    <p>Segnali di interesse per decidere quale video mostrarti subito dopo.</p>
  </div>
</div>

<p class="note-strip" style="margin-top: 44px;">Tutte seguono una <strong>procedura precisa</strong>: dati in ingresso, passi ordinati, un risultato finale.</p>

<!-- Note docente (2 min): Prima di mostrare la risposta o la frase in basso, chiedi a voce cosa collega una ricetta, un navigatore e un social network. -->

---

<p class="eyebrow">02 · Attività interattiva</p>

## L'ordine conta: come si prepara la pasta?

<div class="interactive-wrap" id="pasta-widget">
  <div class="step-list" id="pasta-list"></div>
  <div class="btn-row">
    <button type="button" class="btn btn-primary" id="pasta-check">Verifica ordine</button>
    <button type="button" class="btn" id="pasta-shuffle">Rimescola</button>
    <span class="feedback" id="pasta-feedback"></span>
  </div>
</div>

<!-- Note docente (4 min): Chiama un volontario alla LIM oppure decidi l'ordine insieme alla classe. Chiedi: "Cosa succede se scoliamo la pasta prima di metterla nell'acqua?" -->

---

<p class="eyebrow">03 · Definizione</p>

## Che cos'è un algoritmo?

<div class="big-quote">
  Un algoritmo è una <strong>sequenza finita</strong> di istruzioni <strong>chiare e ordinate</strong> che permette di risolvere un problema.
</div>

<div class="grid-3">
  <div class="card-muted">
    <span class="num">01</span>
    <h3>Finita</h3>
    <p>A un certo punto termina sempre. Non gira all'infinito.</p>
  </div>
  <div class="card-muted">
    <span class="num">02</span>
    <h3>Chiara</h3>
    <p>Ogni passo ha un solo significato possibile, senza dubbi.</p>
  </div>
  <div class="card-muted">
    <span class="num">03</span>
    <h3>Ordinata</h3>
    <p>Cambiare l'ordine delle istruzioni cambia il risultato.</p>
  </div>
</div>

<!-- Note docente (3 min): Fai riscrivere o leggere la definizione con parole proprie. Sottolinea che non riguarda solo i computer. -->

---

<p class="eyebrow">04 · Una curiosità</p>

## Da dove viene la parola *algoritmo*?

<p style="font-size: 23px; color: var(--muted); max-width: 820px; margin-top: 8px;">Non c'entrano i computer moderni: deriva dal nome di <strong>Muhammad ibn Musa al-Khwarizmi</strong>, matematico persiano vissuto oltre 1200 anni fa.</p>

<div class="timeline">
  <div class="t-step">
    <div class="t-year">IX secolo</div>
    <div class="t-word">al-Khwarizmi</div>
    <div class="t-desc">Descrive regole precise per eseguire calcoli e risolvere equazioni.</div>
  </div>
  <div class="t-step">
    <div class="t-year">Medioevo</div>
    <div class="t-word">Algorismus</div>
    <div class="t-desc">Traduzione latina del suo nome nei testi europei di matematica.</div>
  </div>
  <div class="t-step">
    <div class="t-year">Oggi</div>
    <div class="t-word">Algoritmo</div>
    <div class="t-desc">Qualsiasi procedimento passo-passo per risolvere un problema.</div>
  </div>
</div>

<!-- Note docente (2 min): Cenno leggero per far capire che l'idea di algoritmo è antica quanto la matematica. La stessa opera ci ha dato anche la parola "algebra". -->

---

<p class="eyebrow">05 · Struttura</p>

## Lo schema base di ogni algoritmo

<div class="flow-row">
  <div class="flow-box">
    <strong>Input</strong>
    <span>Dati di partenza</span>
  </div>
  <div class="flow-arrow">→</div>
  <div class="flow-box accent">
    <strong>Passi</strong>
    <span>L'algoritmo vero e proprio</span>
  </div>
  <div class="flow-arrow">→</div>
  <div class="flow-box">
    <strong>Output</strong>
    <span>Risultato finale</span>
  </div>
</div>

| Esempio | Input | Output |
| :--- | :--- | :--- |
| Preparare la pasta | Acqua, pasta, sale | Piatto pronto |
| Navigatore GPS | Partenza e destinazione | Percorso più rapido |
| Login a un sito | Username e password | Accesso consentito o negato |

<!-- Note docente (3 min): Chiedi agli studenti un quarto esempio dal loro quotidiano (es. videogioco, lavatrice, calcolatrice) e identifica con loro input e output. -->

---

<p class="eyebrow">06 · Proprietà</p>

## Le 4 caratteristiche fondamentali

<div class="grid-2" style="margin-top: 12px;">
  <div class="card">
    <span class="num">01 · FINITEZZA</span>
    <h3>Deve finire</h3>
    <p>Il numero di passi è limitato: prima o poi si arriva a una conclusione.</p>
  </div>
  <div class="card">
    <span class="num">02 · NON AMBIGUITÀ</span>
    <h3>Nessun dubbio</h3>
    <p>Ogni istruzione va scritta in modo che tutti la interpretino nello stesso modo.</p>
  </div>
  <div class="card">
    <span class="num">03 · ESEGUIBILITÀ</span>
    <h3>Passi possibili</h3>
    <p>Chi esegue l'algoritmo (persona o macchina) deve essere capace di fare ogni azione.</p>
  </div>
  <div class="card">
    <span class="num">04 · DETERMINISMO</span>
    <h3>Stesso risultato</h3>
    <p>Con gli stessi dati di partenza, si ottiene sempre lo stesso risultato.</p>
  </div>
</div>

<!-- Note docente (4 min): Esempio rapido di non eseguibilità: "Svolgi 100 flessioni in 1 secondo" oppure "Dividi un numero per zero". -->

---

<p class="eyebrow">07 · Attività interattiva</p>

## Chiaro o ambiguo?

<p style="font-size: 18px; color: var(--muted); margin: -12px 0 18px;">Immagina di dover dare queste istruzioni a un robot che esegue tutto alla lettera.</p>

<div class="interactive-wrap" id="quiz-widget">
  <div class="quiz-list" id="quiz-list"></div>
  <div class="btn-row">
    <button type="button" class="btn" id="quiz-reset">Ricomincia quiz</button>
    <span class="feedback" id="quiz-score"></span>
  </div>
</div>

<!-- Note docente (4 min): Fatti dire dalla classe prima di cliccare. Su "un po' di sale" e "finché non ti stanchi", chiedi come si potrebbe riscrivere l'istruzione in modo preciso. -->

---

<p class="eyebrow">08 · Simulatore interattivo</p>

## Guida il robot fino alla stella

<div class="interactive-wrap robot-layout" id="robot-widget">
  <div>
    <div class="lvl-toggle">
      <button type="button" class="btn btn-sm active" id="lvl-1">Livello 1</button>
      <button type="button" class="btn btn-sm" id="lvl-2">Livello 2 · Ostacoli</button>
    </div>
    <div class="robot-grid" id="robot-grid"></div>
  </div>
  <div>
    <p style="font-size: 17px; color: var(--muted); margin: 0 0 10px;">Componi la sequenza di istruzioni, poi premi <strong>Esegui</strong>.</p>
    <div class="btn-row" style="margin-top: 0;">
      <button type="button" class="btn" id="cmd-fwd">↑ Avanti</button>
      <button type="button" class="btn" id="cmd-left">↺ Gira sx</button>
      <button type="button" class="btn" id="cmd-right">↻ Gira dx</button>
    </div>
    <div class="queue-box" id="robot-queue"></div>
    <div class="btn-row">
      <button type="button" class="btn btn-primary" id="robot-run">▶ Esegui</button>
      <button type="button" class="btn" id="robot-undo">↶ Annulla</button>
      <button type="button" class="btn" id="robot-clear">Pulisci</button>
    </div>
    <div style="margin-top: 12px;">
      <span class="feedback" id="robot-status"></span>
    </div>
  </div>
</div>

<!-- Note docente (6-8 min): Uno studente detta i comandi dalla sedia, un altro clicca alla LIM. Mostra come un errore di svolta diventa subito un "bug" da correggere. -->

---

<p class="eyebrow">09 · Rappresentazione</p>

## Come si scrive un algoritmo?

<div class="grid-3" style="margin-top: 8px;">
  <div class="card">
    <span class="num">01</span>
    <h3>Linguaggio naturale</h3>
    <p style="margin-bottom: 12px;">Frasi comuni in italiano. Facile da leggere, ma rischia di essere ambiguo.</p>
    <div class="code-block" style="font-size: 14px; padding: 12px;">Se piove, prendi
l'ombrello prima
di uscire.</div>
  </div>
  <div class="card">
    <span class="num">02</span>
    <h3>Pseudocodice</h3>
    <p style="margin-bottom: 12px;">A metà tra italiano e codice. Ordinato, chiaro e senza errori di sintassi.</p>
    <div class="code-block" style="font-size: 14px; padding: 12px;">SE piove ALLORA
  prendi ombrello
FINE SE</div>
  </div>
  <div class="card">
    <span class="num">03</span>
    <h3>Diagramma di flusso</h3>
    <p style="margin-bottom: 8px;">Forme geometriche e frecce per vedere subito il percorso logico.</p>
    <svg viewBox="0 0 220 112" width="100%" height="112" aria-label="Diagramma di flusso">
      <polygon points="110,6 168,36 110,66 52,36" fill="#eff6ff" stroke="#2563eb" stroke-width="2"/>
      <text x="110" y="40" text-anchor="middle" font-size="13" font-family="system-ui, sans-serif" fill="#171717">piove?</text>
      <line x1="110" y1="66" x2="110" y2="82" stroke="#171717" stroke-width="1.8"/>
      <text x="118" y="77" font-size="11" font-family="system-ui, sans-serif" fill="#15803d">Sì</text>
      <rect x="46" y="82" width="128" height="26" rx="4" fill="#ffffff" stroke="#171717" stroke-width="1.8"/>
      <text x="110" y="99" text-anchor="middle" font-size="12" font-family="system-ui, sans-serif" fill="#171717">prendi ombrello</text>
    </svg>
  </div>
</div>

<!-- Note docente (3 min): Spiega che quest'anno si usano soprattutto diagrammi di flusso e pseudocodice prima di passare a un linguaggio vero. -->

---

<p class="eyebrow">10 · Costrutti base</p>

## I 3 mattoni di qualsiasi algoritmo

<div class="grid-3" style="margin-top: 10px;">
  <div class="card" style="text-align: center;">
    <span class="num">01 · SEQUENZA</span>
    <h3>Un passo dopo l'altro</h3>
    <svg viewBox="0 0 180 140" width="180" height="140" style="margin: 8px auto; display: block;">
      <rect x="45" y="10" width="90" height="30" rx="5" fill="#fff" stroke="#171717" stroke-width="2"/>
      <text x="90" y="30" text-anchor="middle" font-size="13" fill="#171717">Passo 1</text>
      <line x1="90" y1="40" x2="90" y2="56" stroke="#171717" stroke-width="2"/>
      <rect x="45" y="56" width="90" height="30" rx="5" fill="#fff" stroke="#171717" stroke-width="2"/>
      <text x="90" y="76" text-anchor="middle" font-size="13" fill="#171717">Passo 2</text>
      <line x1="90" y1="86" x2="90" y2="102" stroke="#171717" stroke-width="2"/>
      <rect x="45" y="102" width="90" height="30" rx="5" fill="#eff6ff" stroke="#2563eb" stroke-width="2"/>
      <text x="90" y="122" text-anchor="middle" font-size="13" fill="#171717">Passo 3</text>
    </svg>
    <p>Ogni istruzione viene eseguita nell'ordine scritto.</p>
  </div>
  <div class="card" style="text-align: center;">
    <span class="num">02 · SELEZIONE</span>
    <h3>Una scelta</h3>
    <svg viewBox="0 0 180 140" width="180" height="140" style="margin: 8px auto; display: block;">
      <polygon points="90,8 134,36 90,64 46,36" fill="#eff6ff" stroke="#2563eb" stroke-width="2"/>
      <text x="90" y="40" text-anchor="middle" font-size="12" fill="#171717">SE…?</text>
      <polyline points="46,36 30,36 30,86" fill="none" stroke="#171717" stroke-width="2"/>
      <polyline points="134,36 150,36 150,86" fill="none" stroke="#171717" stroke-width="2"/>
      <rect x="6" y="86" width="54" height="30" rx="5" fill="#dcfce7" stroke="#15803d" stroke-width="2"/>
      <text x="33" y="106" text-anchor="middle" font-size="12" fill="#171717">Sì</text>
      <rect x="120" y="86" width="54" height="30" rx="5" fill="#fee2e2" stroke="#b91c1c" stroke-width="2"/>
      <text x="147" y="106" text-anchor="middle" font-size="12" fill="#171717">No</text>
    </svg>
    <p>Strade diverse in base a una condizione vera o falsa.</p>
  </div>
  <div class="card" style="text-align: center;">
    <span class="num">03 · ITERAZIONE</span>
    <h3>Una ripetizione</h3>
    <svg viewBox="0 0 180 140" width="180" height="140" style="margin: 8px auto; display: block;">
      <polygon points="90,10 132,36 90,62 48,36" fill="#eff6ff" stroke="#2563eb" stroke-width="2"/>
      <text x="90" y="40" text-anchor="middle" font-size="11" fill="#171717">FINCHÉ…</text>
      <line x1="90" y1="62" x2="90" y2="86" stroke="#171717" stroke-width="2"/>
      <rect x="46" y="86" width="88" height="30" rx="5" fill="#fff" stroke="#171717" stroke-width="2"/>
      <text x="90" y="106" text-anchor="middle" font-size="12" fill="#171717">Ripeti</text>
      <polyline points="46,101 20,101 20,36 48,36" fill="none" stroke="#2563eb" stroke-width="2"/>
    </svg>
    <p>Esegue un blocco finché una condizione resta vera.</p>
  </div>
</div>

<!-- Note docente (3 min): Qualsiasi software — anche un videogioco complesso — si costruisce combinando solo questi tre mattoni. -->

---

<p class="eyebrow">11 · Esecuzione passo-passo</p>

## Esempio guidato: trova il numero più grande

<div class="interactive-wrap dbg-layout" id="dbg-widget">
  <div class="pseudo" id="dbg-code"></div>
  <div>
    <div style="font-size: 13px; text-transform: uppercase; letter-spacing: 0.08em; color: var(--muted); font-weight: 600;">Lista di input</div>
    <div class="nums-row" id="dbg-nums"></div>
    <div class="vars-row">
      <div class="var-box" id="var-max-box">
        <div class="var-label">max</div>
        <div class="var-val" id="var-max">—</div>
      </div>
      <div class="var-box">
        <div class="var-label">numero corrente (x)</div>
        <div class="var-val" id="var-x">—</div>
      </div>
    </div>
    <div class="dbg-explain" id="dbg-explain">Premi <strong>Passo successivo</strong> per eseguire l'algoritmo riga per riga.</div>
    <div class="btn-row">
      <button type="button" class="btn btn-primary" id="dbg-next">Passo successivo →</button>
      <button type="button" class="btn" id="dbg-reset">Ricomincia</button>
    </div>
  </div>
</div>

<!-- Note docente (5 min): Prima di cliccare ogni volta su "Passo successivo", chiedi agli studenti: "Secondo voi il valore di max cambierà adesso?" -->

---

<p class="eyebrow">12 · Attenzione a non confonderli</p>

## Algoritmo ≠ Programma

<div class="grid-2" style="margin-top: 18px;">
  <div class="card">
    <span class="pill">L'idea</span>
    <h3 style="font-size: 28px; margin-top: 12px;">Algoritmo</h3>
    <p style="margin-bottom: 16px;">La strategia logica per risolvere un problema.</p>
    <p style="color: var(--ink); font-size: 17px;">• Si può scrivere su carta<br>• Indipendente dal linguaggio<br>• Lo progetta una persona</p>
  </div>
  <div class="card">
    <span class="pill pill-dark">La traduzione</span>
    <h3 style="font-size: 28px; margin-top: 12px;">Programma</h3>
    <p style="margin-bottom: 16px;">Lo stesso algoritmo tradotto per un computer.</p>
    <div class="code-block" style="font-size: 15px; padding: 12px 16px;">if piove:
    prendi("ombrello")</div>
  </div>
</div>

<p class="note-strip" style="margin-top: 30px;">Un solo algoritmo può essere tradotto in tanti linguaggi diversi: Python, Java, C++, JavaScript…</p>

<!-- Note docente (2 min): Analogia semplice: l'algoritmo è la trama di un film; i programmi sono le traduzioni in lingue diverse. -->

---

<p class="eyebrow">13 · Mondo reale</p>

## Dove vivono gli algoritmi oggi?

<div class="grid-2" style="margin-top: 18px;">
  <div class="card">
    <span class="num">01</span>
    <h3>Mappe e trasporti</h3>
    <p>Calcolano in millisecondi il percorso più veloce evitando il traffico.</p>
  </div>
  <div class="card">
    <span class="num">02</span>
    <h3>Motori di ricerca</h3>
    <p>Ordinano milioni di pagine per mostrarti prima quelle più utili.</p>
  </div>
  <div class="card">
    <span class="num">03</span>
    <h3>Streaming e social</h3>
    <p>Scelgono video, brani e serie in base alle interazioni degli utenti.</p>
  </div>
  <div class="card">
    <span class="num">04</span>
    <h3>Videogiochi</h3>
    <p>Decidono come si muovono gli avversari, la fisica e i punteggi.</p>
  </div>
</div>

<!-- Note docente (2 min): Spunto di riflessione rapida: "Un algoritmo è sempre neutrale, oppure dipende da chi lo progetta e dagli obiettivi che gli assegna?" -->

---

<p class="eyebrow">14 · Mini-sfida in classe</p>

## Adesso tocca a voi — su carta (5 minuti)

<div class="grid-2" style="margin-top: 22px;">
  <div class="card">
    <span class="pill">Sfida A</span>
    <h3 style="margin-top: 14px; font-size: 24px;">Ordina 4 carte</h3>
    <p>Scrivi istruzioni chiarissime per mettere in ordine crescente 4 carte coperte. Poi falle eseguire a un compagno che non può "interpretare".</p>
  </div>
  <div class="card">
    <span class="pill">Sfida B</span>
    <h3 style="margin-top: 14px; font-size: 24px;">Trova il minimo</h3>
    <p>Modifica l'esempio della slide 11 per trovare il numero <strong>più piccolo</strong> invece del più grande. Quale singola parola cambia?</p>
  </div>
</div>

<p class="note-strip" style="margin-top: 32px;">Regola d'oro: se il compagno riesce a "ingannare" le tue istruzioni, hai trovato un'ambiguità.</p>

<!-- Note docente (5-8 min): Per la sfida A fai scambiare i fogli tra coppie. Per la sfida B la risposta rapida è cambiare il confronto da ">" a "<" (e il nome della variabile). -->

---

<p class="eyebrow">15 · Riepilogo</p>

## Tre cose da portare a casa

<div class="takeaways">
  <div class="takeaway">
    <div class="big-num">01</div>
    <div>
      <strong>Un algoritmo è una ricetta precisa</strong>
      <span>Sequenza finita, chiara e ordinata di passi che trasforma un input in un output.</span>
    </div>
  </div>
  <div class="takeaway">
    <div class="big-num">02</div>
    <div>
      <strong>Bastano 3 mattoni fondamentali</strong>
      <span>Sequenza, scelta (SE… ALTRIMENTI) e ripetizione (FINCHÉ…).</span>
    </div>
  </div>
  <div class="takeaway">
    <div class="big-num">03</div>
    <div>
      <strong>Prima si pensa, poi si programma</strong>
      <span>Capire e progettare bene l'algoritmo conta più del linguaggio di programmazione.</span>
    </div>
  </div>
</div>

<!-- Note docente (2 min): Chiudi raccogliendo eventuali dubbi e anticipando la prossima lezione (diagrammi di flusso / esercizi su pseudocodice). -->

<script>
(function () {
  function stopBubble(el) {
    if (!el) return;
    ['click', 'mousedown', 'pointerdown', 'keydown'].forEach(function (ev) {
      el.addEventListener(ev, function (e) { e.stopPropagation(); });
    });
  }
  function initAll() {
    initPasta();
    initQuiz();
    initRobot();
    initDebugger();
  }
  /* --- Widget 1: Reorder pasta --- */
  function initPasta() {
    var wrap = document.getElementById('pasta-widget');
    var listEl = document.getElementById('pasta-list');
    var checkBtn = document.getElementById('pasta-check');
    var shuffleBtn = document.getElementById('pasta-shuffle');
    var fb = document.getElementById('pasta-feedback');
    if (!wrap || !listEl) return;
    stopBubble(wrap);
    var correct = [
      'Riempi la pentola d\'acqua e mettila sul fuoco',
      'Aspetta che l\'acqua bolla e aggiungi il sale',
      'Butta la pasta e lascia cuocere per il tempo indicato',
      'Scola la pasta con lo scolapasta',
      'Condisci la pasta e servila'
    ];
    var order = [2, 0, 4, 1, 3];
    function render(status) {
      listEl.innerHTML = '';
      order.forEach(function (id, idx) {
        var row = document.createElement('div');
        row.className = 'step-item';
        if (status) row.classList.add(id === idx ? 'correct' : 'wrong');
        var num = document.createElement('span');
        num.className = 'step-idx';
        num.textContent = (idx + 1) + '.';
        var txt = document.createElement('span');
        txt.className = 'step-text';
        txt.textContent = correct[id];
        var acts = document.createElement('div');
        acts.className = 'step-actions';
        var up = document.createElement('button');
        up.type = 'button';
        up.className = 'btn btn-sm';
        up.textContent = '↑';
        up.disabled = idx === 0;
        up.addEventListener('click', function () {
          var tmp = order[idx - 1];
          order[idx - 1] = order[idx];
          order[idx] = tmp;
          fb.textContent = '';
          fb.className = 'feedback';
          render(false);
        });
        var dn = document.createElement('button');
        dn.type = 'button';
        dn.className = 'btn btn-sm';
        dn.textContent = '↓';
        dn.disabled = idx === order.length - 1;
        dn.addEventListener('click', function () {
          var tmp = order[idx + 1];
          order[idx + 1] = order[idx];
          order[idx] = tmp;
          fb.textContent = '';
          fb.className = 'feedback';
          render(false);
        });
        acts.appendChild(up);
        acts.appendChild(dn);
        row.appendChild(num);
        row.appendChild(txt);
        row.appendChild(acts);
        listEl.appendChild(row);
      });
    }
    checkBtn.addEventListener('click', function () {
      var right = order.filter(function (id, idx) { return id === idx; }).length;
      render(true);
      if (right === correct.length) {
        fb.textContent = 'Perfetto! Sequenza corretta.';
        fb.className = 'feedback ok';
      } else {
        fb.textContent = right + ' su ' + correct.length + ' nella posizione giusta. Riprova!';
        fb.className = 'feedback err';
      }
    });
    shuffleBtn.addEventListener('click', function () {
      do {
        for (var i = order.length - 1; i > 0; i--) {
          var j = Math.floor(Math.random() * (i + 1));
          var t = order[i]; order[i] = order[j]; order[j] = t;
        }
      } while (order.every(function (v, i) { return v === i; }));
      fb.textContent = '';
      fb.className = 'feedback';
      render(false);
    });
    render(false);
  }
  /* --- Widget 2: Ambiguity quiz --- */
  function initQuiz() {
    var wrap = document.getElementById('quiz-widget');
    var listEl = document.getElementById('quiz-list');
    var resetBtn = document.getElementById('quiz-reset');
    var scoreEl = document.getElementById('quiz-score');
    if (!wrap || !listEl) return;
    stopBubble(wrap);
    var items = [
      {
        phrase: '“Aggiungi un po’ di sale nell’acqua.”',
        ans: 'ambiguo',
        why: 'Quanto è “un po’”? Un robot non sa se metterne un grammo o un chilo. Meglio: “aggiungi 10 g di sale”.'
      },
      {
        phrase: '“Gira a destra di 90 gradi e fai 2 passi avanti.”',
        ans: 'chiaro',
        why: 'Direzione, angolo e numero di passi sono tutti misurabili e privi di dubbi.'
      },
      {
        phrase: '“Cammina in avanti finché non ti stanchi.”',
        ans: 'ambiguo',
        why: '“Stancarsi” è soggettivo (e un robot non si stanca!). Meglio una condizione precisa, es. “finché non trovi un muro”.'
      }
    ];
    var answers = {};
    function render() {
      listEl.innerHTML = '';
      var done = 0;
      var okCount = 0;
      items.forEach(function (it, i) {
        var card = document.createElement('div');
        card.className = 'quiz-card';
        var chosen = answers[i];
        if (chosen) {
          done++;
          var isOk = chosen === it.ans;
          if (isOk) okCount++;
          card.classList.add(isOk ? 'ok' : 'err');
        }
        var p = document.createElement('div');
        p.className = 'quiz-phrase';
        p.textContent = it.phrase;
        var btns = document.createElement('div');
        btns.className = 'quiz-btns';
        ['chiaro', 'ambiguo'].forEach(function (choice) {
          var b = document.createElement('button');
          b.type = 'button';
          b.className = 'btn btn-sm';
          if (chosen === choice) b.classList.add('btn-primary');
          b.textContent = choice === 'chiaro' ? 'Chiaro' : 'Ambiguo';
          b.addEventListener('click', function () {
            answers[i] = choice;
            render();
          });
          btns.appendChild(b);
        });
        var msg = document.createElement('div');
        msg.className = 'quiz-msg' + (chosen ? ' show' : '');
        if (chosen) {
          msg.textContent = (chosen === it.ans ? 'Esatto! ' : 'Non proprio: è ' + it.ans + '. ') + it.why;
        }
        card.appendChild(p);
        card.appendChild(btns);
        card.appendChild(msg);
        listEl.appendChild(card);
      });
      if (done === 0) {
        scoreEl.textContent = '';
        scoreEl.className = 'feedback';
      } else {
        scoreEl.textContent = 'Punteggio: ' + okCount + '/' + items.length;
        scoreEl.className = 'feedback ' + (okCount === items.length && done === items.length ? 'ok' : 'info');
      }
    }
    resetBtn.addEventListener('click', function () {
      answers = {};
      render();
    });
    render();
  }
  /* --- Widget 3: Robot simulator --- */
  function initRobot() {
    var wrap = document.getElementById('robot-widget');
    var gridEl = document.getElementById('robot-grid');
    var queueEl = document.getElementById('robot-queue');
    var statusEl = document.getElementById('robot-status');
    if (!wrap || !gridEl) return;
    stopBubble(wrap);
    var levels = [
      { start: { r: 4, c: 0, d: 1 }, goal: { r: 1, c: 3 }, walls: [] },
      { start: { r: 4, c: 0, d: 0 }, goal: { r: 0, c: 4 }, walls: ['3,0', '3,1', '1,2', '2,2', '1,3', '3,4'] }
    ];
    var lvlIdx = 0;
    var queue = [];
    var bot = { r: 4, c: 0, d: 1 };
    var visited = {};
    var running = false;
    var activeIdx = -1;
    var failIdx = -1;
    var timer = null;
    var labels = { F: '↑ Avanti', L: '↺ Sx', R: '↻ Dx' };
    var deltas = [{ dr: -1, dc: 0 }, { dr: 0, dc: 1 }, { dr: 1, dc: 0 }, { dr: 0, dc: -1 }];
    var arrows = ['↑', '→', '↓', '←'];
    function resetBot() {
      var lv = levels[lvlIdx];
      bot = { r: lv.start.r, c: lv.start.c, d: lv.start.d };
      visited = {};
      visited[bot.r + ',' + bot.c] = true;
      activeIdx = -1;
      failIdx = -1;
    }
    function setStatus(txt, cls) {
      statusEl.textContent = txt;
      statusEl.className = 'feedback' + (cls ? ' ' + cls : '');
    }
    function renderGrid() {
      var lv = levels[lvlIdx];
      gridEl.innerHTML = '';
      for (var r = 0; r < 5; r++) {
        for (var c = 0; c < 5; c++) {
          var key = r + ',' + c;
          var cell = document.createElement('div');
          cell.className = 'cell';
          if (lv.walls.indexOf(key) !== -1) {
            cell.classList.add('wall');
          } else {
            if (visited[key]) cell.classList.add('visited');
            if (r === lv.goal.r && c === lv.goal.c) {
              cell.classList.add('goal');
              if (!(bot.r === r && bot.c === c)) cell.textContent = '★';
            }
          }
          if (bot.r === r && bot.c === c) {
            var b = document.createElement('div');
            b.className = 'bot';
            b.textContent = arrows[bot.d];
            cell.appendChild(b);
          }
          gridEl.appendChild(cell);
        }
      }
    }
    function renderQueue() {
      queueEl.innerHTML = '';
      if (queue.length === 0) {
        var empty = document.createElement('span');
        empty.style.color = '#999';
        empty.style.fontSize = '14px';
        empty.textContent = 'Nessuna istruzione ancora…';
        queueEl.appendChild(empty);
        return;
      }
      queue.forEach(function (cmd, i) {
        var chip = document.createElement('span');
        chip.className = 'q-chip';
        if (i === failIdx) chip.classList.add('fail');
        else if (i === activeIdx) chip.classList.add('active');
        chip.textContent = (i + 1) + '. ' + labels[cmd];
        queueEl.appendChild(chip);
      });
    }
    function addCmd(cmd) {
      if (running || queue.length >= 16) return;
      queue.push(cmd);
      activeIdx = -1;
      failIdx = -1;
      setStatus('');
      renderQueue();
    }
    function switchLevel(idx) {
      if (timer) { clearTimeout(timer); timer = null; }
      running = false;
      lvlIdx = idx;
      queue = [];
      resetBot();
      document.getElementById('lvl-1').classList.toggle('active', idx === 0);
      document.getElementById('lvl-2').classList.toggle('active', idx === 1);
      setStatus('');
      renderGrid();
      renderQueue();
    }
    function runQueue() {
      if (running) return;
      if (queue.length === 0) {
        setStatus('Aggiungi almeno un comando prima di eseguire.', 'warn');
        return;
      }
      resetBot();
      renderGrid();
      running = true;
      setStatus('Esecuzione in corso…', 'info');
      var step = 0;
      var lv = levels[lvlIdx];
      function tick() {
        if (step >= queue.length) {
          running = false;
          activeIdx = -1;
          renderQueue();
          if (bot.r === lv.goal.r && bot.c === lv.goal.c) {
            setStatus('Obiettivo raggiunto in ' + queue.length + ' istruzioni!', 'ok');
          } else {
            setStatus('Sequenza finita, ma non sei arrivato alla stella. Correggi il percorso!', 'warn');
          }
          return;
        }
        activeIdx = step;
        var cmd = queue[step];
        if (cmd === 'L') {
          bot.d = (bot.d + 3) % 4;
        } else if (cmd === 'R') {
          bot.d = (bot.d + 1) % 4;
        } else if (cmd === 'F') {
          var nr = bot.r + deltas[bot.d].dr;
          var nc = bot.c + deltas[bot.d].dc;
          if (nr < 0 || nr >= 5 || nc < 0 || nc >= 5) {
            failIdx = step;
            running = false;
            renderQueue();
            setStatus('Bug! Il robot è uscito dal bordo all\'istruzione ' + (step + 1) + '.', 'err');
            return;
          }
          if (lv.walls.indexOf(nr + ',' + nc) !== -1) {
            failIdx = step;
            running = false;
            renderQueue();
            setStatus('Bug! Il robot ha colpito un ostacolo all\'istruzione ' + (step + 1) + '.', 'err');
            return;
          }
          bot.r = nr;
          bot.c = nc;
          visited[nr + ',' + nc] = true;
        }
        renderGrid();
        renderQueue();
        step++;
        timer = setTimeout(tick, 420);
      }
      timer = setTimeout(tick, 220);
    }
    document.getElementById('cmd-fwd').addEventListener('click', function () { addCmd('F'); });
    document.getElementById('cmd-left').addEventListener('click', function () { addCmd('L'); });
    document.getElementById('cmd-right').addEventListener('click', function () { addCmd('R'); });
    document.getElementById('robot-run').addEventListener('click', runQueue);
    document.getElementById('robot-undo').addEventListener('click', function () {
      if (running) return;
      queue.pop();
      resetBot();
      setStatus('');
      renderGrid();
      renderQueue();
    });
    document.getElementById('robot-clear').addEventListener('click', function () {
      if (timer) { clearTimeout(timer); timer = null; }
      running = false;
      queue = [];
      resetBot();
      setStatus('');
      renderGrid();
      renderQueue();
    });
    document.getElementById('lvl-1').addEventListener('click', function () { switchLevel(0); });
    document.getElementById('lvl-2').addEventListener('click', function () { switchLevel(1); });
    resetBot();
    renderGrid();
    renderQueue();
  }
  /* --- Widget 4: Max step-by-step debugger --- */
  function initDebugger() {
    var wrap = document.getElementById('dbg-widget');
    var codeEl = document.getElementById('dbg-code');
    var numsEl = document.getElementById('dbg-nums');
    var maxEl = document.getElementById('var-max');
    var maxBox = document.getElementById('var-max-box');
    var xEl = document.getElementById('var-x');
    var explainEl = document.getElementById('dbg-explain');
    var nextBtn = document.getElementById('dbg-next');
    var resetBtn = document.getElementById('dbg-reset');
    if (!wrap || !codeEl) return;
    stopBubble(wrap);
    var nums = [4, 9, 2, 7];
    var lines = [
      '1  max ← primo numero',
      '2  PER OGNI numero x rimasto:',
      '3    SE x > max ALLORA',
      '4      max ← x',
      '5    FINE SE',
      '6  FINE CICLO',
      '7  MOSTRA max'
    ];
    var states = [
      { line: -1, curr: -1, max: '—', x: '—', changed: false, msg: 'Premi “Passo successivo” per iniziare l’esecuzione.' },
      { line: 0, curr: 0, max: '4', x: '—', changed: true, msg: 'Inizializzo max con il primo numero della lista: 4.' },
      { line: 1, curr: 1, max: '4', x: '9', changed: false, msg: 'Prendo il prossimo numero: x = 9.' },
      { line: 2, curr: 1, max: '4', x: '9', changed: false, msg: 'Controllo la condizione: 9 > 4? VERO!' },
      { line: 3, curr: 1, max: '9', x: '9', changed: true, msg: 'Aggiorno max: ora max vale 9.' },
      { line: 1, curr: 2, max: '9', x: '2', changed: false, msg: 'Prendo il prossimo numero: x = 2.' },
      { line: 2, curr: 2, max: '9', x: '2', changed: false, msg: 'Controllo la condizione: 2 > 9? FALSO, salto la riga 4.' },
      { line: 1, curr: 3, max: '9', x: '7', changed: false, msg: 'Prendo l’ultimo numero: x = 7.' },
      { line: 2, curr: 3, max: '9', x: '7', changed: false, msg: 'Controllo la condizione: 7 > 9? FALSO, salto la riga 4.' },
      { line: 5, curr: -1, max: '9', x: '—', changed: false, msg: 'I numeri sono finiti: esco dal ciclo.' },
      { line: 6, curr: -1, max: '9', x: '—', changed: true, msg: 'Output finale: il numero più grande è 9!' }
    ];
    var step = 0;
    function render() {
      var st = states[step];
      codeEl.innerHTML = '';
      lines.forEach(function (ln, idx) {
        var d = document.createElement('div');
        d.className = 'p-line' + (idx === st.line ? ' active' : '');
        d.textContent = ln;
        codeEl.appendChild(d);
      });
      numsEl.innerHTML = '';
      nums.forEach(function (n, idx) {
        var t = document.createElement('div');
        t.className = 'num-tile';
        if (idx === st.curr) t.classList.add('curr');
        else if (st.curr > idx || step >= 9) t.classList.add('done');
        t.textContent = n;
        var sm = document.createElement('small');
        sm.textContent = '[' + idx + ']';
        t.appendChild(sm);
        numsEl.appendChild(t);
      });
      maxEl.textContent = st.max;
      xEl.textContent = st.x;
      maxBox.classList.toggle('changed', st.changed);
      explainEl.textContent = st.msg;
      nextBtn.disabled = step >= states.length - 1;
    }
    nextBtn.addEventListener('click', function () {
      if (step < states.length - 1) {
        step++;
        render();
      }
    });
    resetBtn.addEventListener('click', function () {
      step = 0;
      render();
    });
    render();
  }
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', initAll);
  } else {
    initAll();
  }
})();
</script>
