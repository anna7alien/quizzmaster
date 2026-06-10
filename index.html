// QuizPWA core logic
const LANGS = ['en','de','fr','es','it'];
const LANG_NAMES = {en:'English',de:'Deutsch',fr:'Français',es:'Español',it:'Italiano'};

// Basic heuristic language detection based on stopwords/keywords
function detectLanguage(text){
  const s = text.toLowerCase();
  const scores = {en:0,de:0,fr:0,es:0,it:0};
  const dict = {
    en:['the','and','is','are','of','to','in','with','for','that','this'],
    de:['der','die','das','und','ist','sind','mit','für','dass','nicht','ein'],
    fr:['le','la','les','et','est','sont','avec','pour','que','ce','une'],
    es:['el','la','los','y','es','son','con','para','que','este','una'],
    it:['il','la','i','e','è','sono','con','per','che','questo','una']
  };
  for(const [lang,words] of Object.entries(dict)){
    for(const w of words){ if(s.includes(` ${w} `) || s.startsWith(w+" ") || s.endsWith(" "+w)) scores[lang]++; }
  }
  // fallback: diacritics and punctuation hints
  if(/[àâçéèêëîïôûùüÿœ]/.test(s)) scores.fr+=2;
  if(/[áéíóúñ]/.test(s)) scores.es+=2;
  if(/[àèéìòù]/.test(s) && s.includes(' che ')) scores.it+=2;
  if(s.includes(' der ')||s.includes(' die ')||s.includes(' das ')) scores.de+=2;
  // choose max
  let best='en', bestScore=-1;
  for(const l of LANGS){ if(scores[l]>bestScore){best=l;bestScore=scores[l];} }
  return best;
}

// Split text into sentences and extract key terms
function splitSentences(text){
  return text.replace(/\n+/g,' ').split(/(?<=[.!?])\s+/).map(s=>s.trim()).filter(Boolean);
}

function topTerms(text, n=8){
  const s = text.toLowerCase().replace(/[^\p{L}\s]/gu,' ');
  const words = s.split(/\s+/).filter(w=>w.length>3);
  const stop = new Set(['the','and','are','with','from','this','that','have','were','their','your','about','there','which','into','also','than','weil','oder','aber','nicht','eine','einer','sein','sind','und','der','die','das','les','pour','avec','que','est','sont','elle','vous','dans','los','las','para','como','cuando','donde','pero','este','sono','sono','per','anche','come','dove','quando']);
  const freq={};
  for(const w of words){ if(!stop.has(w)) freq[w]=(freq[w]||0)+1; }
  return Object.entries(freq).sort((a,b)=>b[1]-a[1]).slice(0,n).map(([w])=>w);
}

// Generate multiple-choice questions heuristically
function generateQuestionsFromText(text, lang){
  const sentences = splitSentences(text);
  const terms = topTerms(text, 10);
  const qs=[];
  const templates = {
    en: (term)=>({q:`What is ${term}?`,correct:term,options:shuffle([term,'Concept','Process','Location'])}),
    de: (term)=>({q:`Was ist ${term}?`,correct:term,options:shuffle([term,'Begriff','Prozess','Ort'])}),
    fr: (term)=>({q:`Qu'est-ce que ${term} ?`,correct:term,options:shuffle([term,'Concept','Processus','Lieu'])}),
    es: (term)=>({q:`¿Qué es ${term}?`,correct:term,options:shuffle([term,'Concepto','Proceso','Lugar'])}),
    it: (term)=>({q:`Che cos'è ${term}?`,correct:term,options:shuffle([term,'Concetto','Processo','Luogo'])}),
  };
  // sentence-based true/false
  for(const s of sentences.slice(0,6)){
    const t = s.replace(/\s+/g,' ').trim();
    const trueFalse = Math.random()>0.5;
    if(trueFalse){
      const neg = negateSentence(t, lang);
      const correct = Math.random()>0.5;
      const q = correct? t : neg;
      qs.push({q: q, options: shuffle([t,neg,'Unknown','N/A']), correct: correct? t : neg});
    }
  }
  // term-based
  const tmpl = templates[lang]||templates.en;
  for(const term of terms.slice(0,6)){
    const item = tmpl(term);
    // ensure options unique
    item.options = Array.from(new Set(item.options.concat(fuzzyVariants(term)))).slice(0,4);
    if(item.options.length<4){
      item.options = shuffle(item.options.concat(['Other','None','All'])).slice(0,4);
    }
    qs.push({q:item.q, options:item.options, correct:item.correct});
  }
  return dedupeQuestions(qs).slice(0,10);
}

function negateSentence(s, lang){
  switch(lang){
    case 'de': return s.replace(/ ist /,' ist nicht ').replace(/ sind /,' sind nicht ');
    case 'fr': return s.replace(/ est /,' n\'est pas ').replace(/ sont /,' ne sont pas ');
    case 'es': return s.replace(/ es /,' no es ').replace(/ son /,' no son ');
    case 'it': return s.replace(/ è /,' non è ').replace(/ sono /,' non sono ');
    default: return s.replace(/ is /,' is not ').replace(/ are /,' are not ');
  }
}

