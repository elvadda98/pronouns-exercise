<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Possessive Pronouns — Italian to English</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: system-ui, sans-serif; color: #1a1a1a; background: #fff; max-width: 680px; margin: 0 auto; }
  .screen { display: none; padding: 1.5rem 1rem; }
  .screen.active { display: block; }
  h1 { font-size: 20px; font-weight: 500; margin-bottom: 6px; }
  .subtitle { font-size: 14px; color: #666; margin-bottom: 1.5rem; }
  table { width: 100%; border-collapse: collapse; margin-bottom: 1.5rem; }
  th { font-size: 13px; font-weight: 500; color: #666; text-align: left; padding: 8px 12px; border-bottom: 1px solid #e5e5e5; }
  td { padding: 10px 12px; font-size: 15px; border-bottom: 1px solid #e5e5e5; vertical-align: top; }
  tr:last-child td { border-bottom: none; }
  .it-cell { color: #185fa5; font-weight: 500; }
  .en-cell { color: #1a1a1a; }
  .badge { display: inline-block; font-size: 11px; padding: 2px 7px; border-radius: 20px; margin: 2px 2px 0 0; }
  .badge-m  { background: #e6f1fb; color: #185fa5; }
  .badge-f  { background: #fbeaf0; color: #993556; }
  .badge-pl { background: #f1efe8; color: #5f5e5a; }
  .badge-inv{ background: #f1efe8; color: #5f5e5a; }
  /* buttons */
  .btn-primary { background: #fff; border: 1px solid #ccc; border-radius: 8px; padding: 10px 20px; font-size: 15px; cursor: pointer; font-family: inherit; color: #1a1a1a; width: 100%; margin-top: 8px; transition: background 0.15s; }
  .btn-primary:hover { background: #f5f5f5; }
  .btn-start { background: #185fa5; border: none; border-radius: 8px; padding: 13px 32px; font-size: 16px; cursor: pointer; font-family: inherit; font-weight: 500; color: #fff; transition: background 0.15s; }
  .btn-start:hover { background: #145291; }
  /* length selector */
  .length-row { display: flex; gap: 10px; justify-content: center; margin-bottom: 1.5rem; flex-wrap: wrap; }
  .len-btn { background: #fff; border: 1px solid #ccc; border-radius: 8px; padding: 8px 18px; font-size: 14px; cursor: pointer; font-family: inherit; color: #666; transition: all 0.15s; }
  .len-btn.selected { background: #e6f1fb; border-color: #185fa5; color: #185fa5; font-weight: 500; }
  /* quiz */
  .quiz-card { background: #fff; border: 1px solid #e5e5e5; border-radius: 12px; padding: 1.5rem; margin-bottom: 1rem; }
  .q-type-badge { display: inline-block; font-size: 11px; padding: 2px 8px; border-radius: 20px; background: #f1efe8; color: #5f5e5a; margin-bottom: 10px; }
  .italian-prompt { font-size: 30px; font-weight: 600; color: #185fa5; text-align: center; margin-bottom: 6px; }
  .italian-example { font-size: 13px; color: #666; text-align: center; margin-bottom: 1.5rem; line-height: 1.5; }
  .options-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .options-grid.wide { grid-template-columns: 1fr; }
  .opt-btn { background: #fff; border: 1px solid #ccc; border-radius: 8px; padding: 12px 14px; font-size: 15px; cursor: pointer; font-family: inherit; color: #1a1a1a; transition: background 0.12s, border-color 0.12s; text-align: left; }
  .opt-btn:hover:not(:disabled) { background: #f5f5f5; }
  .opt-btn.correct { background: #eaf3de; border-color: #639922; color: #3b6d11; }
  .opt-btn.wrong   { background: #fcebeb; border-color: #a32d2d; color: #a32d2d; }
  .opt-btn.reveal  { background: #eaf3de; border-color: #639922; color: #3b6d11; }
  .opt-btn:disabled { cursor: default; }
  /* fill-in */
  .fill-wrap { display: flex; gap: 8px; margin-bottom: 8px; }
  .fill-input { flex: 1; border: 1px solid #ccc; border-radius: 8px; padding: 10px 14px; font-size: 16px; font-family: inherit; outline: none; }
  .fill-input:focus { border-color: #185fa5; }
  .fill-input.correct { border-color: #639922; background: #eaf3de; color: #3b6d11; }
  .fill-input.wrong   { border-color: #a32d2d; background: #fcebeb; color: #a32d2d; }
  .fill-btn { background: #185fa5; border: none; border-radius: 8px; padding: 10px 18px; font-size: 15px; cursor: pointer; font-family: inherit; color: #fff; white-space: nowrap; }
  .fill-btn:disabled { background: #ccc; cursor: default; }
  /* feedback */
  .feedback { text-align: center; font-size: 14px; margin: 12px 0 0; min-height: 20px; font-weight: 500; }
  .feedback.ok { color: #3b6d11; }
  .feedback.ko { color: #a32d2d; }
  /* progress */
  .progress-bar-wrap { background: #f1efe8; border-radius: 20px; height: 6px; margin-bottom: 1rem; }
  .progress-bar { background: #185fa5; height: 6px; border-radius: 20px; transition: width 0.3s; }
  .score-row { display: flex; justify-content: space-between; font-size: 13px; color: #666; margin-bottom: 1.5rem; }
  /* results */
  .result-big   { font-size: 52px; font-weight: 600; text-align: center; margin: 1rem 0 0.25rem; color: #185fa5; }
  .result-label { font-size: 14px; color: #666; text-align: center; margin-bottom: 0.5rem; }
  .result-detail{ font-size: 15px; text-align: center; margin-bottom: 1.5rem; font-weight: 500; }
  .stars { font-size: 28px; text-align: center; margin-bottom: 1rem; }
  .missed-list  { background: #fcebeb; border: 1px solid #f0c0c0; border-radius: 10px; padding: 1rem 1.2rem; margin-bottom: 1.5rem; }
  .missed-list h3 { font-size: 13px; font-weight: 600; color: #a32d2d; margin-bottom: 8px; }
  .missed-item  { font-size: 14px; color: #1a1a1a; padding: 4px 0; border-bottom: 1px solid #f0c0c0; }
  .missed-item:last-child { border-bottom: none; }
  .missed-item span { color: #a32d2d; }
  .missed-item em { color: #3b6d11; font-style: normal; font-weight: 500; }
  /* misc */
  .center { text-align: center; }
  .nav-btns { display: flex; gap: 10px; margin-top: 1rem; }
  .nav-btns .btn-primary { width: auto; flex: 1; }
  .table-wrapper { background: #fff; border: 1px solid #e5e5e5; border-radius: 12px; overflow: hidden; margin-bottom: 1.5rem; }
  .note-box { background: #fffbe6; border: 1px solid #e8d87a; border-radius: 10px; padding: 10px 14px; font-size: 13px; color: #5a4e00; margin-bottom: 1.5rem; line-height: 1.6; }
  .note-box strong { color: #3a3200; }
  .section-label { font-size: 12px; font-weight: 600; color: #888; text-transform: uppercase; letter-spacing: 0.05em; margin: 1.2rem 0 0.6rem; }
</style>
</head>
<body>

<!-- ── INTRO SCREEN ── -->
<div id="s-intro" class="screen active">
  <h1>Possessive pronouns</h1>
  <p class="subtitle">Italian → English · Extended practice</p>

  <div class="note-box">
    <strong>⚠️ Tricky point:</strong> Italian <em>suo / sua / suoi / sue</em> covers THREE English pronouns depending on context: <em>his</em> (masculine owner), <em>her</em> (feminine owner), and <em>its</em> (thing/animal). The sentence context will always tell you which one to use!
  </div>

  <div class="table-wrapper">
    <table>
      <thead>
        <tr><th>Italian forms</th><th>Gender / Number</th><th>English</th></tr>
      </thead>
      <tbody>
        <tr>
          <td class="it-cell">mio · mia · miei · mie</td>
          <td><span class="badge badge-m">m.sg</span><span class="badge badge-f">f.sg</span><span class="badge badge-m">m.pl</span><span class="badge badge-f">f.pl</span></td>
          <td class="en-cell"><strong>my</strong></td>
        </tr>
        <tr>
          <td class="it-cell">tuo · tua · tuoi · tue</td>
          <td><span class="badge badge-m">m.sg</span><span class="badge badge-f">f.sg</span><span class="badge badge-m">m.pl</span><span class="badge badge-f">f.pl</span></td>
          <td class="en-cell"><strong>your</strong> <span style="font-size:12px;color:#888">(you = one person)</span></td>
        </tr>
        <tr>
          <td class="it-cell">suo · sua · suoi · sue</td>
          <td><span class="badge badge-m">m.sg</span><span class="badge badge-f">f.sg</span><span class="badge badge-m">m.pl</span><span class="badge badge-f">f.pl</span></td>
          <td class="en-cell"><strong>his</strong> / <strong>her</strong> / <strong>its</strong></td>
        </tr>
        <tr>
          <td class="it-cell">nostro · nostra · nostri · nostre</td>
          <td><span class="badge badge-m">m.sg</span><span class="badge badge-f">f.sg</span><span class="badge badge-m">m.pl</span><span class="badge badge-f">f.pl</span></td>
          <td class="en-cell"><strong>our</strong></td>
        </tr>
        <tr>
          <td class="it-cell">vostro · vostra · vostri · vostre</td>
          <td><span class="badge badge-m">m.sg</span><span class="badge badge-f">f.sg</span><span class="badge badge-m">m.pl</span><span class="badge badge-f">f.pl</span></td>
          <td class="en-cell"><strong>your</strong> <span style="font-size:12px;color:#888">(you = multiple people)</span></td>
        </tr>
        <tr>
          <td class="it-cell">loro</td>
          <td><span class="badge badge-inv">invariable</span></td>
          <td class="en-cell"><strong>their</strong></td>
        </tr>
      </tbody>
    </table>
  </div>

  <p class="section-label">Number of questions</p>
  <div class="length-row" id="len-row">
    <button class="len-btn" onclick="setLen(10,this)">10 questions</button>
    <button class="len-btn selected" onclick="setLen(20,this)">20 questions</button>
    <button class="len-btn" onclick="setLen(30,this)">30 questions</button>
    <button class="len-btn" onclick="setLen(0,this)">All (40)</button>
  </div>

  <div class="center">
    <button class="btn-start" onclick="startQuiz()">Start exercises →</button>
  </div>
</div>

<!-- ── QUIZ SCREEN ── -->
<div id="s-quiz" class="screen">
  <div class="progress-bar-wrap"><div class="progress-bar" id="prog"></div></div>
  <div class="score-row">
    <span id="q-counter">Question 1 / 20</span>
    <span id="q-score">Score: 0</span>
  </div>
  <div class="quiz-card" id="quiz-card">
    <div class="q-type-badge" id="q-type-badge">Multiple choice</div>
    <div class="italian-prompt" id="it-word"></div>
    <div class="italian-example" id="it-example"></div>
    <div id="mc-area">
      <div class="options-grid" id="options"></div>
    </div>
    <div id="fill-area" style="display:none;">
      <div class="fill-wrap">
        <input class="fill-input" id="fill-input" type="text" placeholder="Type the English pronoun…" autocomplete="off" autocorrect="off" spellcheck="false" />
        <button class="fill-btn" id="fill-btn" onclick="checkFill()">Check</button>
      </div>
    </div>
    <div class="feedback" id="feedback"></div>
  </div>
  <button class="btn-primary" id="next-btn" style="display:none;" onclick="nextQ()">Next →</button>
</div>

<!-- ── RESULT SCREEN ── -->
<div id="s-result" class="screen">
  <h1>Results</h1>
  <p class="subtitle">Exercise complete</p>
  <div class="stars" id="r-stars"></div>
  <div class="result-big" id="r-score"></div>
  <div class="result-label">correct answers</div>
  <div class="result-detail" id="r-msg"></div>
  <div id="missed-section"></div>
  <div class="nav-btns">
    <button class="btn-primary" onclick="goTo('s-intro')">← Review table</button>
    <button class="btn-primary" onclick="startQuiz()">Try again ↺</button>
  </div>
</div>

<script>
// ── Full question pool (40 questions, mix of MC and fill-in) ──
const pool = [
  // MY
  { it:"mio",    ex:"È il <b>mio</b> libro.",             ans:"my",   dist:["your","our","their"],  type:"mc" },
  { it:"mia",    ex:"È la <b>mia</b> borsa.",             ans:"my",   dist:["her","our","their"],   type:"mc" },
  { it:"miei",   ex:"Sono i <b>miei</b> amici.",          ans:"my",   dist:["our","their","his"],   type:"mc" },
  { it:"mie",    ex:"Sono le <b>mie</b> scarpe.",         ans:"my",   dist:["her","our","their"],   type:"fill" },
  { it:"mio",    ex:"Il <b>mio</b> cane si chiama Rex.",  ans:"my",   dist:["your","his","our"],    type:"mc" },
  { it:"mia",    ex:"<b>Mia</b> sorella abita a Roma.",   ans:"my",   dist:["her","your","their"],  type:"fill" },
  // YOUR (singular)
  { it:"tuo",    ex:"È il <b>tuo</b> zaino.",             ans:"your", dist:["my","our","his"],      type:"mc" },
  { it:"tua",    ex:"È la <b>tua</b> matita.",            ans:"your", dist:["her","my","their"],    type:"mc" },
  { it:"tuoi",   ex:"Sono i <b>tuoi</b> quaderni.",       ans:"your", dist:["my","his","their"],    type:"fill" },
  { it:"tue",    ex:"Sono le <b>tue</b> chiavi?",         ans:"your", dist:["her","my","their"],    type:"mc" },
  { it:"tuo",    ex:"Dov'è il <b>tuo</b> cane?",         ans:"your", dist:["my","his","our"],      type:"fill" },
  { it:"tua",    ex:"È bella la <b>tua</b> casa!",        ans:"your", dist:["her","our","their"],   type:"mc" },
  // HIS
  { it:"suo",    ex:"È il <b>suo</b> gatto. (Marco ha un gatto.)",   ans:"his", dist:["her","your","their"], type:"mc" },
  { it:"sua",    ex:"È la <b>sua</b> macchina. (Luca ha una macchina.)", ans:"his", dist:["her","our","my"], type:"mc" },
  { it:"suoi",   ex:"Sono i <b>suoi</b> libri. (Mario legge.)",      ans:"his", dist:["her","their","your"], type:"fill" },
  { it:"sue",    ex:"Sono le <b>sue</b> scarpe. (Giorgio va al mare.)", ans:"his", dist:["her","their","my"], type:"mc" },
  { it:"suo",    ex:"<b>Suo</b> padre è medico. (di Paolo)",          ans:"his", dist:["her","our","their"], type:"fill" },
  // HER
  { it:"suo",    ex:"È il <b>suo</b> cappello. (Giulia ama i cappelli.)", ans:"her", dist:["his","your","their"], type:"mc" },
  { it:"sua",    ex:"È la <b>sua</b> borsa. (Anna va a scuola.)",         ans:"her", dist:["his","our","my"],    type:"mc" },
  { it:"suoi",   ex:"Sono i <b>suoi</b> occhiali. (Marta non vede bene.)", ans:"her", dist:["his","their","your"], type:"fill" },
  { it:"sue",    ex:"Sono le <b>sue</b> scarpe. (Sofia si veste.)",       ans:"her", dist:["his","their","my"],   type:"mc" },
  { it:"sua",    ex:"<b>Sua</b> madre è insegnante. (di Elena)",          ans:"her", dist:["his","our","their"],  type:"fill" },
  // ITS
  { it:"suo",    ex:"Il cane mangia il <b>suo</b> cibo. (the dog's food)", ans:"its", dist:["his","our","their"], type:"mc" },
  { it:"sua",    ex:"La pianta ha perso la <b>sua</b> foglia. (the plant's leaf)", ans:"its", dist:["his","her","their"], type:"mc" },
  { it:"suoi",   ex:"Il gatto lecca le <b>sue</b> zampe. (its paws)",     ans:"its", dist:["his","her","their"],  type:"fill" },
  { it:"suo",    ex:"Il libro ha perso il <b>suo</b> segnalibro. (its bookmark)", ans:"its", dist:["his","her","our"], type:"fill" },
  // OUR
  { it:"nostro", ex:"È il <b>nostro</b> progetto.",       ans:"our",   dist:["your","their","my"],  type:"mc" },
  { it:"nostra", ex:"È la <b>nostra</b> scuola.",         ans:"our",   dist:["their","your","her"], type:"mc" },
  { it:"nostri", ex:"Sono i <b>nostri</b> amici.",        ans:"our",   dist:["their","your","my"],  type:"fill" },
  { it:"nostre", ex:"Sono le <b>nostre</b> biciclette.",  ans:"our",   dist:["their","your","her"], type:"mc" },
  { it:"nostro", ex:"Il <b>nostro</b> insegnante è bravo.", ans:"our", dist:["your","their","my"],  type:"fill" },
  { it:"nostra", ex:"<b>Nostra</b> nonna cucina benissimo.", ans:"our",dist:["your","their","her"], type:"mc" },
  // YOUR (plural)
  { it:"vostro", ex:"È il <b>vostro</b> insegnante.",     ans:"your",  dist:["our","their","his"],  type:"mc" },
  { it:"vostra", ex:"È la <b>vostra</b> classe.",         ans:"your",  dist:["our","their","my"],   type:"mc" },
  { it:"vostri", ex:"Sono i <b>vostri</b> quaderni.",     ans:"your",  dist:["our","their","my"],   type:"fill" },
  { it:"vostre", ex:"Sono le <b>vostre</b> borse?",       ans:"your",  dist:["our","their","her"],  type:"mc" },
  { it:"vostro", ex:"Dov'è il <b>vostro</b> professore?", ans:"your",  dist:["our","their","my"],   type:"fill" },
  // THEIR
  { it:"loro",   ex:"È la <b>loro</b> casa.",             ans:"their", dist:["our","your","his"],   type:"mc" },
  { it:"loro",   ex:"Sono i <b>loro</b> figli.",          ans:"their", dist:["our","your","her"],   type:"mc" },
  { it:"loro",   ex:"È <b>loro</b> la colpa?",            ans:"their", dist:["our","your","my"],    type:"fill" },
  { it:"loro",   ex:"I <b>loro</b> genitori sono arrivati.", ans:"their", dist:["our","your","his"], type:"fill" },
];

const allAnswers = ["my","your","his","her","its","our","their"];
let questions = [], qi = 0, score = 0, answered = false, missed = [];
let quizLen = 20;

function shuffle(arr) { return [...arr].sort(() => Math.random() - 0.5); }

function setLen(n, btn) {
  quizLen = n;
  document.querySelectorAll('.len-btn').forEach(b => b.classList.remove('selected'));
  btn.classList.add('selected');
}

function buildOptions(correct, distractors) {
  let pool2 = [...new Set([correct, ...distractors])];
  while (pool2.length < 4) {
    for (let a of shuffle(allAnswers)) {
      if (!pool2.includes(a)) { pool2.push(a); break; }
    }
  }
  return shuffle(pool2.slice(0, 4));
}

function startQuiz() {
  const n = quizLen === 0 ? pool.length : Math.min(quizLen, pool.length);
  questions = shuffle(pool).slice(0, n);
  qi = 0; score = 0; answered = false; missed = [];
  goTo('s-quiz');
  renderQ();
}

function renderQ() {
  const q = questions[qi];
  const total = questions.length;
  document.getElementById('prog').style.width = (qi / total * 100) + '%';
  document.getElementById('q-counter').textContent = 'Question ' + (qi + 1) + ' / ' + total;
  document.getElementById('q-score').textContent = 'Score: ' + score;
  document.getElementById('it-word').textContent = q.it;
  document.getElementById('it-example').innerHTML = q.ex;
  document.getElementById('feedback').textContent = '';
  document.getElementById('feedback').className = 'feedback';
  document.getElementById('next-btn').style.display = 'none';
  answered = false;

  const isFill = q.type === 'fill';
  document.getElementById('mc-area').style.display   = isFill ? 'none' : 'block';
  document.getElementById('fill-area').style.display = isFill ? 'block' : 'none';
  document.getElementById('q-type-badge').textContent = isFill ? 'Type the answer' : 'Multiple choice';

  if (isFill) {
    const inp = document.getElementById('fill-input');
    inp.value = '';
    inp.className = 'fill-input';
    inp.disabled = false;
    document.getElementById('fill-btn').disabled = false;
    setTimeout(() => inp.focus(), 50);
    inp.onkeydown = (e) => { if (e.key === 'Enter') checkFill(); };
  } else {
    const opts = buildOptions(q.ans, q.dist);
    const grid = document.getElementById('options');
    grid.innerHTML = '';
    for (const opt of opts) {
      const btn = document.createElement('button');
      btn.className = 'opt-btn';
      btn.textContent = opt;
      btn.onclick = () => checkMC(opt, q.ans);
      grid.appendChild(btn);
    }
  }
}

function checkMC(chosen, correct) {
  if (answered) return;
  answered = true;
  document.querySelectorAll('.opt-btn').forEach(b => {
    b.disabled = true;
    if (b.textContent === correct && chosen !== correct) b.classList.add('reveal');
    if (b.textContent === chosen) b.classList.add(chosen === correct ? 'correct' : 'wrong');
  });
  recordResult(chosen, correct);
}

function checkFill() {
  if (answered) return;
  const inp = document.getElementById('fill-input');
  const typed = inp.value.trim().toLowerCase();
  const correct = questions[qi].ans;
  answered = true;
  inp.disabled = true;
  document.getElementById('fill-btn').disabled = true;
  inp.classList.add(typed === correct ? 'correct' : 'wrong');
  recordResult(typed, correct);
}

function recordResult(chosen, correct) {
  const fb = document.getElementById('feedback');
  if (chosen === correct) {
    score++;
    fb.textContent = '✓ Correct!';
    fb.classList.add('ok');
  } else {
    fb.textContent = 'Not quite: the answer is "' + correct + '"';
    fb.classList.add('ko');
    missed.push({ it: questions[qi].it, ex: questions[qi].ex, chosen, correct });
  }
  document.getElementById('q-score').textContent = 'Score: ' + score;
  const nb = document.getElementById('next-btn');
  nb.style.display = 'block';
  nb.textContent = (qi + 1 < questions.length) ? 'Next →' : 'See results →';
}

function nextQ() {
  qi++;
  if (qi < questions.length) { renderQ(); } else { showResult(); }
}

function showResult() {
  document.getElementById('prog').style.width = '100%';
  goTo('s-result');
  const total = questions.length;
  const pct = Math.round(score / total * 100);
  document.getElementById('r-score').textContent = score + ' / ' + total;
  let msg, stars;
  if (pct === 100) { msg = 'Perfect! Excellent work! 🎉'; stars = '⭐⭐⭐'; }
  else if (pct >= 80) { msg = 'Great job! Almost there.'; stars = '⭐⭐'; }
  else if (pct >= 60) { msg = 'Good effort! Keep practising.'; stars = '⭐'; }
  else { msg = 'Keep going, you\'ll get there!'; stars = ''; }
  document.getElementById('r-stars').textContent = stars;
  document.getElementById('r-msg').textContent = msg;

  const sec = document.getElementById('missed-section');
  if (missed.length > 0) {
    sec.innerHTML = '<div class="missed-list"><h3>Review these (' + missed.length + '):</h3>' +
      missed.map(m => `<div class="missed-item"><span>${m.it}</span> → you said <span>${m.chosen || '(blank)'}</span>, correct: <em>${m.correct}</em></div>`).join('') +
      '</div>';
  } else {
    sec.innerHTML = '';
  }
}

function goTo(id) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}
</script>
</body>
</html>
