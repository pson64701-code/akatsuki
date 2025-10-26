<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1" />
<title>AKATSUKI OB51</title>
<link rel="manifest" href="manifest.webmanifest">
<meta name="theme-color" content="#00ff88">
<style>
  :root{
    --bg:#030a07; --panel1:rgba(10,24,18,.58); --panel2:rgba(6,18,13,.54);
    --line:#1a3a2d; --line2:#2a6a4f; --txt:#eafff6; --mut:#bfe7d5;
    --brand:#00ff88; --brand2:#00d06a; --warn:#ffd24d; --err:#ff6b6b;
    --r:18px; --blur:18px; --sh:0 20px 60px rgba(0,0,0,.55);
  }
  *{box-sizing:border-box} html,body{height:100%}
  body{
    margin:0;color:var(--txt);
    font:500 15px/1.55 ui-sans-serif,system-ui,-apple-system,Segoe UI,Roboto,Inter,Arial;
    background:
      radial-gradient(1200px 620px at 70% 10%, rgba(0,255,136,.18), transparent 60%),
      radial-gradient(880px 520px at 12% 90%, rgba(0,210,120,.14), transparent 60%),
      var(--bg);
  }
  #bgCanvas{position:fixed;inset:0;z-index:-1}
  .wrap{max-width:640px;margin:0 auto;padding:22px 14px 80px}

  /* ===== Top ===== */
  .top{display:flex;gap:12px;align-items:center;margin-bottom:12px}
  .ava{
    width:64px;height:64px;border-radius:16px;overflow:hidden;
    background:#0c221a;border:2px solid var(--brand);
    box-shadow:0 0 20px rgba(0,255,136,.35), 0 10px 30px rgba(0,0,0,.5);
    position:relative;
  }
  .ava img{width:100%;height:100%;object-fit:cover;filter:blur(8px) saturate(1.02);transition:filter .35s ease}
  .ava img.loaded{filter:none}
  .title{
    display:flex;flex-direction:column;gap:6px;min-width:0
  }
  .brandLine{
    display:flex;align-items:center;gap:10px;min-width:0;
    font-weight:1000;letter-spacing:.8px;font-size:20px;line-height:1;
    background:linear-gradient(90deg,#fff,#d4ffef 35%,#9fffd3 70%,#b4ffe3);
    -webkit-background-clip:text;background-clip:text;color:transparent;
    text-shadow:0 0 0 rgba(0,0,0,0);
    white-space:nowrap;overflow:hidden;text-overflow:ellipsis;
  }
  .subLine{
    font-size:12.5px;color:#c6f6e6;opacity:.9;letter-spacing:.3px
  }
  .badge{padding:6px 10px;border-radius:999px;border:1px solid var(--line2);font-weight:900}
  .tier-1{background:linear-gradient(90deg,#6a5,#494,#383);color:#112}
  .tier-2{background:linear-gradient(90deg,#7fd8a5,#59c58e);color:#04150e}
  .tier-3{background:linear-gradient(90deg,#00ff88,#00d06a);color:#00160c}

  /* Status pill (không hiện thời gian) */
  .status{
    margin-left:auto;display:inline-flex;align-items:center;gap:10px;padding:10px 12px;border-radius:999px;font-weight:900;
    border:1px solid var(--line2);background:linear-gradient(180deg, rgba(10,28,21,.7), rgba(6,18,13,.7));
    box-shadow:var(--sh);backdrop-filter:blur(var(--blur))
  }
  .led{width:9px;height:9px;border-radius:50%;background:var(--brand);box-shadow:0 0 14px rgba(0,255,136,.9)}
.note{margin-top:6px;padding:6px 10px;border-radius:10px;border:1px solid var(--line);background:rgba(9,26,19,.6);display:inline-block;color:#cfffef;font-size:12px}

  /* Alert (gần hết hạn, không số) */
  .alert{margin:10px 0 0;padding:10px;border-radius:12px;border:1px solid #c58a00;background:rgba(255,210,77,.12);color:#fff6cc;display:none}

  /* Panels */
  .panel{margin-top:12px;border-radius:var(--r);
    border:1px solid var(--line);background:linear-gradient(180deg,var(--panel1),var(--panel2));
    padding:12px;box-shadow:var(--sh);backdrop-filter:blur(var(--blur))}
  .cap{display:flex;gap:10px;align-items:center;margin:2px 2px 10px;font-weight:900}
  .cap .dot{width:7px;height:7px;border-radius:50%;background:var(--brand);box-shadow:0 0 12px rgba(0,255,136,.6)}
  .cap .mut{margin-left:auto;color:var(--mut);font-size:12px}

  .item{display:flex;gap:12px;align-items:center;padding:12px;border-radius:12px}
  .item+.item{border-top:1px dashed #214637}
  .icon{width:36px;height:36px;border-radius:12px;border:1px solid #1e5d46;display:grid;place-items:center;background:#0c241b}
  .text .h{font-weight:900}.text .s{font-size:12px;color:var(--mut)}

  .sw{margin-left:auto;position:relative;width:56px;height:30px;border-radius:30px;border:1px solid #214f3d;background:#0f221a;cursor:pointer}
  .sw::after{content:"";position:absolute;top:3px;left:3px;width:24px;height:24px;background:#dcffee;border-radius:50%;box-shadow:0 3px 8px rgba(0,0,0,.35);transition:left .28s cubic-bezier(.2,.9,.25,1.4)}
  .sw.on{background:#11a864;box-shadow:0 0 16px rgba(0,255,136,.35)}
  .sw.on::after{left:29px}

  .pill{margin-left:auto;padding:8px 12px;border-radius:12px;border:1px solid #1b6f52;background:#09271d;color:#caffee;font-weight:900}

  .row{display:flex;gap:10px;margin-top:14px}
  .btn,.btn2{position:relative;overflow:hidden;cursor:pointer;border-radius:14px;border:1px solid var(--line2);font-weight:1000}
  .btn{flex:1;padding:16px;background:linear-gradient(135deg, rgba(0,255,136,.18), rgba(0,210,120,.14));box-shadow:var(--sh)}
  .btn2{padding:12px 14px;background:linear-gradient(180deg,#0a1a14,#071610);color:#fff;text-align:center}

  /* Toast */
  #toast{position:fixed;left:50%;top:12px;transform:translate(-50%,-140%);background:#08130f;border:1px solid var(--line2);color:#eafff6;border-radius:14px;padding:12px 14px;min-width:260px;z-index:50;transition:transform .28s cubic-bezier(.2,.9,.25,1.4)}
  #toast .m{font-size:12px;color:var(--mut)}

  /* Tilt */
  .tilt{transform-style:preserve-3d;transition:transform .25s ease}
  @media (hover:hover){ .tilt:hover{transform:perspective(900px) rotateX(.8deg) rotateY(-.8deg)} }
</style>
</head>
<body>
<canvas id="bgCanvas"></canvas>
<div id="toast"><b id="toastTitle">Thông báo</b><div id="toastMsg" class="m"></div></div>

<main class="wrap">
  <!-- TOP -->
  <section class="top tilt">
    <div class="ava">
      <img id="ava" alt="Avatar UCHIHA">
    </div>

    <div class="title">
<div class="brandLine">
        <span id="brandName">AKATSUKI PHUCPHAN LỎ CẶC</span>
        <span id="vipBadge" class="badge tier-3" title="Cấp VIP">ULTRA</span>
      </div>
      <div class="subLine" id="brandTag">Như Lồn</div> • An toàn • Ổn định</div>
    </div>

    <!-- Trạng thái ngắn gọn, không hiển thị thời gian -->
    <div class="status" id="statusPill" title="Trạng thái key">
      <span class="led" id="led"></span>
      <span id="statusText">🇻🇳</span>
    </div>
  </section>

  <div id="note" class="note" hidden></div>
  <div id="alert" class="alert"></div>

  <!-- PANEL 1 -->
  <section class="panel tilt">
    <div class="cap"><span class="dot"></span>Optimizer <span class="mut" id="audioState">Âm thanh: ON</span></div>

    <div class="item">
      <div class="icon">IG</div>
      <div class="text"><div class="h">Optimizer</div><div class="s">Bật tối ưu hoá hệ thống</div></div>
      <button class="sw" data-key="opt-optimizer" role="switch" aria-checked="false"></button>
    </div>

    <div class="item">
      <div class="icon">⚡</div>
      <div class="text"><div class="h">Sensitivity Boost</div><div class="s">Tăng độ nhạy mượt</div></div>
      <button class="sw" data-key="opt-sens" role="switch" aria-checked="false"></button>
    </div>

    <div class="item">
      <div class="icon">TS</div>
      <div class="text"><div class="h">Touch Screen</div><div class="s">Cải thiện cảm ứng</div></div>
      <button class="sw" data-key="opt-touch" role="switch" aria-checked="false"></button>
    </div>

    <div class="item">
      <div class="icon">🔊</div>
      <div class="text"><div class="h">UI Sounds</div><div class="s">Tắt/bật âm thanh </div></div>
      <button class="sw" data-key="sound" role="switch" aria-checked="true" id="soundSw"></button>
    </div>
  </section>

  <!-- PANEL 2 -->
  <section class="panel tilt">
    <div class="cap"><span class="dot"></span>Combat Macros</div>
    <div class="item">
      <div class="icon">AL</div>
      <div class="text"><div class="h">AimLock</div><div class="s">Auto-aim assist</div></div>
      <button class="sw" data-key="cm-aimlock" role="switch" aria-checked="false"></button>
    </div>
    <div class="item">
      <div class="icon">RC</div>
      <div class="text"><div class="h">Smooth view sys</div><div class="s">Range smooth view</div></div>
      <button class="sw" data-key="cm-smooth" role="switch" aria-checked="false"></button>
    </div>
    <div class="item">
      <div class="icon">QS</div>
      <div class="text"><div class="h">Head Scope</div><div class="s">Faster scope head</div></div>
      <button class="sw" data-key="cm-head" role="switch" aria-checked="false"></button>
    </div>
  </section>

  <!-- PANEL 3 -->
  <section class="panel tilt">
    <div class="item">
      <div class="icon">DPI</div>
<div class="text"><div class="h">DPI START</div><div class="s">Standard sensitivity</div></div>
      <button class="pill" id="dpiPill" aria-pressed="true">ON</button>
    </div>
  </section>

  <div class="row">
    <button class="btn" onclick="location.href='cpu.html'">CPU — Ultra Boost</button>
    <!-- Gia hạn → mở Zalo trực tiếp -->
    <a class="btn2" id="btnRenew" href="https://iosclub.rf.gd" target="_blank" rel="noopener">Admin</a>
  </div>
  <div class="row">
    <button class="btn2" onclick="logout()">Đăng xuất</button>
    <button class="btn2" onclick="resetMenu()">Reset</button>
  </div>
</main>

<script>
/* ===== Guard + Hard lock (không hiển thị thời gian) ===== */
(function(){
  const token = sessionStorage.getItem('auth_token'); 
  const expMs = +(localStorage.getItem('uchiha_key_expires')||0);
  if(!token){
    location.href = 'index.html';
    return;
  }
  if(expMs && Date.now() > expMs){
    sessionStorage.removeItem('auth_token');      
    localStorage.removeItem('uchiha_key_expires');
    localStorage.removeItem('uchiha_key_note');
    location.href = 'index.html';
  }
})();


/* ===== BG Particles (Neo-Green) ===== */
(function(){
  const c=document.getElementById('bgCanvas'),x=c.getContext('2d');
  let W,H,p=[]; function rs(){W=c.width=innerWidth;H=c.height=innerHeight;if(!p.length){const n
# akatsuki