function fuzzyVariants(term){
  const t = term;
  const v = new Set([t.charAt(0).toUpperCase()+t.slice(1), t.toLowerCase(), t.toUpperCase()]);
  if(t.length>5) v.add(t.slice(0,4));
  return Array.from(v).filter(x=>x!==t);
}

function dedupeQuestions(qs){
  const seen = new Set();
  return qs.filter(q=>{ const k=q.q.toLowerCase(); if(seen.has(k)) return false; seen.add(k); return true; });
}

function shuffle(a){ return a.map(x=>[Math.random(),x]).sort((p,q)=>p[0]-q[0]).map(x=>x[1]); }

// State
let reviewedQuestions = []; // pending review
let quizQuestions = []; // confirmed and used in quiz
let currentIndex = 0, score = 0, currentLang = 'en';

// UI helpers
function setActiveTab(id){
  document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

function renderReviewList(){
  const list = document.getElementById('reviewList');
  list.innerHTML='';
  if(reviewedQuestions.length===0){
    list.innerHTML = '<div class="hint">No questions yet. Extract or paste text first.</div>';
    return;
  }
  reviewedQuestions.forEach((q,i)=>{
    const div = document.createElement('div');
    div.className='item';
    div.innerHTML = `
      <label>Question</label>
      <input type="text" value="${escapeHtml(q.q)}" data-key="q" data-idx="${i}">
      <div class="opt"></div>
      <small>Correct: <strong>${escapeHtml(q.correct)}</strong></small>
      <div class="actions" style="margin-top:8px">
        <button class="btn" data-del="${i}">Delete</button>
      </div>
    `;
    const opt = div.querySelector('.opt');
    q.options.forEach((o,j)=>{
      const input = document.createElement('input');
      input.type='text'; input.value=o; input.dataset.key=`opt-${j}`; input.dataset.idx=i; input.style.flex='1';
      opt.appendChild(input);
    });
    list.appendChild(div);
  });
}

function escapeHtml(s){return s.replace(/[&<>"']/g, c=>({"&":"&amp;","<":"&lt;",">":"&gt;","\"":"&quot;","'":"&#39;"}[c]));}

function loadScores(){
  const arr = JSON.parse(localStorage.getItem('quizpwa_scores')||'[]');
  const list = document.getElementById('scoreList');
  list.innerHTML='';
  arr.sort((a,b)=>b.points-a.points);
  for(const s of arr){
    const li=document.createElement('li');
    li.textContent = `${s.points} pts — ${new Date(s.date).toLocaleDateString()} — ${LANG_NAMES[s.lang]||s.lang}`;
    list.appendChild(li);
  }
}

function saveScore(points){
  const arr = JSON.parse(localStorage.getItem('quizpwa_scores')||'[]');
  arr.push({points, date: Date.now(), lang: currentLang});
  localStorage.setItem('quizpwa_scores', JSON.stringify(arr));
  loadScores();
}

function saveQuestionsLocally(){
  localStorage.setItem('quizpwa_saved', JSON.stringify(reviewedQuestions));
}

function restoreSavedQuestions(){
  const data = localStorage.getItem('quizpwa_saved');
  if(data){ try{ reviewedQuestions = JSON.parse(data)||[]; }catch{} }
}

// Quiz logic
function startQuiz(){
  if(quizQuestions.length===0){
    document.getElementById('quizIntro').classList.remove('hidden');
    document.getElementById('quizContainer').classList.add('hidden');
    return;
  }
  currentIndex=0; score=0;
  document.getElementById('quizIntro').classList.add('hidden');
  document.getElementById('quizContainer').classList.remove('hidden');
  document.getElementById('nextBtn').disabled=true;
  renderQuestion();
}

function renderQuestion(){
  const q = quizQuestions[currentIndex];
  document.getElementById('questionText').textContent = q.q;
  const choices = document.getElementById('choices');
  choices.innerHTML='';
  q.options.forEach(opt=>{
    const btn = document.createElement('button');
    btn.textContent = opt;
    btn.addEventListener('click',()=>selectChoice(btn, q, opt));
    choices.appendChild(btn);
  });
  updateProgress();
}

function selectChoice(btn, q, opt){
  const disabledAll = Array.from(document.querySelectorAll('#choices button'));
  disabledAll.forEach(b=>b.disabled=true);
  if(opt===q.correct){ btn.classList.add('correct'); score += 10; }
  else { btn.classList.add('wrong'); disabledAll.find(b=>b.textContent===q.correct)?.classList.add('correct'); }
  document.getElementById('nextBtn').disabled=false;
}

