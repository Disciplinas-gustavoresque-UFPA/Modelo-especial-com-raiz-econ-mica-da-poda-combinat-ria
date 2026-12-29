<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>N-rainhas sem retrocesso — tabela hash</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #192334;
      --muted: #5d6b7d;
      --line: #d7dee8;
      --panel: #fff;
      --page: #f4f7fb;
      --accent: #2256a3;
      --good: #157347;
      --bad: #b42318;
      font: 16px/1.5 system-ui, -apple-system, "Segoe UI", sans-serif;
    }
    * { box-sizing: border-box; }
    body { margin: 0; background: var(--page); color: var(--ink); }
    main { width: min(1120px, 100% - 2rem); margin: 2rem auto 4rem; }
    h1, h2 { line-height: 1.2; }
    h1 { margin-bottom: .4rem; }
    h2 { font-size: 1.2rem; }
    p { color: var(--muted); }
    .panel { background: var(--panel); border: 1px solid var(--line); border-radius: 12px; padding: 1.2rem; margin: 1rem 0; }
    .controls { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 1rem; align-items: end; }
    label { display: grid; gap: .35rem; font-weight: 650; }
    input, select, button { font: inherit; }
    input, select { width: 100%; min-height: 2.6rem; border: 1px solid #aeb9c8; border-radius: 6px; padding: .4rem .55rem; }
    .check { display: flex; grid-template-columns: auto 1fr; align-items: center; gap: .5rem; min-height: 2.6rem; }
    .check input { width: auto; min-height: auto; }
    .buttons { display: flex; flex-wrap: wrap; gap: .6rem; margin-top: 1rem; }
    button { border: 0; border-radius: 6px; padding: .6rem 1rem; background: var(--accent); color: white; cursor: pointer; font-weight: 700; }
    button.secondary { background: #536174; }
    button:disabled { cursor: not-allowed; opacity: .5; }
    .status { font-weight: 700; color: var(--accent); min-height: 1.6rem; }
    .status.error { color: var(--bad); }
    .stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: .7rem; }
    .stat { padding: .8rem; background: #f3f6fa; border-radius: 8px; }
    .stat strong { display: block; font-size: 1.25rem; }
    .board { display: grid; width: min(100%, 560px); aspect-ratio: 1; border: 2px solid var(--ink); margin: 1rem auto; }
    .square { display: grid; place-items: center; font-size: clamp(1rem, 5vw, 2.2rem); }
    .square.dark { background: #8a9aaf; }
    .square.light { background: #edf1f6; }
    .square.queen::after { content: "♛"; color: #17243a; }
    .square.conflict { outline: 4px solid #d92d20; outline-offset: -4px; }
    .scroll { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; }
    th, td { text-align: left; padding: .55rem; border-bottom: 1px solid var(--line); vertical-align: top; }
    th { background: #f3f6fa; }
    .accepted { color: var(--good); font-weight: 700; }
    .rejected { color: var(--bad); font-weight: 700; }
    .chains { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: .45rem; }
    .chain { padding: .55rem; border: 1px solid var(--line); border-radius: 6px; overflow-wrap: anywhere; }
    code { color: #344054; }
    @media (max-width: 560px) {
      main { width: min(100% - 1rem, 1120px); margin-top: 1rem; }
      .panel { padding: .9rem; }
      th, td { padding: .4rem; }
    }
  </style>
</head>
<body>
<main>
  <h1>N-rainhas sem retrocesso</h1>
  <p>Uma construção direta escolhe uma coluna por linha. Uma única tabela hash verifica colunas e diagonais antes de registrar cada rainha; uma candidata em conflito é recusada e não há nova tentativa.</p>

  <section class="panel" aria-labelledby="config-title">
    <h2 id="config-title">Configuração</h2>
    <div class="controls">
      <label for="size">Tamanho N
        <input id="size" type="number" min="1" max="50" value="8">
      </label>
      <label for="mode">Modelo da tabela
        <select id="mode">
          <option value="perfeita">Perfeita (5N − 2 índices)</option>
          <option value="compacta">Compacta (N índices)</option>
          <option value="unica">Índice único (1 índice)</option>
        </select>
      </label>
      <label for="columns">Colunas por linha (opcional)
        <input id="columns" type="text" placeholder="Ex.: 2 4 1 3" autocomplete="off">
      </label>
      <label class="check" for="adjust">
        <input id="adjust" type="checkbox" checked>
        Ajustar a construção direta
      </label>
    </div>
    <div class="buttons">
      <button id="run">Executar tudo</button>
      <button id="step" class="secondary">Próximo passo</button>
      <button id="reset" class="secondary">Reiniciar</button>
    </div>
    <p id="status" class="status" role="status" aria-live="polite"></p>
  </section>

  <section class="panel">
    <h2>Tabuleiro</h2>
    <div id="board" class="board" aria-label="Tabuleiro de xadrez"></div>
    <div id="summary"></div>
    <div class="stats" id="stats"></div>
  </section>

  <section class="panel">
    <h2>Execução passo a passo</h2>
    <div class="scroll">
      <table>
        <thead><tr><th>Linha</th><th>Coluna</th><th>Chaves consultadas (índice)</th><th>Resultado</th></tr></thead>
        <tbody id="steps"></tbody>
      </table>
    </div>
  </section>

  <section class="panel">
    <h2>Cadeias da tabela hash</h2>
    <p>Chaves diferentes que caem no mesmo índice coexistem na cadeia. Só uma chave completa repetida representa ataque.</p>
    <div id="chains" class="chains"></div>
  </section>
</main>
<script>
  "use strict";

  const $ = (id) => document.getElementById(id);
  const state = { n: 0, mode: "perfeita", order: [], accepted: [], chains: [], cursor: 0,
    conflict: null, queries: 0, insertions: 0, collisions: 0, comparisons: 0, ready: false };

  function directOrder(n, adjust) {
    if (n === 2 || n === 3) return null;
    const evens = Array.from({ length: Math.floor(n / 2) }, (_, i) => 2 * (i + 1));
    let odds = Array.from({ length: Math.ceil(n / 2) }, (_, i) => 2 * i + 1);
    if (adjust && n % 6 === 2) odds = [3, 1, ...odds.slice(3), 5];
    else if (adjust && n % 6 === 3) {
      evens.push(evens.shift());
      odds = [...odds.slice(2), ...odds.slice(0, 2)];
    }
    return [...evens, ...odds];
  }

  function keyTriplet(row, col) {
    return [["C", col], ["S", row + col], ["D", row - col]];
  }

  function hashIndex(key) {
    const [kind, value] = key;
    const n = state.n;
    let code;
    if (kind === "C" && value >= 1 && value <= n) code = value - 1;
    else if (kind === "S" && value >= 2 && value <= 2 * n) code = n + value - 2;
    else if (kind === "D" && value >= 1 - n && value <= n - 1) code = 4 * n - 2 + value;
    else throw new Error(`Chave fora do tabuleiro: ${kind}(${value})`);
    const size = state.mode === "perfeita" ? 5 * n - 2 : state.mode === "compacta" ? n : 1;
    return code % size;
  }

  function sameKey(a, b) { return a[0] === b[0] && a[1] === b[1]; }
  function keyName(key) { return `${key[0]}(${key[1]})`; }

  function setup() {
    const rawN = Number($("size").value);
    if (!Number.isSafeInteger(rawN) || rawN < 1 || rawN > 50) {
      throw new Error("N deve ser um inteiro entre 1 e 50 para manter o simulador responsivo.");
    }
    const input = $("columns").value.trim();
    let order;
    if (input) {
      const tokens = input.split(/[\s,;]+/);
      if (tokens.some((token) => !/^\d+$/.test(token))) throw new Error("Informe colunas inteiras separadas por espaços ou vírgulas.");
      order = tokens.map(Number);
      if (order.length !== rawN || order.some((col) => !Number.isSafeInteger(col) || col < 1 || col > rawN)) {
        throw new Error("Forneça exatamente N colunas inteiras entre 1 e N.");
      }
    } else {
      order = directOrder(rawN, $("adjust").checked);
    }
    state.n = rawN;
    state.mode = $("mode").value;
    state.order = order || [];
    state.accepted = [];
    state.chains = Array.from({ length: state.mode === "perfeita" ? 5 * rawN - 2 : state.mode === "compacta" ? rawN : 1 }, () => []);
    state.cursor = 0;
    state.conflict = null;
    state.queries = state.insertions = state.collisions = state.comparisons = 0;
    state.ready = true;
    render();
    if (!order) {
      $("status").textContent = `Não existe solução para N = ${rawN}.`;
      $("status").classList.add("error");
    } else {
      $("status").textContent = "Pronto. Use “Próximo passo” ou “Executar tudo”.";
      $("status").classList.remove("error");
    }
  }

  function advance() {
    if (!state.ready) setup();
    if (!state.order.length || state.conflict || state.cursor >= state.n) return;
    const row = state.cursor + 1;
    const col = state.order[state.cursor];
    const keys = keyTriplet(row, col);
    let conflict = null;
    const checks = keys.map((key) => {
      const index = hashIndex(key);
      let previous = null;
      for (const entry of state.chains[index]) {
        state.comparisons++;
        if (sameKey(entry.key, key)) { previous = entry.position; break; }
      }
      state.queries++;
      if (previous && !conflict) conflict = { key, previous };
      return { key, index };
    });

    if (conflict) {
      state.conflict = { row, col, ...conflict };
      state.cursor++;
      addStep(row, col, checks, false);
      $("status").textContent = `Conflito: ${keyName(conflict.key)} já pertence à posição (${conflict.previous[0]}, ${conflict.previous[1]}). Candidata recusada; nenhuma chave foi inserida.`;
      $("status").classList.add("error");
    } else {
      for (const key of keys) {
        const index = hashIndex(key);
        if (state.chains[index].length) state.collisions++;
        state.chains[index].unshift({ key, position: [row, col] });
        state.insertions++;
      }
      state.accepted.push([row, col]);
      state.cursor++;
      addStep(row, col, checks, true);
      $("status").textContent = state.cursor === state.n
        ? `Solução verificada para N = ${state.n}, sem retrocesso.`
        : `Rainha (${row}, ${col}) aceita; as três chaves foram inseridas.`;
      $("status").classList.remove("error");
    }
    render();
  }

  function addStep(row, col, checks, accepted) {
    const tr = document.createElement("tr");
    const cells = [
      String(row), String(col),
      checks.map(({ key, index }) => `${keyName(key)} → ${index}`).join("<br>"),
      accepted ? "Aceita" : `Recusada: ${keyName(state.conflict.key)}`
    ];
    cells.forEach((text, i) => {
      const td = document.createElement("td");
      if (i === 2) td.innerHTML = text;
      else td.textContent = text;
      if (i === 3) td.className = accepted ? "accepted" : "rejected";
      tr.append(td);
    });
    $("steps").append(tr);
  }

  function render() {
    if (!state.ready) return;
    const board = $("board");
    board.replaceChildren();
    board.style.gridTemplateColumns = `repeat(${state.n}, minmax(0, 1fr))`;
    const queens = new Set(state.accepted.map(([r, c]) => `${r},${c}`));
    if (state.conflict) queens.add(`${state.conflict.row},${state.conflict.col}`);
    for (let row = 1; row <= state.n; row++) {
      for (let col = 1; col <= state.n; col++) {
        const square = document.createElement("div");
        square.className = `square ${(row + col) % 2 ? "dark" : "light"}`;
        if (queens.has(`${row},${col}`)) square.classList.add("queen");
        if (state.conflict && ((row === state.conflict.row && col === state.conflict.col)
          || (row === state.conflict.previous[0] && col === state.conflict.previous[1]))) {
          square.classList.add("conflict");
        }
        board.append(square);
      }
    }
    $("summary").textContent = `Ordem das colunas: [${state.order.join(", ")}]`;
    $("stats").innerHTML = [
      ["Rainhas aceitas", state.accepted.length],
      ["Consultas", state.queries],
      ["Inserções", state.insertions],
      ["Colisões na inserção", state.collisions],
      ["Comparações de chaves", state.comparisons],
      ["Índices da tabela", state.chains.length]
    ].map(([label, value]) => `<div class="stat">${label}<strong>${value}</strong></div>`).join("");
    const chainBox = $("chains");
    chainBox.replaceChildren();
    state.chains.forEach((chain, index) => {
      if (!chain.length) return;
      const item = document.createElement("div");
      item.className = "chain";
      item.textContent = `[${index}] ` + chain.map((entry) => `${keyName(entry.key)} em (${entry.position.join(", ")})`).join(" → ");
      chainBox.append(item);
    });
    $("step").disabled = !state.order.length || Boolean(state.conflict) || state.cursor >= state.n;
  }

  function runAll() {
    try {
      setup();
      while (state.order.length && !state.conflict && state.cursor < state.n) advance();
    } catch (error) {
      showError(error);
    }
  }
  function showError(error) {
    $("status").textContent = error.message;
    $("status").classList.add("error");
  }
  $("run").addEventListener("click", runAll);
  $("step").addEventListener("click", () => {
    try { advance(); } catch (error) { showError(error); }
  });
  $("reset").addEventListener("click", () => {
    $("steps").replaceChildren();
    try { setup(); } catch (error) { showError(error); }
  });
  for (const id of ["size", "mode", "columns", "adjust"]) {
    $(id).addEventListener("change", () => {
      $("steps").replaceChildren();
      try { setup(); } catch (error) { state.ready = false; showError(error); }
    });
  }
  setup();
</script>
</body>
</html>
