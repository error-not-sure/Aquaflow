:root {
  --green: #2ee66b;
  --orange: #ff8a2b;
  --red: #ff4d4d;
  --glow: var(--green);
  --bg: #0b0b0c;
  --card: #161618;
  --text: #f2f2f2;
  --dim: #7b7b80;
}
* { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
html, body { margin: 0; height: 100%; background: var(--bg); color: var(--text);
  font-family: -apple-system, Roboto, "Segoe UI", sans-serif; overflow: hidden; }
body { display: flex; flex-direction: column; transition: --glow .6s; }
body.standby { --glow: var(--green); }
body.filling { --glow: var(--orange); }
body.fault   { --glow: var(--red); }

header { display: flex; align-items: center; gap: 10px; padding: 18px 20px 0; }
#statusText { flex: 1; font-size: 14px; letter-spacing: .12em; text-transform: uppercase; color: var(--dim); }
.dot { width: 10px; height: 10px; border-radius: 50%; }
.dot.on  { background: var(--green); box-shadow: 0 0 8px var(--green); }
.dot.off { background: #555; }
header button { background: none; border: 0; color: var(--dim); font-size: 24px; }

main { flex: 1; display: flex; flex-direction: column; align-items: center; min-height: 0; }
.readout { text-align: center; margin-top: 6px; }
#levelNum { font-size: 76px; font-weight: 200; line-height: 1; }
#levelNum::after { content: "%"; font-size: 24px; color: var(--dim); margin-left: 4px; }
.sub { color: var(--dim); font-size: 14px; margin-top: 4px; }

.stage { position: relative; flex: 1; width: 100%; display: flex; flex-direction: column;
  align-items: center; padding: 0 0 12px; min-height: 0; }

/* ---- Pipe ---- */
.pipe { position: relative; width: 56px; height: 64px; flex: none; }
.pipe-body { position: absolute; left: 20px; top: 0; width: 16px; height: 40px;
  background: linear-gradient(90deg, #2a2a2e, #4a4a50 50%, #2a2a2e); border-radius: 3px 3px 0 0; }
.pipe-mouth { position: absolute; left: 12px; top: 36px; width: 32px; height: 12px;
  background: linear-gradient(90deg, #2a2a2e, #55555c 50%, #2a2a2e); border-radius: 4px; }
.drops span { position: absolute; left: 26px; top: 48px; width: 4px; height: 9px; border-radius: 50%;
  background: var(--orange); box-shadow: 0 0 8px var(--orange); opacity: 0; }
body.filling .drops span { animation: drip 1.4s ease-in infinite; }
.drops span:nth-child(2) { animation-delay: .47s !important; }
.drops span:nth-child(3) { animation-delay: .93s !important; }
@keyframes drip {
  0%   { transform: translateY(0) scaleY(.6); opacity: 0; }
  15%  { opacity: 1; }
  100% { transform: translateY(46px) scaleY(1.2); opacity: 0; }
}

/* ---- Tank ---- */
.tank { position: relative; flex: 1; width: 52vw; max-width: 240px; min-height: 0;
  border-radius: 999px; overflow: hidden;
  background: radial-gradient(ellipse at 50% 30%, #1d1d20, #0f0f10);
  border: 1px solid rgba(255,255,255,.14);
  box-shadow: 0 0 60px -10px var(--glow), inset 0 0 40px rgba(0,0,0,.7); }
body.filling .tank { animation: pulse 3.2s ease-in-out infinite; }
@keyframes pulse {
  0%, 100% { box-shadow: 0 0 40px -12px var(--glow), inset 0 0 40px rgba(0,0,0,.7); }
  50%      { box-shadow: 0 0 90px 2px var(--glow),  inset 0 0 40px rgba(0,0,0,.7); }
}
.water { position: absolute; left: 0; right: 0; bottom: 0; height: 0%;
  background: linear-gradient(to top, var(--glow), color-mix(in srgb, var(--glow) 55%, transparent));
  filter: blur(3px); opacity: .9; transition: height 1.2s ease, background .6s; }
body.filling .water { animation: shimmer 3.2s ease-in-out infinite; }
@keyframes shimmer { 0%, 100% { opacity: .8; } 50% { opacity: 1; } }

.mark { position: absolute; left: 0; right: 0; height: 0; border-top: 1px dashed rgba(255,255,255,.28); }
.mark b { position: absolute; right: 10px; top: -16px; font-size: 10px; font-weight: 400; color: var(--dim); }

.scale { position: absolute; top: 0; bottom: 0; }

footer { display: flex; align-items: center; justify-content: space-between;
  padding: 6px 28px 26px; }
.pill { background: var(--card); color: var(--text); border: 1px solid rgba(255,255,255,.12);
  border-radius: 999px; padding: 14px 26px; font-size: 14px; letter-spacing: .12em; }
.pill.primary { background: var(--glow); color: #000; border-color: transparent; }
.round { width: 64px; height: 64px; border-radius: 50%; background: var(--card); color: var(--glow);
  border: 1px solid rgba(255,255,255,.14); font-size: 26px; box-shadow: 0 0 22px -6px var(--glow); }
.round.active { background: var(--glow); color: #000; }

/* ---- Settings sheet ---- */
.sheet { position: fixed; inset: 0; background: rgba(0,0,0,.7); display: flex;
  align-items: flex-end; z-index: 10; }
.sheet.hidden { display: none; }
.sheet-card { width: 100%; max-height: 90vh; overflow-y: auto; background: var(--card);
  border-radius: 24px 24px 0 0; padding: 22px 22px 30px; }
.sheet h2 { margin: 0 0 6px; font-weight: 300; }
.sheet h3 { margin: 18px 0 6px; font-size: 12px; letter-spacing: .14em; text-transform: uppercase; color: var(--dim); font-weight: 500; }
label { display: block; font-size: 13px; color: var(--dim); margin-top: 10px; }
input { width: 100%; margin-top: 4px; padding: 12px; border-radius: 12px; border: 1px solid rgba(255,255,255,.12);
  background: #0e0e10; color: var(--text); font-size: 16px; }
.row { display: flex; gap: 12px; margin-top: 22px; }
.row .pill { flex: 1; }