function nextQuestion(){
  currentIndex++;
  if(currentIndex>=quizQuestions.length){
    // end
    document.getElementById('questionText').textContent = endMessage(currentLang, score);
    document.getElementById('choices').innerHTML='';
    document.getElementById('nextBtn').disabled=true;
    saveScore(score);
    return;
  }
  document.getElementById('nextBtn').disabled=true;
  renderQuestion();
}

function endMessage(lang, sc){
  const msgs={
    en:(p)=>`Finished! Score: ${p}`,
    de:(p)=>`Fertig! Punkte: ${p}`,
    fr:(p)=>`Terminé ! Score : ${p}`,
    es:(p)=>`¡Terminado! Puntos: ${p}`,
    it:(p)=>`Finito! Punteggio: ${p}`
  }; return (msgs[lang]||msgs.en)(sc);
}

// PDF extraction via pdf.js
async function extractTextFromPDF(file){
  const arrayBuffer = await file.arrayBuffer();
  const pdf = await pdfjsLib.getDocument({data: arrayBuffer}).promise;
  let text='';
  for(let i=1;i<=pdf.numPages;i++){
    const page = await pdf.getPage(i);
    const content = await page.getTextContent();
    text += content.items.map(it=>it.str).join(' ') + '\n';
  }
  return text;
}

// Image OCR via Tesseract.js (auto language)
async function ocrImage(file){
  const { createWorker } = Tesseract;
  const worker = await createWorker();
  const { data: { text } } = await worker.recognize(URL.createObjectURL(file));
  await worker.terminate();
  return text;
}

// Wire up
window.addEventListener('DOMContentLoaded',()=>{
  // tabs
  document.querySelectorAll('.tab-btn').forEach(btn=>{
    btn.addEventListener('click',()=>setActiveTab(btn.dataset.tab));
  });

  restoreSavedQuestions();
  renderReviewList();
  loadScores();

  const pdfInput = document.getElementById('pdfInput');
  const imgInput = document.getElementById('imageInput');
  const manualText = document.getElementById('manualText');
  const extractBtn = document.getElementById('extractBtn');
  const clearBtn = document.getElementById('clearBtn');
  const preview = document.getElementById('extractedPreview');
  const det = document.getElementById('detectedLang');

  pdfInput.addEventListener('change',()=>{
    document.getElementById('pdfName').textContent = pdfInput.files[0]?.name||'';
  });
  imgInput.addEventListener('change',()=>{
    document.getElementById('imgName').textContent = imgInput.files[0]?.name||'';
  });

  clearBtn.addEventListener('click',()=>{
    manualText.value=''; preview.textContent=''; det.textContent='';
    pdfInput.value=''; imgInput.value='';
    document.getElementById('pdfName').textContent='';
    document.getElementById('imgName').textContent='';
  });

  extractBtn.addEventListener('click', async ()=>{
    preview.textContent='Processing…';
    let text = manualText.value.trim();
    try{
      if(!text && pdfInput.files[0]){
        text = await extractTextFromPDF(pdfInput.files[0]);
      } else if(!text && imgInput.files[0]){
        text = await ocrImage(imgInput.files[0]);
      }
    }catch(e){
      console.error(e); preview.textContent='Error extracting text'; return;
    }
    if(!text){ preview.textContent='No text found.'; return; }
    currentLang = detectLanguage(text);
    det.textContent = `Detected language: ${LANG_NAMES[currentLang]} (${currentLang})`;
    preview.textContent = text.slice(0,1200);
    // generate questions
    reviewedQuestions = generateQuestionsFromText(text, currentLang);
    renderReviewList();
    setActiveTab('review');
  });

  // Review list edits & deletion
  document.getElementById('reviewList').addEventListener('input',(e)=>{
    const idx = e.target.dataset.idx; const key = e.target.dataset.key;
    if(idx==null) return;
    if(key==='q') reviewedQuestions[idx].q = e.target.value;
    else if(key?.startsWith('opt-')){
      const j = +key.split('-')[1];
      reviewedQuestions[idx].options[j] = e.target.value;
    }
  });
  document.getElementById('reviewList').addEventListener('click',(e)=>{
    const del = e.target.dataset.del;
    if(del!=null){ reviewedQuestions.splice(+del,1); renderReviewList(); }
  });

  document.getElementById('confirmQuestions').addEventListener('click',()=>{
    // Ensure each question still has a correct option; if not, set first option
    reviewedQuestions = reviewedQuestions.map(q=>{
      if(!q.options.includes(q.correct)) q.correct = q.options[0];
      return q;
    });
    quizQuestions = reviewedQuestions.map(q=>({q:q.q, options:shuffle(q.options.slice(0,4)), correct:q.correct}));
    startQuiz(); setActiveTab('quiz');
  });

  document.getElementById('saveQuestions').addEventListener('click',()=>{
    saveQuestionsLocally();
    alert('Saved to localStorage.');
  });

  document.getElementById('nextBtn').addEventListener('click', nextQuestion);

  document.getElementById('clearScores').addEventListener('click',()=>{
    localStorage.removeItem('quizpwa_scores'); loadScores();
  });
});
