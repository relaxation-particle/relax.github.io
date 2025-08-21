
[particles.html](https://github.com/user-attachments/files/21921425/particles.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>Interactive Particle Attractor — Natural Push Burst Effect</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <style>
    :root{--bg:#050814;--panel:#0f1724;--muted:#9aa4c0;--accent:#7ee0d9}
    html,body{height:100%;margin:0;background:radial-gradient(circle at top,var(--bg),#02040b);color:#dbe7ff}
    canvas{display:block;width:100vw;height:100vh;cursor:crosshair}
    #controls{position:fixed;left:12px;top:12px;background:rgba(10,14,24,0.6);backdrop-filter:blur(6px);padding:10px;border-radius:10px;border:1px solid rgba(255,255,255,0.04)}
    button{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted);padding:6px 10px;border-radius:8px;margin-right:6px;cursor:pointer}
    button:hover{color:var(--accent);border-color:var(--accent)}
    label{color:var(--muted);font-size:12px;margin-left:6px}
  </style>
</head>
<body>
  <canvas id="canvas"></canvas>
  <div id="controls">
    <button id="gravityWaveBtn">Gravity Wave (G)</button>
    <button id="colorCycleBtn">Color Cycle (C)</button>
    <button id="burstBtn">Burst (B / Click)</button>
    <button id="resetBtn">Reset</button>
  </div>

  <script>
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');
    let W = canvas.width = innerWidth;
    let H = canvas.height = innerHeight;

    const palette = ['#7ee0d9','#7aa8ff','#f6a6ff','#ffd36b','#9ef48a'];
    let particles = [];
    let gravityWave = false;
    let colorCycle = true;
    let hueCycle = 0;
    let mouse = { x: W/2, y: H/2, down:false };

    const MAX_PARTICLES = 6000;
    const INITIAL_PARTICLES = 220;

    class Particle {
      constructor(x,y){
        this.x = x; this.y = y;
        this.vx = (Math.random()-0.5)*0.6;
        this.vy = (Math.random()-0.5)*0.6;
        this.size = Math.random()*3 + 1.2;
        this.baseColor = Math.floor(Math.random()*palette.length);
      }
      update(){
        const dx = mouse.x - this.x;
        const dy = mouse.y - this.y;
        const dist = Math.sqrt(dx*dx + dy*dy) || 1;
        let force = Math.min(120 / dist, 4.5);
        if(gravityWave){
          force += Math.sin(Date.now()/300) * 3.0;
        }
        this.vx += (dx/dist) * force * 0.02;
        this.vy += (dy/dist) * force * 0.02;
        this.x += this.vx;
        this.y += this.vy;
        this.vx *= 0.96;
        this.vy *= 0.96;
        if(this.x < -60) this.x = W + 60;
        if(this.x > W + 60) this.x = -60;
        if(this.y < -60) this.y = H + 60;
        if(this.y > H + 60) this.y = -60;
        this.draw();
      }
      draw(){
        const shift = Math.floor(hueCycle/30) % palette.length;
        const color = palette[(this.baseColor + shift + palette.length) % palette.length];
        const g = ctx.createRadialGradient(this.x, this.y, 0, this.x, this.y, Math.max(1, this.size*6));
        g.addColorStop(0, hexToRgba(color, 0.95));
        g.addColorStop(0.35, hexToRgba(color, 0.28));
        g.addColorStop(1, hexToRgba(color, 0));
        ctx.beginPath();
        ctx.fillStyle = g;
        ctx.arc(this.x, this.y, Math.max(0.6, this.size), 0, Math.PI*2);
        ctx.fill();
      }
    }

    function initParticles(n=INITIAL_PARTICLES){
      particles.length = 0;
      for(let i=0;i<n;i++) particles.push(new Particle(Math.random()*W, Math.random()*H));
    }

    function burstParticles(count=60, burstSpeed=10, pushRadius=150){
      for(let i=0;i<count;i++){
        const x = mouse.x + (Math.random()-0.5)*18;
        const y = mouse.y + (Math.random()-0.5)*18;
        const p = new Particle(x,y);
        const angle = Math.random()*Math.PI*2;
        const speed = burstSpeed * (0.6 + Math.random()*0.8);
        p.vx = Math.cos(angle)*speed + (Math.random()-0.5)*0.6;
        p.vy = Math.sin(angle)*speed + (Math.random()-0.5)*0.6;
        p.size *= 1 + Math.random()*0.8;
        particles.push(p);
      }
      particles.forEach(p => {
        const dx = p.x - mouse.x;
        const dy = p.y - mouse.y;
        const dist = Math.sqrt(dx*dx + dy*dy);
        if(dist < pushRadius){
          const randomness = 0.5 + Math.random()*1.5;
          const pushStrength = (1 - dist/pushRadius) * 8 * randomness;
          p.vx += (dx/dist) * pushStrength;
          p.vy += (dy/dist) * pushStrength;
        }
      });
      if(particles.length > MAX_PARTICLES) particles.splice(0, particles.length - MAX_PARTICLES);
    }

    function animate(){
      ctx.fillStyle = 'rgba(3,6,14,0.12)';
      ctx.fillRect(0,0,W,H);
      for(let i=0;i<particles.length;i++) particles[i].update();
      if(colorCycle) hueCycle = (hueCycle + 1) % 360;
      requestAnimationFrame(animate);
    }

    function hexToRgba(hex, a){
      const h = hex.replace('#','');
      const bigint = parseInt(h,16);
      const r = (bigint >> 16) & 255;
      const g = (bigint >> 8) & 255;
      const b = bigint & 255;
      return `rgba(${r},${g},${b},${a})`;
    }

    window.addEventListener('resize', ()=>{W = canvas.width = innerWidth; H = canvas.height = innerHeight});
    window.addEventListener('mousemove', e=>{ const r = canvas.getBoundingClientRect(); mouse.x = e.clientX - r.left; mouse.y = e.clientY - r.top; });
    window.addEventListener('click', ()=> burstParticles(60, 12, 180));

    window.addEventListener('keydown', e=>{
      const k = e.key.toLowerCase();
      if(k === 'g') gravityWave = !gravityWave;
      if(k === 'c') colorCycle = !colorCycle;
      if(k === 'b') burstParticles(60, 12, 180);
      if(k === 'r') initParticles(INITIAL_PARTICLES);
    });

    document.getElementById('gravityWaveBtn').onclick = ()=> gravityWave = !gravityWave;
    document.getElementById('colorCycleBtn').onclick = ()=> colorCycle = !colorCycle;
    document.getElementById('burstBtn').onclick = ()=> burstParticles(60, 12, 180);
    document.getElementById('resetBtn').onclick = ()=> initParticles(INITIAL_PARTICLES);

    initParticles(INITIAL_PARTICLES);
    ctx.fillStyle = '#02050a'; ctx.fillRect(0,0,W,H);
    animate();
  </script>
</body>
</html>
