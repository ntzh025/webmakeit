!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Web Make It</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Geologica:wght@500;700&family=Onest:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap">
<style>
body{margin:0;background:#06080C}
a{color:inherit}
a:focus-visible,button:focus-visible{outline:2px solid #52F2B0;outline-offset:3px}
.site{--intro:4.6s;--mint:#52F2B0;--coral:#FF7A59;--gold:#FFC857;--sky:#6BB6FF;--violet:#A78BFA;position:relative;background:#06080C;color:#EAF0F7;font-family:'Onest',system-ui,sans-serif;line-height:1.55}
.site.sk{--intro:0s}
.z{position:relative;z-index:1}
.wrap{max-width:1120px;margin:0 auto;padding:0 24px;box-sizing:border-box}
@keyframes rise{from{opacity:0;transform:translateY(30px)}to{opacity:1;transform:none}}
@keyframes drift{0%,100%{transform:translate(0,0) scale(1)}50%{transform:translate(-40px,30px) scale(1.12)}}
@keyframes floaty{0%,100%{transform:translateY(0)}50%{transform:translateY(-14px)}}
@keyframes marq{to{transform:translateX(-50%)}}
@keyframes sweep{0%{left:-60%}35%,100%{left:130%}}
@keyframes typing{from{width:0}to{width:20ch}}
@keyframes caret{50%{border-color:transparent}}
@keyframes ring{0%{box-shadow:0 0 0 0 rgba(255,255,255,.35)}70%,100%{box-shadow:0 0 0 14px rgba(255,255,255,0)}}
@keyframes gridmove{to{background-position:56px 56px}}
@keyframes halo{0%,100%{opacity:.5;transform:scale(1)}50%{opacity:.9;transform:scale(1.06)}}
.hero-in{animation:rise .9s cubic-bezier(.2,.7,.2,1) backwards;animation-delay:calc(var(--intro) + var(--d,0s))}
.ln{animation:rise .6s ease backwards;animation-delay:calc(var(--intro) + 1s + var(--i,0) * .18s)}
.aurora{position:absolute;inset:0;overflow:hidden;pointer-events:none;z-index:0}
.orb{position:absolute;border-radius:50%;filter:blur(90px);opacity:.5;animation:drift 18s ease-in-out infinite}
.grid{position:absolute;left:0;right:0;top:0;height:900px;background-image:linear-gradient(rgba(255,255,255,.05) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.05) 1px,transparent 1px);background-size:56px 56px;-webkit-mask-image:linear-gradient(#000,transparent 85%);mask-image:linear-gradient(#000,transparent 85%);animation:gridmove 9s linear infinite}
.glass{background:linear-gradient(145deg,rgba(255,255,255,.09),rgba(255,255,255,.03));border:1px solid rgba(255,255,255,.12);-webkit-backdrop-filter:blur(20px) saturate(150%);backdrop-filter:blur(20px) saturate(150%);box-shadow:0 20px 50px -24px rgba(0,0,0,.7),inset 0 1px 0 rgba(255,255,255,.1);border-radius:20px;box-sizing:border-box}
.hov{position:relative;overflow:hidden;transition:transform .35s cubic-bezier(.2,.7,.2,1),border-color .35s,box-shadow .35s}
.hov::before{content:"";position:absolute;inset:0;background:radial-gradient(420px circle at 50% -10%,var(--c,#52F2B0),transparent 60%);opacity:0;transition:opacity .4s;pointer-events:none}
.hov:hover{transform:translateY(-8px);border-color:rgba(255,255,255,.3);box-shadow:0 30px 60px -26px rgba(0,0,0,.9),inset 0 1px 0 rgba(255,255,255,.16)}
.hov:hover::before{opacity:.2}
.mark{background:linear-gradient(transparent 58%,rgba(82,242,176,.4) 58%) no-repeat;background-size:100% 100%;padding:0 .12em;margin:0 -.12em;-webkit-box-decoration-break:clone;box-decoration-break:clone;animation:markin 1s cubic-bezier(.6,0,.2,1) backwards;animation-delay:calc(var(--intro) + 1s)}
@keyframes markin{from{background-size:0 100%}}
.float{animation:floaty 6s ease-in-out infinite}
.float.b{animation-duration:7.5s;animation-delay:-2s}
.eyebrow{display:inline-flex;align-items:center;gap:10px;font:500 12px 'JetBrains Mono',monospace;letter-spacing:.12em;text-transform:uppercase;color:#9FB0C3}
.eyebrow::before{content:"";width:28px;height:1px;background:linear-gradient(90deg,#52F2B0,transparent)}
.sh{margin:0;font-family:'Geologica','Onest',sans-serif;font-weight:500;font-size:clamp(24px,3.4vw,36px);line-height:1.2;text-wrap:balance}
.cta{position:relative;overflow:hidden;display:inline-flex;align-items:center;min-height:52px;padding:0 30px;border-radius:14px;background:linear-gradient(135deg,#52F2B0,#6BB6FF);color:#06110C;text-decoration:none;font-weight:600;font-size:16px;transition:transform .25s,box-shadow .25s}
.cta::after{content:"";position:absolute;top:0;left:-60%;width:40%;height:100%;background:linear-gradient(100deg,transparent,rgba(255,255,255,.6),transparent);transform:skewX(-20deg);animation:sweep 3.6s ease-in-out infinite;animation-delay:calc(var(--intro) + 1.5s)}
.cta:hover{transform:translateY(-3px);box-shadow:0 14px 30px -10px rgba(82,242,176,.6)}
.ghost{display:inline-flex;align-items:center;min-height:52px;padding:0 28px;border-radius:14px;border:1px solid rgba(255,255,255,.22);color:#EAF0F7;text-decoration:none;font-weight:500;font-size:16px;transition:background .25s,transform .25s}
.ghost:hover{background:rgba(255,255,255,.08);transform:translateY(-3px)}
.lang{min-width:44px;min-height:44px;border:0;border-radius:12px;background:transparent;color:#B7C4D4;font:500 13px 'JetBrains Mono',monospace;letter-spacing:.06em;cursor:pointer;transition:background .25s,color .25s}
.lang.on{background:rgba(255,255,255,.14);color:#fff}
.ic{display:flex;align-items:center;justify-content:center;width:54px;height:54px;border-radius:16px}
.ic-m{background:rgba(82,242,176,.14);color:#52F2B0;border:1px solid rgba(82,242,176,.35)}
.ic-c{background:rgba(255,122,89,.14);color:#FF7A59;border:1px solid rgba(255,122,89,.35)}
.ic-s{background:rgba(107,182,255,.14);color:#6BB6FF;border:1px solid rgba(107,182,255,.35)}
.num{display:flex;align-items:center;justify-content:center;width:46px;height:46px;border-radius:50%;font:700 16px 'Geologica','Onest',sans-serif;color:#06080C;animation:ring 2.6s ease-out infinite}
.n-m{background:#52F2B0}.n-g{background:#FFC857;animation-delay:.6s}.n-c{background:#FF7A59;animation-delay:1.2s}.n-s{background:#6BB6FF;animation-delay:1.8s}
.marq{display:flex;width:max-content;animation:marq 32s linear infinite}
.marq span{display:inline-flex;align-items:center;gap:28px;padding-right:28px;font:500 14px 'JetBrains Mono',monospace;letter-spacing:.08em;text-transform:uppercase;color:#C3D0DE;white-space:nowrap}
.marq span::after{content:"";width:7px;height:7px;border-radius:50%;background:#52F2B0}
.typed{display:inline-block;overflow:hidden;white-space:nowrap;vertical-align:bottom;width:20ch;border-right:2px solid #52F2B0;animation:typing 2.2s steps(20) backwards,caret .8s step-end infinite;animation-delay:calc(var(--intro) + 2.4s),calc(var(--intro) + 2.4s)}
.tg-plane{transition:transform .35s cubic-bezier(.2,.7,.2,1)}
.tg:hover .tg-plane{transform:translate(6px,-6px) rotate(8deg)}
.reveal{}
@supports (animation-timeline:view()){
.reveal{animation:rise 1s linear backwards;animation-timeline:view();animation-range:entry 0% entry 45%}
.reveal.r2{animation-range:entry 8% entry 55%}
.reveal.r3{animation-range:entry 16% entry 65%}
}
.intro{position:fixed;inset:0;z-index:100;display:flex;align-items:center;justify-content:center;overflow:hidden;background:radial-gradient(ellipse at 50% 45%,#121A24 0%,#05070A 72%);animation:introOut 5.6s ease forwards}
@keyframes introOut{0%,80%{opacity:1;visibility:visible}100%{opacity:0;visibility:hidden}}
.zoom{position:relative;flex:none;font-size:min(10px,1.45vw);width:56em;height:44em;transform-origin:28em 15.5em;animation:zoomIn 1.7s cubic-bezier(.7,0,.25,1) 3.5s forwards}
@keyframes zoomIn{to{transform:scale(8)}}
.glow{position:absolute;left:8%;right:8%;top:-4em;height:34em;border-radius:50%;background:radial-gradient(ellipse at 50% 50%,rgba(82,242,176,.3),rgba(107,182,255,.12) 55%,transparent 72%);filter:blur(2em);animation:sceneIn 1.2s ease 2s backwards}
.scene{position:absolute;inset:0;perspective:90em;perspective-origin:50% -30%;animation:sceneIn 1s ease backwards}
@keyframes sceneIn{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:none}}
.mac3d{position:absolute;left:0;bottom:0;width:56em;height:1em;transform-style:preserve-3d}
.deck3d{position:absolute;left:0;bottom:0;width:56em;height:35em;transform-origin:50% 100%;transform:rotateX(90deg);border-radius:.8em .8em 2.2em 2.2em;background:linear-gradient(#D9DDE3,#AAB0B9 60%,#8D939C);box-shadow:0 0 0 .1em #5A606A}
.keys{position:absolute;left:5%;right:5%;top:9%;height:52%;border-radius:.8em;background-color:#2D333C;background-image:linear-gradient(90deg,#14171C .3em,transparent .3em),linear-gradient(#14171C .3em,transparent .3em);background-size:3.4em 3.4em;box-shadow:inset 0 0 0 .5em #14171C}
.pad{position:absolute;left:34%;right:34%;bottom:7%;height:24%;border-radius:.8em;border:.1em solid #8F959E;background:linear-gradient(#CFD4DA,#B5BBC4)}
.hinge{position:absolute;left:0;bottom:0;width:56em;height:0;transform:translate3d(0,-.3em,-35em);transform-style:preserve-3d}
.lid{position:absolute;left:0;bottom:0;width:56em;height:35em;transform-origin:50% 100%;transform-style:preserve-3d;transform:rotateX(6deg);animation:lidOpen 1.9s cubic-bezier(.3,.7,.2,1) .8s backwards}
@keyframes lidOpen{from{transform:rotateX(-90deg)}to{transform:rotateX(6deg)}}
.face{position:absolute;inset:0;box-sizing:border-box;border-radius:1.6em 1.6em .4em .4em;backface-visibility:hidden;-webkit-backface-visibility:hidden}
.face.front{background:#090B0F;border:.35em solid #2B2F36}
.face.back{transform:rotateY(180deg);background:linear-gradient(#CFD4DA,#9AA1AB);display:flex;align-items:center;justify-content:center}
.ring3{width:3.4em;height:3.4em;border-radius:50%;border:.4em solid rgba(6,8,12,.5)}
.screen{position:absolute;inset:1.3em;border-radius:.6em;overflow:hidden;background:radial-gradient(circle at 22% 30%,#52F2B0 0%,transparent 45%),radial-gradient(circle at 78% 72%,#6BB6FF 0%,transparent 50%),radial-gradient(circle at 72% 18%,#A78BFA 0%,transparent 45%),#0A0F18;animation:sceneIn .9s ease 2.3s backwards}
.menubar{position:absolute;top:0;left:0;right:0;height:2.2em;background:rgba(0,0,0,.28);display:flex;align-items:center;gap:.6em;padding:0 1.2em}
.menubar i{width:.7em;height:.7em;border-radius:50%;background:rgba(255,255,255,.7)}
.hello{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:.5em;text-align:center;font-family:'Geologica','Onest',sans-serif;font-weight:700;font-size:4em;color:#fff;text-shadow:0 .1em .8em rgba(0,0,0,.4);animation:rise .8s ease 2.7s backwards}
.hello small{font:500 .3em 'JetBrains Mono',monospace;letter-spacing:.2em;text-transform:uppercase;opacity:.9}
.skip{position:absolute;right:24px;bottom:24px;min-height:44px;padding:0 20px;border-radius:12px;border:1px solid rgba(255,255,255,.2);background:rgba(255,255,255,.08);color:#EAF0F7;font:500 14px 'Onest',sans-serif;cursor:pointer}
.skip:hover{background:rgba(255,255,255,.16)}
@media (max-width:560px){.nav-cta{display:none}}
@media (prefers-reduced-motion:reduce){
.site :not(.intro):not(.intro *),.site :not(.intro):not(.intro *)::before,.site :not(.intro):not(.intro *)::after{animation:none!important;transition:none!important}
.zoom{animation:none!important}
}
</style>
</head>
<body>
<div class="site">
<div class="intro">
  <div class="zoom">
    <div class="glow"></div>
    <div class="scene">
      <div class="mac3d">
        <div class="deck3d"><div class="keys"></div><div class="pad"></div></div>
        <div class="hinge">
          <div class="lid">
            <div class="face front">
              <div class="screen">
                <div class="menubar"><i></i><i></i><i></i></div>
                <div class="hello"><div><span data-t="hello"></span></div><small>Web Make It</small></div>
              </div>
            </div>
            <div class="face back"><div class="ring3"></div></div>
          </div>
        </div>
      </div>
    </div>
  </div>
  <button class="skip" id="skip"><span data-t="skip"></span></button>
</div>

<div class="aurora" aria-hidden="true">
  <div class="orb" style="top:-120px;right:-120px;width:480px;height:480px;background:#6BB6FF"></div>
  <div class="orb" style="top:520px;left:-160px;width:420px;height:420px;background:#A78BFA;animation-delay:-6s"></div>
  <div class="orb" style="top:1250px;right:-140px;width:440px;height:440px;background:#52F2B0;opacity:.35;animation-delay:-3s"></div>
  <div class="orb" style="top:1900px;left:-100px;width:380px;height:380px;background:#FF7A59;opacity:.3;animation-delay:-9s"></div>
  <div class="grid"></div>
</div>
<div class="z">
<div class="hero-in" style="position:sticky;top:12px;z-index:50;padding:12px 16px 0;--d:0s">
  <div class="glass wrap" style="display:flex;align-items:center;justify-content:space-between;gap:12px;padding:8px 8px 8px 20px;max-width:1080px;border-radius:18px">
    <div style="display:flex;align-items:center;gap:10px;font-family:'Geologica','Onest',sans-serif;font-weight:500;font-size:15px;white-space:nowrap">
      <div style="width:12px;height:12px;border-radius:4px;background:linear-gradient(135deg,#52F2B0,#6BB6FF)"></div>
      <div>Web Make It</div>
    </div>
    <div style="display:flex;align-items:center;gap:8px">
      <div style="display:flex;gap:2px;padding:2px;border-radius:14px;background:rgba(255,255,255,.06)">
        <button class="lang on" id="b-ru" aria-pressed="true">RU</button>
        <button class="lang" id="b-uk" aria-pressed="false">UA</button>
      </div>
      <a class="ghost nav-cta" href="https://t.me/webmakeit" style="min-height:44px;padding:0 20px;font-size:15px"><span data-t="navCta"></span></a>
    </div>
  </div>
</div>
<div class="wrap" style="display:flex;flex-wrap:wrap;align-items:center;gap:56px;padding-top:72px;padding-bottom:72px">
  <div style="flex:1 1 420px;min-width:0;display:flex;flex-direction:column;gap:26px">
    <div class="hero-in glass" style="--d:.1s;display:inline-flex;align-items:center;gap:10px;align-self:flex-start;padding:9px 16px;border-radius:999px;font:500 12px 'JetBrains Mono',monospace;letter-spacing:.08em;text-transform:uppercase;color:#C3D0DE">
      <div style="width:8px;height:8px;border-radius:50%;background:#52F2B0;box-shadow:0 0 12px #52F2B0"></div>
      <div><span data-t="badge"></span></div>
    </div>
    <h1 class="hero-in" style="--d:.22s;margin:0;font-family:'Geologica','Onest',sans-serif;font-weight:700;font-size:clamp(32px,5.2vw,54px);line-height:1.12;text-wrap:balance"><span data-t="h1a"></span><span class="mark"><span data-t="h1b"></span></span></h1>
    <p class="hero-in" style="--d:.36s;margin:0;max-width:520px;font-size:18px;color:#B7C4D4"><span data-t="lead"></span></p>
    <div class="hero-in" style="--d:.5s;display:flex;flex-wrap:wrap;gap:12px;padding-top:6px">
      <a class="cta" href="https://t.me/webmakeit"><span data-t="cta1"></span></a>
      <a class="ghost" href="#services"><span data-t="cta2"></span></a>
    </div>
  </div>

  <div class="hero-in" style="--d:.45s;position:relative;flex:1 1 360px;min-width:0;max-width:520px;margin:0 auto;padding:20px 0 40px">
    <div class="glass float" style="overflow:hidden">
      <div style="display:flex;align-items:center;gap:8px;padding:14px 18px;border-bottom:1px solid rgba(255,255,255,.1)">
        <div style="width:10px;height:10px;border-radius:50%;background:#FF7A59"></div>
        <div style="width:10px;height:10px;border-radius:50%;background:#FFC857"></div>
        <div style="width:10px;height:10px;border-radius:50%;background:#52F2B0"></div>
        <div style="margin-left:10px;font:400 12px 'JetBrains Mono',monospace;color:#8FA0B3">index.html</div>
      </div>
      <div style="display:flex;flex-direction:column;gap:7px;padding:22px 20px 26px;font:400 14px 'JetBrains Mono',monospace;color:#C3D0DE;overflow-x:auto">
        <div class="ln" style="--i:0"><span style="color:#FF7A59">&lt;section</span> <span style="color:#8FA0B3">class=</span><span style="color:#FFC857">"hero"</span><span style="color:#FF7A59">&gt;</span></div>
        <div class="ln" style="--i:1;padding-left:20px"><span style="color:#FF7A59">&lt;h1&gt;</span>Hello<span style="color:#FF7A59">&lt;/h1&gt;</span></div>
        <div class="ln" style="--i:2;padding-left:20px"><span style="color:#8FA0B3">/* mobile · fast · clean */</span></div>
        <div class="ln" style="--i:3;padding-left:20px"><span class="typed" style="color:#52F2B0">&lt;p&gt;Hello, world!&lt;/p&gt;</span></div>
        <div class="ln" style="--i:4"><span style="color:#FF7A59">&lt;/section&gt;</span></div>
      </div>
    </div>
    <div class="glass float b" style="position:absolute;left:-14px;bottom:0;display:flex;align-items:center;gap:10px;padding:12px 18px;border-radius:14px">
      <div style="width:9px;height:9px;border-radius:50%;background:#52F2B0;box-shadow:0 0 12px #52F2B0"></div>
      <div style="font-weight:600;font-size:14px"><span data-t="chipA"></span></div>
    </div>
    <div class="glass float" style="position:absolute;right:-10px;top:0;display:flex;align-items:center;gap:10px;padding:12px 18px;border-radius:14px;animation-delay:-3s">
      <div style="width:9px;height:9px;border-radius:50%;background:#FFC857;box-shadow:0 0 12px #FFC857"></div>
      <div style="font-weight:600;font-size:14px"><span data-t="chipB"></span></div>
    </div>
  </div>
</div>

<div class="reveal" style="border-top:1px solid rgba(255,255,255,.08);border-bottom:1px solid rgba(255,255,255,.08);padding:18px 0;overflow:hidden;-webkit-mask-image:linear-gradient(90deg,transparent,#000 12%,#000 88%,transparent);mask-image:linear-gradient(90deg,transparent,#000 12%,#000 88%,transparent)">
  <div class="marq" aria-hidden="true">
    <span id="marq-items" style="display:contents"></span>
  </div>
</div>
<div id="services" class="wrap" style="padding-top:104px">
  <div style="display:flex;flex-direction:column;gap:44px">
    <div class="reveal" style="display:flex;flex-direction:column;gap:14px">
      <div class="eyebrow"><span data-t="servEyebrow"></span></div>
      <h2 class="sh"><span data-t="servTitle"></span></h2>
    </div>
    <div style="display:flex;flex-wrap:wrap;gap:24px">

      <div class="reveal glass hov" style="--c:#52F2B0;flex:1 1 280px;min-width:0;display:flex;flex-direction:column;gap:16px;padding:30px">
        <div class="ic ic-m"><svg viewBox="0 0 24 24" width="26" height="26" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2"></rect><circle cx="9" cy="11" r="2"></circle><path d="M6 16c.6-1.6 1.8-2.4 3-2.4s2.4.8 3 2.4M15 10h3M15 13h3"></path></svg></div>
        <div style="font-family:'Geologica','Onest',sans-serif;font-weight:500;font-size:18px"><span data-t="s1t"></span></div>
        <p style="margin:0;color:#B7C4D4"><span data-t="s1d"></span></p>
      </div>

      <div class="reveal r2 glass hov" style="--c:#FF7A59;flex:1 1 280px;min-width:0;display:flex;flex-direction:column;gap:16px;padding:30px">
        <div class="ic ic-c"><svg viewBox="0 0 24 24" width="26" height="26" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9"></circle><circle cx="12" cy="12" r="5"></circle><circle cx="12" cy="12" r="1.2"></circle></svg></div>
        <div style="font-family:'Geologica','Onest',sans-serif;font-weight:500;font-size:18px"><span data-t="s2t"></span></div>
        <p style="margin:0;color:#B7C4D4"><span data-t="s2d"></span></p>
      </div>

      <div class="reveal r3 glass hov" style="--c:#6BB6FF;flex:1 1 280px;min-width:0;display:flex;flex-direction:column;gap:16px;padding:30px">
        <div class="ic ic-s"><svg viewBox="0 0 24 24" width="26" height="26" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 11a8 8 0 0 0-14.5-4M4 4v4h4M4 13a8 8 0 0 0 14.5 4M20 20v-4h-4"></path></svg></div>
        <div style="font-family:'Geologica','Onest',sans-serif;font-weight:500;font-size:18px"><span data-t="s3t"></span></div>
        <p style="margin:0;color:#B7C4D4"><span data-t="s3d"></span></p>
      </div>

    </div>
  </div>
</div>

<div class="wrap" style="padding-top:104px">
  <div class="glass" style="padding:48px 32px;display:flex;flex-direction:column;gap:44px">
    <div class="reveal" style="display:flex;flex-direction:column;gap:14px">
      <div class="eyebrow"><span data-t="procEyebrow"></span></div>
      <h2 class="sh"><span data-t="procTitle"></span></h2>
    </div>
    <div style="display:flex;flex-wrap:wrap;gap:36px 28px">
      <div id="steps" style="display:contents"></div>
    </div>
  </div>
</div>

<div id="contact" class="wrap" style="padding-top:104px;padding-bottom:40px">
  <div style="position:relative">
    <div aria-hidden="true" style="position:absolute;inset:-30px;border-radius:40px;background:linear-gradient(120deg,rgba(82,242,176,.35),rgba(107,182,255,.3),rgba(167,139,250,.35));filter:blur(60px);animation:halo 6s ease-in-out infinite"></div>
    <div class="reveal glass" style="position:relative;display:flex;flex-wrap:wrap;align-items:center;gap:40px;padding:52px 40px">
      <div style="flex:1 1 360px;min-width:0;display:flex;flex-direction:column;gap:16px">
        <h2 class="sh" style="font-weight:700;font-size:clamp(26px,4vw,40px)"><span data-t="contTitle"></span></h2>
        <p style="margin:0;max-width:480px;font-size:18px;color:#B7C4D4"><span data-t="contText"></span></p>
      </div>
      <div style="flex:1 1 300px;min-width:0">
        <a class="tg glass hov" href="https://t.me/webmakeit" style="--c:#FF7A59;display:flex;align-items:center;gap:20px;padding:26px;text-decoration:none;color:#EAF0F7">
          <div class="ic" style="flex:none;width:60px;height:60px;background:linear-gradient(135deg,#FF7A59,#FFC857);color:#1A0E08">
            <svg class="tg-plane" viewBox="0 0 24 24" width="28" height="28" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22 2L11 13M22 2l-7 20-4-9-9-4 20-7z"></path></svg>
          </div>
          <div style="min-width:0;display:flex;flex-direction:column;gap:4px">
            <div style="font:500 12px 'JetBrains Mono',monospace;letter-spacing:.1em;text-transform:uppercase;color:#9FB0C3">Telegram</div>
            <div style="font-size:22px;font-weight:600;overflow-wrap:anywhere">@webmakeit</div>
            <div style="font-size:14px;font-weight:500;color:#52F2B0"><span data-t="open"></span></div>
          </div>
        </a>
      </div>
    </div>
  </div>
</div>

<div class="wrap" style="padding-top:24px;padding-bottom:40px">
  <div style="padding-top:24px;border-top:1px solid rgba(255,255,255,.1);font-size:14px;color:#8FA0B3"><a href="https://t.me/webmakeit" style="text-decoration:none">©&nbsp;Web Make It</a></div>
</div>
</div>
</div>

<script>
var T = {
  ru: {
    hello: 'Привет!', skip: 'Пропустить', navCta: 'Написать',
    badge: 'Веб-разработка для малого бизнеса',
    h1a: 'Делаю сайты, которые ', h1b: 'приводят клиентов',
    lead: 'Простые и быстрые сайты для кафе, мастеров и локальных услуг. Удобно с телефона, понятно с первого экрана. Первый макет покажу бесплатно.',
    cta1: 'Обсудить сайт', cta2: 'Услуги',
    chipA: 'Адаптивно', chipB: 'Быстро',
    marquee: ['Лендинги', 'Сайты-визитки', 'Адаптивная вёрстка', 'Быстрая загрузка', 'Анимации', 'Формы заявок'],
    servEyebrow: 'Услуги', servTitle: 'Что я делаю',
    s1t: 'Сайт-визитка', s1d: 'Одна страница: кто вы, чем занимаетесь, как с вами связаться. Подходит, чтобы появиться в поиске и показать себя.',
    s2t: 'Лендинг под задачу', s2d: 'Страница, которая ведёт к одному действию: запись, заказ, заявка. Форма, кнопки, понятный путь для клиента.',
    s3t: 'Обновление старого сайта', s3d: 'Если сайт неудобно открывать с телефона или он выглядит устаревшим, переделаю его, сохранив ваши тексты и контакты.',
    procEyebrow: 'Процесс', procTitle: 'Как мы работаем',
    steps: [
      ['Вы рассказываете задачу', 'Пара сообщений: чем занимаетесь и что хотите от сайта.'],
      ['Я показываю макет', 'Первый экран вашего сайта бесплатно, без обязательств.'],
      ['Дорабатываем вместе', 'Вы говорите, что поменять, я правлю, пока вам не понравится.'],
      ['Запускаю сайт', 'Публикую и передаю вам доступы. Сайт ваш.']
    ],
    contTitle: 'Расскажите, какой сайт вам нужен',
    contText: 'Напишите пару слов о вашем деле. Отвечу в тот же день и покажу, как мог бы выглядеть ваш сайт.',
    open: 'Открыть чат →'
  },
  uk: {
    hello: 'Привіт!', skip: 'Пропустити', navCta: 'Написати',
    badge: 'Веб-розробка для малого бізнесу',
    h1a: 'Роблю сайти, які ', h1b: 'приводять клієнтів',
    lead: 'Прості та швидкі сайти для кав\u2019ярень, майстрів і локальних послуг. Зручно з телефона, зрозуміло з першого екрана. Перший макет покажу безкоштовно.',
    cta1: 'Обговорити сайт', cta2: 'Послуги',
    chipA: 'Адаптивно', chipB: 'Швидко',
    marquee: ['Лендінги', 'Сайти-візитки', 'Адаптивна верстка', 'Швидке завантаження', 'Анімації', 'Форми заявок'],
    servEyebrow: 'Послуги', servTitle: 'Що я роблю',
    s1t: 'Сайт-візитка', s1d: 'Одна сторінка: хто ви, чим займаєтесь, як із вами зв\u2019язатися. Підходить, щоб з\u2019явитися в пошуку й показати себе.',
    s2t: 'Лендінг під завдання', s2d: 'Сторінка, яка веде до однієї дії: запис, замовлення, заявка. Форма, кнопки, зрозумілий шлях для клієнта.',
    s3t: 'Оновлення старого сайту', s3d: 'Якщо сайт незручно відкривати з телефона або він виглядає застарілим, переробляю його, зберігши ваші тексти й контакти.',
    procEyebrow: 'Процес', procTitle: 'Як ми працюємо',
    steps: [
      ['Ви розповідаєте завдання', 'Кілька повідомлень: чим займаєтесь і що хочете від сайту.'],
      ['Я показую макет', 'Перший екран вашого сайту безкоштовно, без зобов\u2019язань.'],
      ['Доопрацьовуємо разом', 'Ви кажете, що змінити, я виправляю, доки вам не сподобається.'],
      ['Запускаю сайт', 'Публікую й передаю вам доступи. Сайт ваш.']
    ],
    contTitle: 'Розкажіть, який сайт вам потрібен',
    contText: 'Напишіть кілька слів про вашу справу. Відповім того ж дня й покажу, як міг би виглядати ваш сайт.',
    open: 'Відкрити чат →'
  }
};
var STEP_CLS = ['n-m','n-g','n-c','n-s'];
function esc(x){return String(x).replace(/&/g,'&amp;').replace(/</g,'&lt;');}
function render(lang){
  var t = T[lang];
  document.documentElement.lang = lang === 'uk' ? 'uk' : 'ru';
  document.querySelectorAll('[data-t]').forEach(function(el){ el.textContent = t[el.getAttribute('data-t')] || ''; });
  var m = t.marquee.concat(t.marquee).map(function(x){return '<span>'+esc(x)+'</span>';}).join('');
  document.getElementById('marq-items').innerHTML = m;
  document.getElementById('steps').innerHTML = t.steps.map(function(s,i){
    return '<div class="reveal" style="flex:1 1 210px;min-width:0;display:flex;flex-direction:column;gap:14px"><div class="num '+STEP_CLS[i]+'">'+(i+1)+'</div><div style="font-weight:600;font-size:18px">'+esc(s[0])+'</div><p style="margin:0;color:#B7C4D4">'+esc(s[1])+'</p></div>';
  }).join('');
  var ru = lang === 'ru';
  document.getElementById('b-ru').classList.toggle('on', ru);
  document.getElementById('b-uk').classList.toggle('on', !ru);
  document.getElementById('b-ru').setAttribute('aria-pressed', String(ru));
  document.getElementById('b-uk').setAttribute('aria-pressed', String(!ru));
}
function pick(lang){ render(lang); try { localStorage.setItem('lang', lang); } catch(e) {} }
document.getElementById('b-ru').addEventListener('click', function(){ pick('ru'); });
document.getElementById('b-uk').addEventListener('click', function(){ pick('uk'); });
document.getElementById('skip').addEventListener('click', function(){
  var i = document.querySelector('.intro'); if (i) i.remove();
  document.querySelector('.site').classList.add('sk');
});
var start = 'ru';
try {
  var saved = localStorage.getItem('lang');
  if (saved === 'ru' || saved === 'uk') start = saved;
  else if (/^uk/i.test(navigator.language || '')) start = 'uk';
} catch(e) {}
render(start);
</script>
</body>
</html>
