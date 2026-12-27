<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>Ultimate Fighter</title>
<meta name="claude:search" content="A playable 2D arcade fighting game. Pick one of four original fighters, upload your own face or character image, and battle a computer opponent or a second player on the same phone, with touch or keyboard controls. It has health and energy bars, punch, kick, block and special moves, best-of-three rounds, and a neon fight-night arena.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bungee&family=Chakra+Petch:wght@500;700&display=swap">
<style>
/* Layout: one-screen arcade cabinet. HUD on top, arena in the middle, thumb pads below (overlaid in landscape). */
:root{
  --ink:#0d0822; --panel:#1b1140; --panel2:#2a1b5c; --line:#4b3696;
  --text:#f6f2ff; --muted:#b3a6dd;
  --gold:#ffc93c; --blue:#33c7ff; --red:#ff3d6e; --green:#4ee39a;
  --display:'Bungee',Impact,'Arial Black',sans-serif;
  --body:'Chakra Petch',system-ui,sans-serif;
  color-scheme:dark;
}
html,body{height:100%}
body{background:var(--ink);color:var(--text);font-family:var(--body);font-weight:500;overflow:hidden;-webkit-tap-highlight-color:transparent}
*{box-sizing:border-box}
[hidden]{display:none!important}
#app{position:relative;height:100%;min-height:320px;overflow:hidden;background:radial-gradient(120% 80% at 50% 0%,#3a1b72 0%,var(--ink) 60%)}
.screen{position:absolute;inset:0;display:flex;flex-direction:column}
.gutter{padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
button{font-family:var(--body);font-weight:700;color:var(--text);cursor:pointer;touch-action:manipulation;user-select:none;-webkit-user-select:none}
button:focus-visible,label:focus-within,input:focus-visible{outline:3px solid var(--gold);outline-offset:2px}

.btn{border:2px solid var(--line);background:var(--panel);border-radius:6px;padding:11px 16px;font-size:15px;min-height:46px}
.btn:active{transform:translateY(2px)}
.btn-gold{font-family:var(--display);font-weight:400;font-size:22px;color:#2a1500;background:linear-gradient(180deg,#ffe58a,#ffc93c 45%,#f08a14);border:2px solid #fff0b0;box-shadow:0 5px 0 #8a4300,0 0 28px rgba(255,190,50,.45);padding:12px 36px;min-height:56px}
.btn-gold:active{box-shadow:0 2px 0 #8a4300}

/* title */
#title-screen{align-items:center;justify-content:center;text-align:center;gap:18px}
#title-art{position:absolute;inset:0;width:100%;height:100%}
#title-screen>div{position:relative;display:flex;flex-direction:column;align-items:center;gap:18px;width:100%}
.logo{font-family:var(--display);font-weight:400;line-height:.98;margin:0;font-size:clamp(40px,13vw,84px);transform:skewX(-6deg) rotate(-2deg)}
.logo span{display:block;background:linear-gradient(180deg,#fff 0%,#ffe27a 38%,#ff9d1c 62%,#ff3d6e 100%);-webkit-background-clip:text;background-clip:text;color:transparent;filter:drop-shadow(0 4px 0 #2a0b4a) drop-shadow(0 0 18px rgba(255,61,110,.55))}
.logo span:last-child{font-size:1.18em}
.tag{margin:0;color:var(--muted);letter-spacing:.22em;font-size:12px;text-transform:uppercase}
.hint{margin:0;font-size:12px;color:var(--muted)}

/* select */
#select-screen{overflow-y:auto;-webkit-overflow-scrolling:touch;display:block}
.sel-wrap{max-width:560px;margin:0 auto;padding-block:10px 0;display:flex;flex-direction:column;gap:10px}
.sel-head{display:flex;align-items:center;justify-content:space-between;gap:8px}
.sel-head h2{font-family:var(--display);font-weight:400;font-size:17px;margin:0;color:var(--gold)}
.sel-head .btn{padding:6px 10px;min-height:38px;font-size:12px}
.versus{display:grid;grid-template-columns:minmax(0,1fr) auto minmax(0,1fr);align-items:center;gap:8px}
.vs{font-family:var(--display);font-size:20px;color:var(--gold);text-shadow:0 3px 0 #6b2b00}
.corner{border:2px solid var(--line);border-radius:8px;background:linear-gradient(180deg,#160d38,#2a1b5c);padding:0;overflow:hidden;display:block;width:100%;opacity:.7}
.corner canvas{display:block;width:100%;height:132px}
.corner b{display:block;padding:5px 4px;font-size:12px;letter-spacing:.06em;background:#120a2c}
.corner[aria-pressed="true"]{opacity:1}
.corner.you[aria-pressed="true"]{border-color:var(--blue);box-shadow:0 0 18px rgba(51,199,255,.55)}
.corner.cpu[aria-pressed="true"]{border-color:var(--red);box-shadow:0 0 18px rgba(255,61,110,.55)}
.roster{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:7px}
.pick{border:2px solid var(--line);background:var(--panel);border-radius:6px;padding:0 0 4px;font-size:11px;position:relative;overflow:hidden}
.pick canvas{display:block;width:100%;height:58px}
.pick[aria-pressed="true"]{border-color:var(--gold);background:var(--panel2);box-shadow:0 0 12px rgba(255,201,60,.5)}
.info{background:var(--panel);border-radius:8px;padding:10px 12px;display:grid;grid-template-columns:minmax(0,1fr) auto;gap:4px 14px;align-items:center}
.info strong{font-family:var(--display);font-weight:400;font-size:16px}
.info small{display:block;color:var(--muted);font-size:12px}
.stats{font-size:11px;color:var(--muted);display:grid;grid-template-columns:auto auto;gap:3px 7px;align-items:center}
.pips{display:flex;gap:2px}
.pips i{width:9px;height:7px;background:#3b2b73;transform:skewX(-18deg)}
.pips i.on{background:var(--gold)}
.upload{border:2px dashed var(--line);border-radius:8px;padding:10px;display:flex;flex-direction:column;gap:8px}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.file-btn{position:relative;flex:1 1 180px;text-align:center;display:flex;align-items:center;justify-content:center;background:linear-gradient(180deg,#5b3fc4,#3a2590);border-color:#8d72ff;overflow:hidden}
.file-btn input{position:absolute;inset:0;width:100%;height:100%;opacity:0;cursor:pointer;font-size:100px}
.seg{display:flex;border:2px solid var(--line);border-radius:6px;overflow:hidden;flex:1}
.seg button{flex:1;border:0;background:var(--panel);padding:9px 6px;font-size:13px;min-height:40px}
.seg button[aria-pressed="true"]{background:var(--gold);color:#2a1500}
.crop-row{display:flex;gap:12px;align-items:center}
#crop{width:96px;height:96px;border-radius:50%;border:3px solid var(--gold);touch-action:none;cursor:move;flex:none;background:#000}
.crop-row div{flex:1;min-width:0;font-size:12px;color:var(--muted)}
input[type=range]{width:100%;accent-color:var(--gold);height:32px}
.msg{margin:0;font-size:12px;color:var(--muted)}
.msg.err{color:#ff9ab0}
.fight-bar{position:sticky;bottom:0;display:flex;justify-content:center;padding:10px 0 14px;background:linear-gradient(180deg,rgba(13,8,34,0),var(--ink) 35%)}
.fight-bar .btn-gold{width:100%}

/* fight */
#fight-screen{touch-action:none;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none}
#hud{display:grid;grid-template-columns:minmax(0,1fr) 62px minmax(0,1fr);gap:8px;padding-block:6px 5px;background:linear-gradient(180deg,#05020f,#140b32);border-bottom:2px solid var(--line)}
.side .name{display:flex;justify-content:space-between;gap:4px;font-size:11px;letter-spacing:.04em;white-space:nowrap;overflow:hidden}
.side.p2 .name{flex-direction:row-reverse}
.bar{position:relative;height:15px;background:#2b0c24;border:2px solid #fff3;transform:skewX(-14deg);overflow:hidden;margin-top:2px}
.bar i{position:absolute;top:0;bottom:0;left:0;width:100%}
.p2 .bar i{left:auto;right:0}
.bar .ghost{background:#fff;transition:width .5s ease .25s}
.bar .hp{background:linear-gradient(180deg,#9ff7ff,#33c7ff 50%,#146bd1)}
.p2 .bar .hp{background:linear-gradient(180deg,#ffb1c4,#ff3d6e 50%,#b0103f)}
.bar.en{height:8px;border-width:1px;margin-top:3px}
.bar .nrg{background:linear-gradient(90deg,#b47cff,#ffc93c);width:0}
.bar.en.full .nrg{animation:pulse .5s infinite alternate}
@keyframes pulse{to{filter:brightness(1.8)}}
.rounds{display:flex;gap:4px;margin-top:4px}
.p2 .rounds{justify-content:flex-end}
.rounds i{width:9px;height:9px;border-radius:50%;border:2px solid var(--gold)}
.rounds i.on{background:var(--gold);box-shadow:0 0 8px var(--gold)}
.mid{text-align:center;display:flex;flex-direction:column;align-items:center;gap:3px}
#timer{font-family:var(--display);font-size:24px;line-height:1;color:var(--gold);font-variant-numeric:tabular-nums}
#pause-btn{border:1px solid var(--line);background:var(--panel);border-radius:4px;width:54px;height:30px;padding:0;font-size:11px}
#stage{position:relative;flex:1;min-height:0;overflow:hidden}
#arena{position:absolute;inset:0;width:100%;height:100%;display:block}
#banner{position:absolute;left:0;right:0;top:28%;text-align:center;font-family:var(--display);font-size:clamp(36px,13vw,76px);pointer-events:none;color:#fff;text-shadow:0 5px 0 #7a1348,0 0 26px var(--red);opacity:0}
#banner.show{animation:banner 1s cubic-bezier(.2,1.4,.4,1) forwards}
#banner.hold{animation:banner-in .35s cubic-bezier(.2,1.4,.4,1) forwards}
@keyframes banner{0%{opacity:0;transform:scale(2.2)}18%{opacity:1;transform:scale(1)}80%{opacity:1}100%{opacity:0;transform:scale(.92)}}
@keyframes banner-in{0%{opacity:0;transform:scale(2.2)}100%{opacity:1;transform:scale(1)}}
#controls{display:flex;justify-content:space-between;align-items:flex-end;gap:8px;padding-block:8px 10px;background:linear-gradient(180deg,#170d3a,#08041a);border-top:2px solid var(--line)}
.move{display:flex;flex-direction:column;align-items:center;gap:8px}
.dpad{display:flex;gap:8px;touch-action:none}
.pad{width:64px;height:64px;border-radius:14px;border:2px solid #7d66d9;background:radial-gradient(circle at 50% 30%,#4a35a0,#22155a);box-shadow:0 4px 0 #0c0628;display:flex;align-items:center;justify-content:center;padding:0;touch-action:none}
.pad svg{width:28px;height:28px;fill:var(--text);pointer-events:none}
.jump{width:136px;height:48px}
.acts{display:grid;grid-template-columns:repeat(2,72px);gap:9px}
.act{--c:#888;--cd:0;width:72px;height:64px;border-radius:50% / 46%;position:relative;border:3px solid var(--c);background:radial-gradient(circle at 50% 28%,color-mix(in srgb,var(--c) 75%,#fff),var(--c) 45%,#160b35 115%);box-shadow:0 4px 0 #0c0628;font-size:12px;letter-spacing:.03em;text-shadow:0 1px 3px #000,0 0 6px #000;padding:0;touch-action:none;overflow:hidden}
.act::after{content:"";position:absolute;inset:0;border-radius:inherit;background:conic-gradient(rgba(5,2,18,.82) calc(var(--cd)*360deg),transparent 0);pointer-events:none}
.act span{position:relative;z-index:1;display:block}
.act small{display:block;font-size:9px;opacity:.9}
.down{transform:translateY(3px);box-shadow:0 1px 0 #0c0628;filter:brightness(1.45)}
.a-punch{--c:#1e9fe0}
.a-kick{--c:#e8761c}
.a-block{--c:#2fae6f}
.a-special{--c:#8b52e8}
.a-special.ready{--c:#f2b21a;animation:ready .6s infinite alternate}
@keyframes ready{to{box-shadow:0 4px 0 #0c0628,0 0 20px 5px rgba(255,201,60,.85)}}
.overlay{position:absolute;inset:0;background:rgba(8,4,24,.88);display:flex;flex-direction:column;align-items:center;justify-content:safe center;gap:10px;z-index:5;overflow:auto;padding:16px}
.overlay h3{font-family:var(--display);font-weight:400;margin:0;font-size:28px;color:var(--gold)}
.overlay .btn{width:min(260px,100%)}
.overlay p{margin:0;font-size:12px;color:var(--muted);text-align:center}

@media (orientation:landscape) and (max-height:560px){
  #controls{position:absolute;left:0;right:0;bottom:0;background:none;border:0;pointer-events:none;padding-block:0 8px}
  #controls>*{pointer-events:auto;opacity:.82}
  .pad{width:56px;height:56px}
  .jump{width:120px;height:44px}
  .acts{grid-template-columns:repeat(2,64px);gap:7px}
  .act{width:64px;height:56px;font-size:11px}
  .corner canvas{height:110px}
}

/* two players: a control column on each side of the arena */
#controls2{display:none}
#fight-screen.duo{display:grid;grid-template-columns:auto minmax(0,1fr) auto;grid-template-rows:auto minmax(0,1fr);grid-template-areas:"hud hud hud" "c1 stage c2"}
.duo #hud{grid-area:hud}
.duo #stage{grid-area:stage}
#fight-screen.duo #controls,#fight-screen.duo #controls2{position:static;display:flex;flex-direction:column-reverse;justify-content:flex-start;align-items:center;gap:8px;padding-block:6px;background:#100a30;border:0;pointer-events:auto}
#fight-screen.duo #controls{grid-area:c1;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:6px}
#fight-screen.duo #controls2{grid-area:c2;padding-left:6px;padding-right:max(16px,env(safe-area-inset-right,0px))}
#fight-screen.duo #controls>*,#fight-screen.duo #controls2>*{opacity:1;pointer-events:auto}
#fight-screen.duo #controls::after,#fight-screen.duo #controls2::after{content:"P1";font-family:var(--display);font-size:14px;line-height:1;color:var(--blue);margin-bottom:auto}
#fight-screen.duo #controls2::after{content:"P2";color:var(--red)}
#fight-screen.duo .move{gap:6px}
#fight-screen.duo .dpad{gap:6px}
#fight-screen.duo .pad{width:var(--b);height:calc(var(--b) - 8px)}
#fight-screen.duo .jump{width:calc(var(--b) * 2 + 6px);height:calc(var(--b) - 18px)}
#fight-screen.duo .acts{grid-template-columns:repeat(2,var(--b));gap:6px}
#fight-screen.duo .act{width:var(--b);height:calc(var(--b) - 8px);font-size:10px;letter-spacing:0}

/* result */
#result-screen{overflow-y:auto;display:block;text-align:center}
.res{min-height:100%;max-width:460px;margin:0 auto;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;padding-block:14px}
#res-title{font-family:var(--display);font-weight:400;font-size:clamp(44px,15vw,72px);margin:0;line-height:1;color:var(--gold);text-shadow:0 5px 0 #7a3b00,0 0 30px rgba(255,201,60,.7)}
#result-screen.lost #res-title{color:var(--red);text-shadow:0 5px 0 #5a0620,0 0 30px rgba(255,61,110,.7)}
#res-sub{margin:0;color:var(--muted)}
#res-art{width:100%;max-width:300px;height:min(230px,34vh)}
.res-stats{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:6px;width:100%}
.res-stats div{background:var(--panel);border-radius:6px;padding:7px 2px;font-size:10px;color:var(--muted)}
.res-stats b{display:block;font-family:var(--display);font-weight:400;font-size:19px;color:var(--text);font-variant-numeric:tabular-nums}
.res .row{width:100%;justify-content:center}
.res .row .btn{flex:1}
@media (prefers-reduced-motion:reduce){#banner.show,#banner.hold{animation-duration:.01s;opacity:1}.a-special.ready,.bar.en.full .nrg{animation:none}}
</style>

<div id="app">

  <section id="title-screen" class="screen gutter">
    <canvas id="title-art" aria-hidden="true"></canvas>
    <div>
      <p class="tag">Fight night arena</p>
      <h1 class="logo"><span>ULTIMATE</span><span>FIGHTER</span></h1>
      <button type="button" class="btn-gold btn" id="start-btn">START GAME</button>
      <p class="hint">Best of 3 rounds &middot; 1 or 2 players</p>
    </div>
  </section>

  <section id="select-screen" class="screen gutter" hidden>
    <div class="sel-wrap">
      <div class="sel-head">
        <button type="button" class="btn" id="back-btn">BACK</button>
        <h2>CHOOSE FIGHTERS</h2>
        <button type="button" class="btn mute-btn">SOUND ON</button>
      </div>
      <div class="row">
        <div class="seg" id="play-seg" aria-label="Game mode">
          <button type="button" data-play="1p">1 PLAYER</button>
          <button type="button" data-play="2p">2 PLAYERS</button>
        </div>
      </div>
      <div class="versus">
        <button type="button" class="corner you" id="corner-p" aria-pressed="true"><canvas></canvas><b></b></button>
        <div class="vs">VS</div>
        <button type="button" class="corner cpu" id="corner-c" aria-pressed="false"><canvas></canvas><b></b></button>
      </div>
      <p class="msg" id="edit-msg"></p>
      <div class="roster" id="roster"></div>
      <div class="info">
        <div><strong id="i-name"></strong><small id="i-title"></small><small id="i-special"></small></div>
        <div class="stats">
          <span>Power</span><span class="pips" id="s0"></span>
          <span>Speed</span><span class="pips" id="s1"></span>
          <span>Health</span><span class="pips" id="s2"></span>
        </div>
      </div>
      <div class="upload">
        <div class="row">
          <label class="btn file-btn"><span id="file-label">UPLOAD YOUR IMAGE</span><input type="file" id="file" accept="image/*"></label>
          <button type="button" class="btn" id="remove-img" hidden>REMOVE</button>
        </div>
        <p class="msg" id="up-msg">Use a face photo, or a full-body character with a transparent background. The image stays on your device.</p>
        <div id="img-tools" hidden>
          <div class="row">
            <div class="seg" id="mode-seg">
              <button type="button" data-mode="face">FACE ON FIGHTER</button>
              <button type="button" data-mode="body">FULL BODY</button>
            </div>
          </div>
          <div class="crop-row" id="face-tools">
            <canvas id="crop" width="192" height="192" aria-label="Drag to position the face"></canvas>
            <div>Drag the circle to move the face. Slide to zoom.<input type="range" id="zoom" min="1" max="4" step="0.05" value="1" aria-label="Zoom"></div>
          </div>
          <div class="row" id="body-tools">
            <button type="button" class="btn" id="flip-btn">FLIP DIRECTION</button>
            <span class="msg">Your character should look toward the opponent.</span>
          </div>
        </div>
      </div>
      <div class="row" id="diff-row">
        <div class="seg" id="diff-seg" aria-label="Difficulty">
          <button type="button" data-diff="easy">EASY</button>
          <button type="button" data-diff="normal">NORMAL</button>
          <button type="button" data-diff="hard">HARD</button>
        </div>
      </div>
      <div class="fight-bar"><button type="button" class="btn btn-gold" id="fight-btn">FIGHT!</button></div>
    </div>
  </section>

  <section id="fight-screen" class="screen" hidden>
    <header id="hud" class="gutter">
      <div class="side p1">
        <div class="name"><b id="n1"></b><span id="h1"></span></div>
        <div class="bar"><i class="ghost" id="g1"></i><i class="hp" id="hp1"></i></div>
        <div class="bar en" id="eb1"><i class="nrg" id="en1"></i></div>
        <div class="rounds" id="r1"><i></i><i></i></div>
      </div>
      <div class="mid"><div id="timer">60</div><button type="button" id="pause-btn">PAUSE</button></div>
      <div class="side p2">
        <div class="name"><b id="n2"></b><span id="h2"></span></div>
        <div class="bar"><i class="ghost" id="g2"></i><i class="hp" id="hp2"></i></div>
        <div class="bar en" id="eb2"><i class="nrg" id="en2"></i></div>
        <div class="rounds" id="r2"><i></i><i></i></div>
      </div>
    </header>
    <div id="stage">
      <canvas id="arena"></canvas>
      <div id="banner" aria-live="polite"></div>
    </div>
    <div id="controls" class="gutter">
      <div class="move">
        <button type="button" class="pad jump" id="jump" aria-label="Jump"><svg viewBox="0 0 24 24"><path d="M12 5 21 17H3z"/></svg></button>
        <div id="dpad" class="dpad">
          <button type="button" class="pad left" id="left" aria-label="Move left"><svg viewBox="0 0 24 24"><path d="M5 12 17 3v18z"/></svg></button>
          <button type="button" class="pad right" id="right" aria-label="Move right"><svg viewBox="0 0 24 24"><path d="M19 12 7 21V3z"/></svg></button>
        </div>
      </div>
      <div class="acts">
        <button type="button" class="act a-special" id="b-special"><span>SPECIAL<small id="sp-pct">0%</small></span></button>
        <button type="button" class