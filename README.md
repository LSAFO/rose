<!DOCTYPE html>
<html lang="ru"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>для тебя</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
html,body{margin:0;height:100%;overflow:hidden;background:#1a0b14}
canvas{position:fixed;inset:0;width:100%;height:100%}
h1{position:fixed;top:calc(20px + env(safe-area-inset-top));left:0;right:0;margin:0;text-align:center;color:#d9c4cc;font:300 20px system-ui,sans-serif}
h1::after{content:"|";animation:b 1s steps(1) infinite;margin-left:3px}
@keyframes b{50%{opacity:0}}
#ed{position:fixed;left:10px;right:10px;bottom:calc(10px + env(safe-area-inset-bottom));height:23vh;background:#15121bee;border:1px solid #2d2633;border-radius:12px;font:11px/1.6 ui-monospace,Menlo,monospace;color:#c9c5d3;overflow:hidden;display:flex;flex-direction:column}
#bar{padding:8px 12px;color:#777184;border-bottom:1px solid #2d2633}
#bar b{font-size:15px;letter-spacing:2px}
pre{margin:0;padding:6px 12px;flex:1;overflow:hidden;font:inherit}
.k{color:#ff7a9c}.n{color:#f2b36b}
</style></head><body>
<canvas id="c"></canvas><h1 id="t"></h1>
<div id="ed"><div id="bar"><b><span style="color:#ff5f57">●</span><span style="color:#febc2e">●</span><span style="color:#28c840">●</span></b> bloom.py — main()</div><pre id="code"></pre></div>
<script>
// ===== МЕНЯЙТЕ ЗДЕСЬ =====
const TITLE = "для тебя:";      // надпись сверху
const WORD  = "длятебя";        // из этих букв состоит роза
// ==========================
const tg = window.Telegram && Telegram.WebApp;
if (tg) { tg.ready(); tg.expand(); }

const SRC = `import math

LAYERS = [(3, .30), (5, .48), (6, .66), (7, .84), (8, 1.0)]

def petal(layer, i, u, v, bloom):
    k, length = LAYERS[layer]
    phi = 2 * math.pi * i / k + layer * 0.9
    tilt = mix(0.06, 0.30 + layer * 0.21, ease(bloom))
    width = length * math.sin(math.pi * u) ** 0.75
    return rotate(phi, along(u * length, tilt), v * width)

def shade(normal, light=(-0.45, -0.70, 0.55)):
    diffuse = max(0.0, dot(normal, light))
    return 0.10 + 0.78 * diffuse

def render(screen, t):
    bloom = ease((t - 0.7) / 4.3)
    for layer, (k, _) in enumerate(LAYERS):
        for i in range(k):
            screen.draw(petal(layer, i, u, v, bloom))

def main():
    screen = Screen(title="для тебя:")
    while screen.open:
        render(screen, screen.time % 15)
`.split("\n");

const c = document.getElementById("c"), x = c.getContext("2d");
let W, H, D;
function size(){ D = Math.min(devicePixelRatio||1, 2); W = innerWidth; H = innerHeight;
  c.width = W*D; c.height = H*D; x.setTransform(D,0,0,D,0,0); }
addEventListener("resize", size); size();

const LAYERS = [[3,.30],[5,.48],[6,.66],[7,.84],[8,1.0]];
const clamp = v => Math.max(0, Math.min(1, v));
const ease = v => { v = clamp(v); return v*v*(3-2*v); };
const drift = Array.from({length:14}, () => [Math.random(), Math.random(), Math.random()]);

function rose(t){
  const bloom = ease((t-.7)/4.3), gone = clamp((t-10.6)/2.2);
  const appear = ease(t/1.2) * (1-gone);
  if (appear <= 0) return;
  const R = Math.min(W*.42, H*.25), cx = W/2, cy = H*.42, cell = 4.2;
  const yaw = t*.22, pitch = .42, buf = new Map();
  LAYERS.forEach(([k,len], l) => {
    const tilt = .12 + (.22 + l*.24 - .12)*bloom;      // угол раскрытия
    for (let i=0;i<k;i++){
      const phi = 2*Math.PI*i/k + l*.9 + yaw;
      for (let a=0;a<=34;a++) for (let b=0;b<=40;b++){
        const u = a/34, v = b/40*2-1;
        const half = len*.62*Math.pow(Math.sin(Math.PI*Math.min(u*.66+.08,1)), .7);
        const curl = u*u*u*.35*bloom*l/4;               // отгиб края
        const r = len*u*Math.sin(tilt) + curl*len + .04;
        const h = len*u*Math.cos(tilt) - curl*len*.7 - v*v*len*.04;
        const s = v*half;
        const X = Math.cos(phi)*r - Math.sin(phi)*s*.95;
        const Z = Math.sin(phi)*r + Math.cos(phi)*s*.95;
        const sx = X, sy = Z*Math.cos(pitch) - h*Math.sin(pitch)*.6;
        const depth = h*Math.cos(pitch*.5) + Z*.35;
        const gx = Math.round(sx*R/cell), gy = Math.round(sy*R/cell), key = gx+","+gy;
        const old = buf.get(key);
        if (!old || depth > old.d){
          const edge = u>.9 || Math.abs(v)>.9;
          const light = .28 + .3*u - .14*Math.cos(phi-.8) + .06*l*u + (edge?.32:0) - .1*(u<.35);
          buf.set(key, {gx, gy, d:depth, light:clamp(light)});
        }
      }
    }
  });
  x.font = `bold ${cell*1.45}px ui-monospace,Menlo,monospace`;
  x.textAlign = "center"; x.textBaseline = "middle";
  for (const p of buf.values()){
    const n = ((p.gx + p.gy*3) % WORD.length + WORD.length) % WORD.length;
    const noise = Math.abs(Math.sin(p.gx*12.9 + p.gy*78.2));
    if (gone > noise) continue;
    const L = p.light;
    const px = cx + p.gx*cell + gone*gone*W*.4*noise;
    const py = cy + p.gy*cell + Math.sin(t*3+noise*9)*gone*18;
    x.fillStyle = `rgba(${90+165*L|0},${8+L*L*190|0},${35+L*L*170|0},${appear*.35})`;
    x.fillRect(px-cell/2, py-cell/2, cell, cell);
    x.fillStyle = `rgba(${130+125*L|0},${20+L*L*220|0},${55+L*L*195|0},${appear})`;
    x.fillText(WORD[n], px, py);
  }
}

const title = document.getElementById("t"), code = document.getElementById("code");
const esc = s => s.replace(/&/g,"&amp;").replace(/</g,"&lt;")
  .replace(/\b(def|for|in|while|import|return)\b|\b(\d+\.?\d*)\b/g,(m,k)=>`<span class="${k?'k':'n'}">${m}</span>`);
let start = performance.now(), last = -1;
document.body.onclick = () => { start = performance.now(); };   // тап — заново

function frame(now){
  const t = ((now-start)/1000) % 15;
  const g = x.createRadialGradient(W/2,H*.42,0, W/2,H*.42,H*.6);
  g.addColorStop(0,"#4a1028"); g.addColorStop(1,"#170a12");
  x.fillStyle = g; x.fillRect(0,0,W,H);
  drift.forEach(([a,b,s]) => {                                   // летящие лепестки
    x.fillStyle = `rgba(220,60,100,${.2+s*.35})`;
    x.beginPath();
    x.ellipse(a*W+Math.sin(now/900+b*9)*20, (b+now/1000*(.02+s*.03))%1*H, 2+s*4, 1+s*2, now/700+a*6, 0, 7);
    x.fill();
  });
  rose(t);
  title.textContent = TITLE.slice(0, Math.floor(t*8)+1);
  const line = Math.floor(t/15*SRC.length);
  if (line !== last){ last = line; code.innerHTML = SRC.slice(Math.max(0,line-7), line+1).map(esc).join("\n"); }
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
</script></body></html>
