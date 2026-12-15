<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Tic Tac Toe vs Bot</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    min-height: 100vh;
    display: grid;
    place-items: center;
    padding: 24px 16px;
    font-family: "Segoe UI", -apple-system, BlinkMacSystemFont, "Inter", system-ui, sans-serif;
    background: radial-gradient(1200px 600px at 50% -10%, #3b3f7a 0%, #14152e 45%, #0c0d1c 100%) fixed;
    color: #eef0ff;
    user-select: none;
  }
  .card {
    width: min(560px, 100%);
    background: rgba(255, 255, 255, .07);
    border: 1px solid rgba(255, 255, 255, .14);
    border-radius: 26px;
    padding: 28px;
    box-shadow: 0 30px 60px rgba(0, 0, 0, .45);
    backdrop-filter: blur(6px);
  }
  h1 {
    margin: 0 0 4px;
    font-size: clamp(24px, 5vw, 32px);
    font-weight: 700;
    letter-spacing: .5px;
  }
  h1 span { opacity: .55; font-weight: 500; font-size: .8em; }
  .sub { margin: 0 0 22px; opacity: .65; font-size: 14px; }

  .row {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    align-items: center;
    margin-bottom: 18px;
  }
  .label { font-size: 12px; text-transform: uppercase; letter-spacing: 1px; opacity: .55; margin-right: 4px; }
  .seg {
    display: flex;
    border-radius: 999px;
    overflow: hidden;
    background: rgba(0, 0, 0, .35);
    border: 1px solid rgba(255, 255, 255, .12);
    padding: 3px;
    gap: 2px;
  }
  .seg button {
    border: 0;
    background: transparent;
    color: #eef0ff;
    padding: 8px 16px;
    font: inherit;
    font-size: 14px;
    cursor: pointer;
    border-radius: 999px;
    transition: .2s ease;
  }
  .seg button:hover:not(.on) { background: rgba(255, 255, 255, .1); }
  .seg button.on { background: linear-gradient(180deg, #7c6bff, #5b4fd8); box-shadow: 0 6px 14px rgba(91, 79, 216, .45); }

  #reset {
    margin-left: auto;
    border: 1px solid rgba(255, 255, 255, .18);
    background: rgba(255, 255, 255, .09);
    color: #eef0ff;
    padding: 9px 18px;
    font: inherit;
    font-size: 14px;
    border-radius: 999px;
    cursor: pointer;
    transition: .2s ease;
  }
  #reset:hover { background: rgba(255, 255, 255, .2); }

  .status {
    margin: 0 0 18px;
    font-size: 17px;
    min-height: 26px;
    opacity: .9;
  }

  .board {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
    aspect-ratio: 1;
  }
  .cell {
    border: 1px solid rgba(255, 255, 255, .14);
    background: rgba(255, 255, 255, .05);
    border-radius: 16px;
    font-family: inherit;
    font-size: clamp(38px, 11vw, 64px);
    font-weight: 700;
    color: #fff;
    cursor: pointer;
    display: grid;
    place-items: center;
    transition: background .15s ease, border-color .15s ease, transform .12s ease;
  }
  .cell:hover:not(:disabled) { background: rgba(255, 255, 255, .12); border-color: rgba(255, 255, 255, .3); }
  .cell:disabled { cursor: default; opacity: .85; }
  .cell.x { color: #ffb0b8; }
  .cell.o { color: #9fe8ff; }
  .cell.win { background: rgba(126, 236, 160, .18); border-color: rgba(126, 236, 160, .6); box-shadow: 0 0 24px rgba(126, 236, 160, .25) inset; }
  .cell.pop span { animation: pop .22s cubic-bezier(.2, 1.4, .3, 1); display: block; }
  @keyframes pop { from { transform: scale(.3); opacity: 0; } to { transform: scale(1); opacity: 1; } }

  .scores {
    margin-top: 18px;
    display: flex;
    justify-content: center;
    gap: 26px;
    font-size: 14px;
    opacity: .75;
  }
  .scores b { font-weight: 700; opacity: 1; color: #fff; margin-left: 6px; }
</style>
</head>
<body>
<main class="card">
  <h1>Tic Tac Toe <span>vs Bot</span></h1>
  <p class="sub">You're always X. Pick a difficulty and go.</p>

  <div class="row">
    <span class="label">Bot</span>
    <div class="seg" role="group" aria-label="Difficulty">
      <button id="easy" data-diff="easy">Easy</button>
      <button id="hard" data-diff="hard">Hard</button>
    </div>
  </div>

  <div class="row">
    <span class="label">Move</span>
    <div class="seg" role="group" aria-label="Who moves first">
      <button id="firstMe" data-first="me">You go first</button>
      <button id="firstBot" data-first="bot">Bot goes first</button>
    </div>
  </div>

  <p class="status" id="status"></p>

  <div class="board" id="board" aria-label="Game board"></div>

  <div class="scores">
    <span>You <b id="sYou">0</b></span>
    <span>Bot <b id="sBot">0</b></span>
    <span>Draws <b id="sDraw">0</b></span>
  </div>
</main>

<script>
(function () {
  const LINES = [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
  const $ = (id) => document.getElementById(id);

  // ----- state -----
  let board, difficulty = "easy", botFirst = false, humanSide = "X";
  let busy = false;                       // true while the bot is thinking / game over
  let round = 0;                          // bump on newGame so stale timeouts can't fire
  const score = { you: 0, bot: 0, draw: 0 };

  const other = (p) => (p === "X" ? "O" : "X");
  const openCells = (b) => b.map((v, i) => i).filter((i) => !b[i]);

  function winner(b) {
    for (const l of LINES) {
      if (b[l[0]] && b[l[0]] === b[l[1]] && b[l[1]] === b[l[2]]) return { who: b[l[0]], line: l };
    }
    return openCells(b).length ? null : { draw: true, line: [] };
  }

  // ----- the bot -----
  function easyMove(b) {
    const open = openCells(b);
    return open.length ? open[Math.floor(Math.random() * open.length)] : null;
  }

  /* Hard: minimax from the bot's point of view. Earlier wins score higher,
     later losses score less badly, and equal-scoring moves are picked at random.
     So it never loses, wins whenever a win exists, but isn't robotic. */
  function hardMove(b, me) {
    const filled = b.filter(Boolean).length;

    function minimax(bd, turn) {
      const w = winner(bd);
      if (w) return w.draw ? 0 : (w.who === me ? 10 - filled2(bd) : filled2(bd) - 10);
      let best = turn === me ? -Infinity : Infinity;
      for (const m of openCells(bd)) {
        bd[m] = turn;
        const s = minimax(bd, other(turn));
        bd[m] = null;
        best = turn === me ? Math.max(best, s) : Math.min(best, s);
      }
      return best;
    }

    function filled2(bd) { return bd.filter(Boolean).length; }

    const moves = openCells(b);
    let best = -Infinity;
    let tied = [];
    for (const m of moves) {
      b[m] = me;
      const s = minimax(b, other(me));
      b[m] = null;
      if (s > best) { best = s; tied = [m]; }
      else if (s === best) tied.push(m);
    }
    return tied[Math.floor(Math.random() * tied.length)];
  }

  function botMove(b) {
    return difficulty === "easy" ? easyMove(b) : hardMove(b, other(humanSide));
  }

  // ----- board DOM -----
  const cells = [];
  for (let i = 0; i < 9; i++) {
    const btn = document.createElement("button");
    btn.className = "cell";
    btn.setAttribute("aria-label", "Cell " + (i + 1));
    btn.addEventListener("click", () => humanMove(i));
    cells.push(btn);
    $("board").appendChild(btn);
  }

  function render() {
    cells.forEach((c, i) => {
      c.innerHTML = board[i] ? '<span>' + board[i] + '</span>' : "";
      c.classList.toggle("x", board[i] === humanSide);
      c.classList.toggle("o", board[i] && board[i] !== humanSide);
    });
  }

  function pop(cell) {
    cell.classList.remove("pop");
    void cell.offsetWidth;
    cell.classList.add("pop");
    setTimeout(() => cell.classList.remove("pop"), 300);
  }

  const setStatus = (text) => ($("status").textContent = text);

  // ----- game flow -----
  function place(i, who) {
    board[i] = who;
    render();
    pop(cells[i]);

    const w = winner(board);
    if (w) return end(w);

    if (who === humanSide) {          // you just moved -> let the bot think
      busy = true;
      setStatus("Bot is thinking\u2026");
      const myRound = round;
      setTimeout(() => botTurn(myRound), 320);
    } else {
      busy = false;
      setStatus("Your move.");        // bot just moved -> back to you
    }
  }

  function humanMove(i) {
    if (busy || board[i]) return;
    place(i, humanSide);
  }

  function botTurn(r) {
    if (r !== round) return;             // a new game started while it was thinking
    const move = botMove(board);
    if (move == null) { busy = false; return; }
    place(move, other(humanSide));
  }

  function end(w) {
    busy = true;
    w.line.forEach((i) => cells[i].classList.add("win"));

    if (w.draw) { score.draw++; setStatus("Draw!"); }
    else if (w.who === humanSide) { score.you++; setStatus("You win! 🎉"); }
    else { score.bot++; setStatus("Bot wins."); }

    $("sYou").textContent = score.you;
    $("sBot").textContent = score.bot;
    $("sDraw").textContent = score.draw;
  }

  function newGame() {
    board = Array(9).fill(null);
    humanSide = botFirst ? "O" : "X";
    busy = false;
    cells.forEach((c) => c.classList.remove("win", "pop"));
    render();

    round++;                           // invalidate any pending timeout from the previous game
    if (botFirst) { setStatus("Bot goes first…"); const r = round; setTimeout(() => botTurn(r), 350); }
    else setStatus("Your move.");
  }

  // ----- controls -----
  function setDifficulty(d) {
    difficulty = d;
    $("easy").classList.toggle("on", d === "easy");
    $("hard").classList.toggle("on", d === "hard");
    newGame();
  }

  function setFirst(who) {
    botFirst = who === "bot";
    $("firstMe").classList.toggle("on", !botFirst);
    $("firstBot").classList.toggle("on", botFirst);
    newGame();
  }

  $("easy").addEventListener("click", () => setDifficulty("easy"));
  $("hard").addEventListener("click", () => setDifficulty("hard"));
  $("firstMe").addEventListener("click", () => setFirst("me"));
  $("firstBot").addEventListener("click", () => setFirst("bot"));

  newGame();
})();
</script>
</body>
</html>
