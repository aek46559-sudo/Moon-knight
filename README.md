# Moon-knight
3<!doctype html>
<html lang="ar">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>لعبة فارس القمر</title>
  <style>
    html,body{height:100%;margin:0;background:#071226;color:#ddd;font-family:system-ui,Segoe UI,Arial}
    #game{display:block;margin:0 auto;background:#071226;image-rendering:pixelated}
    .ui{width:800px;margin:12px auto;text-align:center}
    button{padding:8px 12px;border-radius:6px;border:0;background:#1b3245;color:#fff}
    .row{display:flex;gap:8px;justify-content:center}
    .rtl{direction:rtl}
  </style>
</head>
<body class="rtl">
  <div class="ui">
    <h1>لعبة فارس القمر</h1>
    <p>دافع عن نار المخيم تحت القمر الكامل — حرِّك الفارس واقضِ على الظلال!</p>
    <div class="row">
      <button id="startBtn">ابدأ اللعبة</button>
      <button id="restartBtn">إعادة</button>
    </div>
    <p>التحكم: ← و → للحركة ، مفتاح المسافة أو Z للضربة</p>
  </div>

  <canvas id="game" width="400" height="512"></canvas>

  <script>
  // Simple retro-style canvas game: "Moon Knight"
  (()=>{
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');
    const W = canvas.width, H = canvas.height;
    const SCALE = 2; // for crisp pixels via CSS scaling
    canvas.style.width = (W*SCALE) + 'px';
    canvas.style.height = (H*SCALE) + 'px';

    // Game state
    let keys = {}, running=false, last=0, spawnTimer=0, score=0, gameOver=false;
    let enemies = [];

    const player = {
      x: W/2, y: H-120, w:34, h:48, vx:0, speed:1.8, facing:1, swing:0
    };

    const campfire = {x: W/2, y: H-60, radius:28, hp:100};

    function reset(){
      running=false; last=0; spawnTimer=0; score=0; gameOver=false; enemies=[]; campfire.hp=100;
      player.x = W/2; player.vx=0; player.swing=0; player.facing=1;
    }

    function start(){ reset(); running=true; last=performance.now(); loop(last); }

    function spawnEnemy(){
      // enemy spawns at random side, moves toward campfire
      const side = Math.random()<0.5? -1:1;
      const x = side<0? 30 : W-30;
      const y = H-120 - Math.random()*60;
      const speed = 0.3 + Math.random()*0.6 + score*0.01;
      enemies.push({x,y,w:26,h:36,side,speed,dead:false,anim:0});
    }

    function update(dt){
      if(gameOver) return;
      // player movement
      const move = (keys['ArrowLeft']||keys['a'])? -1 : (keys['ArrowRight']||keys['d'])? 1 : 0;
      player.vx = move*player.speed;
      if(move!==0) player.facing = move;
      player.x += player.vx * dt;
      player.x = Math.max(24, Math.min(W-24, player.x));

      // swing
      if(player.swing>0) player.swing -= dt*0.01;

      // enemies
      spawnTimer += dt;
      if(spawnTimer > 800 - Math.min(500, score*6)) { spawnTimer=0; spawnEnemy(); }
      for(let i=enemies.length-1;i>=0;i--){
        const e = enemies[i];
        // move toward campfire
        const dx = (campfire.x - e.x);
        const dy = (campfire.y - e.y);
        const dist = Math.sqrt(dx*dx+dy*dy) || 1;
        e.x += (dx/dist) * e.speed * dt*0.06;
        e.y += (dy/dist) * e.speed * dt*0.06;
        e.anim += dt*0.02;
        // collision with campfire
        if(Math.hypot(e.x-campfire.x, e.y-campfire.y) < campfire.radius+10){
          campfire.hp -= 10; enemies.splice(i,1);
          if(campfire.hp<=0){ campfire.hp=0; gameOver=true; running=false; }
          continue;
        }
        // hit by player swing
        if(player.swing>0){
          const sx = player.x + player.facing*30;
          const sy = player.y - 6;
          if(Math.hypot(e.x-sx, e.y-sy) < 28){ score += 5; enemies.splice(i,1); }
        }
        // cleanup far away
        if(e.x< -40 || e.x>W+40) enemies.splice(i,1);
      }
    }

    function drawMoon(){
      // large moon with subtle texture
      const mx = W*0.25, my = H*0.18, r=72;
      const grd = ctx.createRadialGradient(mx-10,my-10,r*0.2,mx,my,r);
      grd.addColorStop(0,'#f7f9ff'); grd.addColorStop(1,'#bcd2ff');
      ctx.fillStyle = grd;
      ctx.beginPath(); ctx.arc(mx,my,r,0,Math.PI*2); ctx.fill();
      ctx.globalAlpha=0.25; ctx.fillStyle='#ffffff'; for(let i=0;i<20;i++){ ctx.fillRect(mx-10+Math.cos(i)*10,my-8+Math.sin(i)*6,2,2);} ctx.globalAlpha=1;
    }

    function drawBackground(){
      // gradient sky
      const g = ctx.createLinearGradient(0,0,0,H);
      g.addColorStop(0,'#04122b'); g.addColorStop(1,'#051022');
      ctx.fillStyle = g; ctx.fillRect(0,0,W,H);
      // pine silhouettes
      ctx.fillStyle='#041827';
      for(let i=0;i<6;i++){
        const tx = i*(W/6)+ (i%2?20:-20);
        ctx.beginPath(); ctx.moveTo(tx,H*0.15); ctx.lineTo(tx-40,H*0.8); ctx.lineTo(tx+40,H*0.8); ctx.closePath(); ctx.fill();
      }
      drawMoon();
    }

    function drawCampfire(x,y,r,hp){
      // wood
      ctx.fillStyle='#5a3b2a'; ctx.fillRect(x-28,y+12,56,8);
      // fire (pixel-y)
      const flameColors = ['#ffd66b','#ff8a33','#ff3b00'];
      for(let i=0;i<5;i++){
        const px = x + (Math.random()-0.5)*r*0.6;
        const py = y - Math.random()*r*0.9;
        ctx.fillStyle = flameColors[i%3]; ctx.fillRect(px-3,py-3,6,6);
      }
      // hp bar
      ctx.fillStyle='#333'; ctx.fillRect(10,10,120,12);
      ctx.fillStyle='#2ecc71'; ctx.fillRect(10,10, Math.max(0,120*(hp/100)),12);
      ctx.strokeStyle='#000'; ctx.strokeRect(10,10,120,12);
    }

    function drawPlayer(){
      // simple pixel-ish knight
      ctx.save();
      const px = Math.round(player.x), py = Math.round(player.y);
      // body
      ctx.fillStyle='#6b7a86'; ctx.fillRect(px-18,py-36,36,40);
      // helm
      ctx.fillStyle='#5b6570'; ctx.fillRect(px-18,py-48,36,14);
      // visor
      ctx.fillStyle='#29323a'; ctx.fillRect(px-6,py-46,12,6);
      // arms
      ctx.fillRect(px-28,py-26,10,8); ctx.fillRect(px+18,py-26,10,8);
      // legs
      ctx.fillRect(px-14,py+4,12,14); ctx.fillRect(px+2,py+4,12,14);
      // sword if swinging
      if(player.swing>0){
        ctx.fillStyle='#cfcfcf';
        const sx = px + player.facing*28; const sy = py-6;
        ctx.fillRect(sx-4,sy-20,8,36);
        ctx.fillStyle='#8f6b3a'; ctx.fillRect(sx-10,sy+16,20,4);
      }
      ctx.restore();
    }

    function drawEnemies(){
      for(const e of enemies){
        ctx.save();
        ctx.translate(e.x,e.y);
        // shadowy creature
        ctx.fillStyle='#071422'; ctx.fillRect(-13,-18,26,36);
        ctx.fillStyle='#122330'; ctx.fillRect(-9,-14,18,8);
        ctx.restore();
      }
    }

    function drawUI(){
      ctx.fillStyle='#fff'; ctx.font='12px monospace'; ctx.fillText('النتيجة: '+score, W-110, 20);
      if(gameOver){ ctx.fillStyle='rgba(0,0,0,0.6)'; ctx.fillRect(0,0,W,H);
        ctx.fillStyle='#fff'; ctx.font='20px monospace'; ctx.fillText('انتهت اللعبة', W/2-60,H/2-10);
        ctx.font='12px monospace'; ctx.fillText('اضغط إعادة للعب', W/2-50,H/2+14);
      }
    }

    function render(now){
      // retro pixelated look: draw to offscreen tiny canvas? we already use small canvas
      drawBackground();
      drawEnemies();
      drawCampfire(campfire.x,campfire.y,20,campfire.hp);
      drawPlayer();
      drawUI();
    }

    function loop(t){
      if(!last) last=t; const dt = t-last; last=t;
      update(dt);
      render(t);
      if(running) requestAnimationFrame(loop);
    }

    // input
    window.addEventListener('keydown',e=>{
      keys[e.key]=true;
      if((e.key===' ' || e.key==='z' || e.key==='Z') && player.swing<=0 && !gameOver){ player.swing = 1.0; }
    });
    window.addEventListener('keyup',e=>{ keys[e.key]=false; });

    document.getElementById('startBtn').addEventListener('click', ()=>{ if(!running){ start(); } });
    document.getElementById('restartBtn').addEventListener('click', ()=>{ reset(); start(); });

    // initial draw
    reset(); render();

  })();
  </script>
</body>
</html>


رائع — صنعت لك لعبة بسيطة باسم «فارس القمر» ورفعتها كملف HTML في مساحة العمل. اللعبة عبارة عن متصفح صغير بخلفية غابة ليلية وقمر مكتمل: عليك تحريك الفارس والدفاع عن نار المخيم من مخلوقات الظل.

ماذا يحتوي الملف

اسم الملف: لعبة فارس القمر - index.html (موجود الآن في لوحة المستندات).

طريقة اللعب: تحرّك بالأسهم ← → أو a / d، اضغط المسافة أو Z للضربة.

آليات: تظهر أعداء تدريجيًا ويقتربون من النار — إذا وصلت النار إلى الصفر تنتهي اللعبة. تكسب نقاط بقتل الأعداء.

تصميم: أسلوب رجعي بسيط مناسب لشعور Game Boy Advance/البكسل.


كيفية التشغيل

افتح مستند لعبة فارس القمر - index.html في متصفح حديث (سحب وإفلات الملف في نافذة المتصفح أو فتح الملف عبر File → Open).

اضغط "ابدأ اللعبة" أو "إعادة" لبدء اللعب.


هل تريد أيّ من التالي الآن؟

أضيف تحسينات (مستويات، صوت، تأثيرات بكسل إضافية، حفظ أعلى نتيجة) — أطبّقها فورًا.

تحويل اللعبة إلى ملف واحد قابل للتحميل (ZIP) أو إلى صفحة جاهزة للنشر على GitHub Pages.

أو تغيّر موضوع اللعبة (مثل تغيير فارس إلى ساحر، الخلفية إلى قلعة، أو تحويلهاعملاً متعدد اللاعبين بسيطًا).


اختر ما تريد أعدله أو أضيفه وسأعدّله لك الآن!
