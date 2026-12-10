# voltboost[index.html](https://github.com/user-attachments/files/36158991/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VOLT BOOST — шиномонтаж, выезд, СТО и запчасти</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@700;900&family=Manrope:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #0A0B0E; --bg-soft: #111318; --bg-card: rgba(255,255,255,0.03);
  --line: rgba(255,255,255,0.08); --line-strong: rgba(255,255,255,0.16);
  --accent: #FF5500; --accent-2: #FF7A33; --accent-glow: rgba(255,85,0,0.4);
  --text: #fff; --muted: rgba(255,255,255,0.6); --muted-2: rgba(255,255,255,0.45);
  --success: #22c55e; --radius: 16px; --radius-sm: 10px;
}
* { margin: 0; padding: 0; box-sizing: border-box; }
html { scroll-behavior: smooth; }
body { background: var(--bg); color: var(--text); font-family: 'Manrope', -apple-system, BlinkMacSystemFont, sans-serif; font-size: 16px; line-height: 1.6; overflow-x: hidden; -webkit-font-smoothing: antialiased; padding-bottom: 90px; }
@media (min-width: 769px) { body { padding-bottom: 0; } }
img { max-width: 100%; display: block; }
a { color: inherit; text-decoration: none; }
button { font-family: inherit; cursor: pointer; border: none; background: none; color: inherit; }
ul { list-style: none; }
h1, h2, h3, h4 { font-family: 'Unbounded', sans-serif; letter-spacing: -0.03em; line-height: 1.1; font-weight: 700; }
h1 { font-size: clamp(2.4rem, 6vw, 4.8rem); font-weight: 900; }
h2 { font-size: clamp(1.8rem, 3.5vw, 2.8rem); }
h3 { font-size: clamp(1.1rem, 1.6vw, 1.35rem); }
.container { max-width: 1320px; margin: 0 auto; padding: 0 32px; }
@media (max-width: 768px) { .container { padding: 0 18px; } }

.btn { display: inline-flex; align-items: center; justify-content: center; gap: 10px; padding: 16px 32px; border-radius: var(--radius-sm); font-weight: 800; font-size: 0.9rem; letter-spacing: 0.04em; text-transform: uppercase; transition: all .25s ease; white-space: nowrap; position: relative; overflow: hidden; }
.btn--primary { background: var(--accent); color: #fff; box-shadow: 0 10px 30px var(--accent-glow); }
.btn--primary:hover { background: var(--accent-2); transform: translateY(-2px); box-shadow: 0 16px 40px var(--accent-glow); }
.btn--ghost { border: 1px solid var(--line-strong); color: #fff; background: transparent; }
.btn--ghost:hover { border-color: #fff; background: rgba(255,255,255,0.05); }
.btn--lg { padding: 20px 40px; font-size: 1rem; }
.btn--block { width: 100%; }

.header { position: fixed; top: 0; left: 0; right: 0; z-index: 100; padding: 16px 0; transition: .35s; border-bottom: 1px solid transparent; }
.header.scrolled { padding: 10px 0; background: rgba(10,11,14,0.92); backdrop-filter: blur(20px); border-bottom-color: var(--line); }
.header__inner { display: flex; align-items: center; justify-content: space-between; gap: 20px; }
.brand { display: flex; align-items: center; gap: 10px; font-family: 'Unbounded', sans-serif; font-weight: 900; font-size: 1.25rem; letter-spacing: -0.02em; transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1); }
.brand span { color: var(--accent); display: inline-block; transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1); }
.brand:hover { transform: scale(1.05); }
.brand:hover span { transform: rotate(-8deg) scale(1.15); }
.nav { display: flex; gap: 20px; flex-wrap: wrap; }
.nav a { font-size: 0.78rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.08em; color: var(--muted); transition: .2s; position: relative; }
.nav a::after { content: ''; position: absolute; left: 0; bottom: -4px; width: 0; height: 2px; background: var(--accent); transition: width 0.3s ease; }
.nav a:hover { color: #fff; }
.nav a:hover::after { width: 100%; }
.header__right { display: flex; align-items: center; gap: 14px; }
.header__clock { font-family: 'Unbounded', sans-serif; font-size: 0.88rem; font-weight: 700; color: var(--accent-2); padding: 8px 12px; background: rgba(255,85,0,0.1); border: 1px solid rgba(255,85,0,0.3); border-radius: 8px; white-space: nowrap; transition: all 0.3s; }
.header__clock:hover { background: var(--accent); border-color: var(--accent); color: #fff; }

.radio-group { display: flex; align-items: center; gap: 8px; position: relative; }
.header__radio { width: 40px; height: 40px; border-radius: 8px; background: rgba(255,255,255,0.06); border: 1px solid var(--line); display: flex; align-items: center; justify-content: center; color: #fff; transition: .25s; position: relative; flex-shrink: 0; }
.header__radio:hover { background: var(--accent); border-color: var(--accent); }
.radio-group.playing .header__radio { background: var(--accent); border-color: var(--accent); }
.header__radio svg { width: 18px; height: 18px; transition: .2s; }
.radio-group.playing .header__radio svg { animation: radioPulse 0.8s ease-in-out infinite alternate; }
@keyframes radioPulse { 0% { transform: scale(1); } 100% { transform: scale(1.18); } }
.radio-eq { display: flex; align-items: flex-end; gap: 2px; height: 16px; margin-left: 4px; }
.radio-eq span { width: 3px; background: var(--accent); border-radius: 2px; height: 4px; transition: .2s; }
.radio-group.playing .radio-eq span:nth-child(1) { animation: eq 0.6s ease-in-out infinite; }
.radio-group.playing .radio-eq span:nth-child(2) { animation: eq 0.6s ease-in-out infinite 0.15s; }
.radio-group.playing .radio-eq span:nth-child(3) { animation: eq 0.6s ease-in-out infinite 0.3s; }
@keyframes eq { 0%, 100% { height: 4px; } 50% { height: 16px; } }
.radio-volume { display: flex; align-items: center; gap: 6px; opacity: 0; width: 0; overflow: hidden; transition: .3s; }
.radio-volume.visible { opacity: 1; width: 120px; }
.radio-volume input[type="range"] { -webkit-appearance: none; appearance: none; width: 100px; height: 4px; border-radius: 2px; background: rgba(255,255,255,0.15); outline: none; }
.radio-volume input[type="range"]::-webkit-slider-thumb { -webkit-appearance: none; appearance: none; width: 14px; height: 14px; border-radius: 50%; background: var(--accent); cursor: pointer; box-shadow: 0 0 8px var(--accent-glow); }
.radio-volume input[type="range"]::-moz-range-thumb { width: 14px; height: 14px; border-radius: 50%; background: var(--accent); cursor: pointer; border: none; }
@media (max-width: 1100px) { .radio-volume { display: none; } }
.header__phone { font-family: 'Unbounded', sans-serif; font-size: 0.86rem; font-weight: 700; }

.post-status { position: fixed; top: 80px; right: 20px; z-index: 99; padding: 10px 16px; border-radius: 100px; font-size: 0.82rem; font-weight: 700; display: flex; align-items: center; gap: 8px; background: #0A0B0E; border: 1px solid rgba(34,197,94,0.5); color: #86efac; box-shadow: 0 8px 24px rgba(0,0,0,0.4); animation: fadeInRight 0.6s ease both; }
.post-status.busy { background: #0A0B0E; border-color: rgba(255,85,0,0.5); color: var(--accent-2); }
.post-status::before { content: ''; width: 8px; height: 8px; border-radius: 50%; background: currentColor; animation: pulse 2s infinite; }
@keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: 0.6; } }
@media (max-width: 1100px) { .post-status { top: auto; bottom: 90px; right: 14px; font-size: 0.75rem; padding: 8px 12px; } }

.sticky-call { display: none; }
@media (max-width: 768px) {
  .sticky-call { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; position: fixed; bottom: 0; left: 0; right: 0; padding: 8px; background: rgba(10,11,14,0.95); backdrop-filter: blur(20px); border-top: 1px solid var(--line); z-index: 200; }
  .sticky-call .btn { padding: 14px 12px; font-size: 0.82rem; }
}

.hero { position: relative; min-height: 100vh; display: flex; align-items: center; padding: 140px 0 100px; overflow: hidden; background: radial-gradient(circle at 85% 15%, rgba(255,85,0,0.15), transparent 45%), radial-gradient(circle at 10% 85%, rgba(25,65,140,0.25), transparent 55%), var(--bg); }
.hero__grid { position: absolute; inset: 0; pointer-events: none; background-image: linear-gradient(to right, rgba(255,255,255,0.02) 1px, transparent 1px), linear-gradient(to bottom, rgba(255,255,255,0.02) 1px, transparent 1px); background-size: 90px 90px; mask-image: radial-gradient(ellipse at 50% 50%, #000 20%, transparent 80%); animation: gridMove 20s linear infinite; }
@keyframes gridMove { from { background-position: 0 0; } to { background-position: 90px 90px; } }
.hero__content { position: relative; z-index: 2; max-width: 900px; }
.hero__kicker { display: inline-flex; align-items: center; gap: 12px; color: var(--accent); font-size: 0.8rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.2em; margin-bottom: 26px; animation: fadeInLeft 0.8s ease both; }
.hero__kicker::before { content: ''; width: 32px; height: 2px; background: var(--accent); }
.hero h1 { text-transform: uppercase; margin-bottom: 26px; animation: fadeInUp 0.9s ease 0.15s both; }
.hero h1 span { display: inline-block; background: linear-gradient(90deg, var(--accent), var(--accent-2), var(--accent)); background-size: 200% auto; -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent; animation: shimmer 3s linear infinite; }
@keyframes shimmer { 0% { background-position: -200% 0; } 100% { background-position: 200% 0; } }
.hero__desc { font-size: 1.15rem; color: var(--muted); max-width: 620px; margin-bottom: 42px; animation: fadeInUp 0.9s ease 0.3s both; }
.hero__actions { display: flex; gap: 16px; flex-wrap: wrap; margin-bottom: 72px; animation: fadeInUp 0.9s ease 0.45s both; }
.hero__usp { display: grid; grid-template-columns: repeat(3, 1fr); gap: 32px; padding-top: 32px; border-top: 1px solid var(--line); }
.hero__usp > div { animation: fadeInUp 0.7s ease both; }
.hero__usp > div:nth-child(1) { animation-delay: 0.6s; }
.hero__usp > div:nth-child(2) { animation-delay: 0.75s; }
.hero__usp > div:nth-child(3) { animation-delay: 0.9s; }
.usp__val { font-family: 'Unbounded', sans-serif; font-size: clamp(1.5rem, 2.5vw, 2.2rem); font-weight: 700; line-height: 1.05; }
.usp__val span { color: var(--accent); }
.usp__label { font-size: 0.82rem; color: var(--muted); margin-top: 8px; text-transform: uppercase; letter-spacing: 0.08em; }

.weather-widget { display: flex; align-items: center; gap: 20px; flex-wrap: wrap; padding: 16px 22px; background: rgba(255,85,0,0.08); border: 1px solid rgba(255,85,0,0.25); border-radius: var(--radius-sm); margin-bottom: 24px; animation: fadeInUp 0.7s ease 0.4s both; }
.weather-widget__main { display: flex; align-items: center; gap: 14px; }
.weather-widget__icon { font-size: 2rem; line-height: 1; display: inline-block; animation: float 3s ease-in-out infinite; }
@keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-8px); } }
.weather-widget__temp { font-family: 'Unbounded', sans-serif; font-size: 1.4rem; font-weight: 700; color: var(--accent-2); line-height: 1.1; }
.weather-widget__desc { font-size: 0.8rem; color: var(--muted); }
.weather-widget__advice { flex: 1; min-width: 240px; font-size: 0.85rem; color: #fff; padding: 10px 16px; background: rgba(255,255,255,0.04); border-radius: 8px; border-left: 3px solid var(--accent); transition: all 0.3s; }
.weather-widget__advice:hover { background: rgba(255,255,255,0.08); transform: translateX(4px); }

.season-alert { display: flex; align-items: center; gap: 12px; padding: 14px 20px; border-radius: var(--radius-sm); margin-bottom: 20px; font-size: 0.88rem; font-weight: 600; transition: .3s; animation: fadeInUp 0.7s ease 0.25s both; }
.season-alert--soon { background: rgba(250,204,21,0.12); border: 1px solid rgba(250,204,21,0.5); color: #fde047; animation: fadeInUp 0.7s ease 0.25s both, seasonBlink 1.2s ease-in-out infinite; }
.season-alert--active { background: rgba(255,85,0,0.15); border: 1px solid rgba(255,85,0,0.6); color: #ffb380; animation: fadeInUp 0.7s ease 0.25s both, seasonBlink 1.5s ease-in-out infinite; }
.season-alert--calm { background: rgba(255,255,255,0.04); border: 1px solid var(--line); color: var(--muted); transition: all 0.3s; }
.season-alert--calm:hover { border-color: var(--line-strong); }
.season-alert__icon { font-size: 1.2rem; line-height: 1; }
@keyframes seasonBlink {
  0%, 100% { opacity: 1; box-shadow: 0 0 0 rgba(250,204,21,0); }
  50% { opacity: 0.85; box-shadow: 0 0 18px rgba(250,204,21,0.4); }
}

.block-section { padding: 90px 0; }
.block-section + .block-section { border-top: 1px solid var(--line); }
.block-section--soft { background: var(--bg-soft); }
.block-head { max-width: 720px; margin-bottom: 48px; }
.block-head__tag { display: block; font-size: 0.8rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.18em; color: var(--accent); margin-bottom: 14px; }
.block-head h2 { text-transform: uppercase; margin-bottom: 14px; }
.block-head p { color: var(--muted); font-size: 1.05rem; }

.calc-layout { display: grid; grid-template-columns: 1fr 420px; gap: 40px; align-items: start; }
.storage-layout { display: grid; grid-template-columns: 1fr 380px; gap: 40px; align-items: start; }
.calc-config { background: var(--bg-soft); border: 1px solid var(--line); border-radius: var(--radius); padding: 40px; }
.block-section--soft .calc-config { background: #0A0B0E; }
.calc-group { margin-bottom: 36px; }
.calc-group:last-child { margin-bottom: 0; }
.calc-group__label { display: flex; align-items: center; gap: 10px; font-family: 'Unbounded', sans-serif; font-size: 0.85rem; text-transform: uppercase; letter-spacing: 0.08em; color: var(--muted); margin-bottom: 16px; }
.calc-group__label b { color: var(--accent); }
.pills { display: flex; flex-wrap: wrap; gap: 10px; }
.pill { padding: 14px 22px; border-radius: var(--radius-sm); background: rgba(255,255,255,0.03); border: 1px solid var(--line); font-weight: 600; font-size: 0.9rem; transition: all 0.25s cubic-bezier(0.34, 1.56, 0.64, 1); position: relative; overflow: hidden; }
.pill:hover:not(.active) { border-color: var(--line-strong); background: rgba(255,255,255,0.06); transform: translateY(-3px); }
.pill:active { transform: scale(0.95); }
.pill.active { background: var(--accent); border-color: var(--accent); color: #fff; box-shadow: 0 8px 24px var(--accent-glow); animation: zoomIn 0.3s ease; }
@keyframes zoomIn { from { opacity: 0; transform: scale(0.85); } to { opacity: 1; transform: scale(1); } }
.qty-input { display: inline-flex; align-items: center; background: rgba(255,255,255,0.03); border: 1px solid var(--line); border-radius: var(--radius-sm); overflow: hidden; }
.qty-input button { width: 52px; height: 52px; font-size: 1.4rem; font-weight: 700; background: rgba(255,255,255,0.04); color: #fff; transition: all 0.2s; }
.qty-input button:hover { background: var(--accent); }
.qty-input button:active { transform: scale(0.9); }
.qty-input input { width: 80px; height: 52px; border: none; background: transparent; color: #fff; text-align: center; font-family: 'Unbounded', sans-serif; font-size: 1.2rem; font-weight: 700; outline: none; -moz-appearance: textfield; transition: color 0.2s; }
.qty-input input:focus { color: var(--accent-2); }
.qty-input input::-webkit-outer-spin-button, .qty-input input::-webkit-inner-spin-button { -webkit-appearance: none; margin: 0; }
.qty-hint { font-size: 0.78rem; color: var(--muted); margin-top: 10px; }
.toggle-row { display: flex; align-items: center; justify-content: space-between; gap: 16px; padding: 18px 22px; background: rgba(255,255,255,0.03); border: 1px solid var(--line); border-radius: var(--radius-sm); transition: all 0.25s; cursor: pointer; }
.toggle-row:hover { border-color: var(--line-strong); }
.toggle-row:hover .toggle-switch { box-shadow: 0 0 15px var(--accent-glow); }
.toggle-row.on { border-color: var(--accent); background: rgba(255,85,0,0.06); }
.toggle-row.on .toggle-switch { animation: borderGlow 2s ease-in-out infinite; }
.toggle-row:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
@keyframes borderGlow { 0%, 100% { box-shadow: 0 0 0 rgba(255,85,0,0.3); } 50% { box-shadow: 0 0 15px rgba(255,85,0,0.8); } }
.toggle-row__text b { display: block; font-weight: 700; font-size: 0.95rem; margin-bottom: 2px; }
.toggle-row__text span { font-size: 0.78rem; color: var(--muted); }
.toggle-switch { width: 52px; height: 30px; border-radius: 100px; background: rgba(255,255,255,0.1); position: relative; transition: .25s; flex-shrink: 0; }
.toggle-switch::after { content: ''; position: absolute; top: 3px; left: 3px; width: 24px; height: 24px; border-radius: 50%; background: #fff; transition: .25s; }
.toggle-row.on .toggle-switch { background: var(--accent); }
.toggle-row.on .toggle-switch::after { transform: translateX(22px); }
.checklist { display: grid; gap: 10px; }
.check-item { display: flex; align-items: center; gap: 14px; padding: 16px 20px; background: rgba(255,255,255,0.03); border: 1px solid var(--line); border-radius: var(--radius-sm); transition: all 0.25s cubic-bezier(0.34, 1.56, 0.64, 1); cursor: pointer; }
.check-item:hover { border-color: var(--line-strong); transform: translateX(6px); }
.check-item:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
.check-item.on { border-color: var(--accent); background: rgba(255,85,0,0.06); }
.check-box { width: 22px; height: 22px; border: 2px solid var(--line-strong); border-radius: 6px; flex-shrink: 0; display: flex; align-items: center; justify-content: center; transition: .25s; }
.check-box svg { width: 14px; height: 14px; opacity: 0; transition: .2s; color: #fff; }
.check-item.on .check-box { background: var(--accent); border-color: var(--accent); animation: zoomIn 0.3s ease; }
.check-item.on .check-box svg { opacity: 1; }
.check-item.on .check-item__price { animation: pulse 1.5s ease-in-out infinite; }
.check-item__body { flex: 1; }
.check-item__title { font-weight: 600; font-size: 0.92rem; margin-bottom: 2px; }
.check-item__sub { font-size: 0.78rem; color: var(--muted); }
.check-item__price { font-family: 'Unbounded', sans-serif; font-weight: 700; font-size: 0.9rem; color: var(--accent); white-space: nowrap; }
.calc-summary { position: sticky; top: 100px; background: var(--bg-soft); border: 1px solid var(--line); border-radius: var(--radius); padding: 36px 32px; box-shadow: 0 30px 80px rgba(0,0,0,0.4); transition: box-shadow 0.4s; }
.calc-summary:hover { box-shadow: 0 30px 100px rgba(255,85,0,0.15); }
.block-section--soft .calc-summary { background: #0A0B0E; }
.summary__tag { font-size: 0.75rem; text-transform: uppercase; letter-spacing: 0.16em; color: var(--accent); font-weight: 700; margin-bottom: 12px; }
.summary__price { font-family: 'Unbounded', sans-serif; font-size: clamp(2.4rem, 3.6vw, 3.2rem); font-weight: 700; line-height: 1; margin-bottom: 6px; transition: color 0.3s, transform 0.2s; }
.summary__price.bump { animation: zoomIn 0.4s cubic-bezier(0.34, 1.56, 0.64, 1); }
.summary__sub { font-size: 0.85rem; color: var(--muted); margin-bottom: 28px; }
.summary__list { border-top: 1px solid var(--line); padding-top: 20px; margin-bottom: 28px; max-height: 320px; overflow-y: auto; }
.summary__list li { display: flex; justify-content: space-between; gap: 12px; font-size: 0.85rem; color: var(--muted); margin-bottom: 10px; animation: fadeInRight 0.4s ease both; }
.summary__list li:nth-child(1) { animation-delay: 0.05s; }
.summary__list li:nth-child(2) { animation-delay: 0.1s; }
.summary__list li:nth-child(3) { animation-delay: 0.15s; }
.summary__list li:nth-child(4) { animation-delay: 0.2s; }
.summary__list li span:last-child { color: #fff; font-weight: 600; white-space: nowrap; }
.summary__badge { display: inline-block; font-size: 0.72rem; font-weight: 700; padding: 3px 8px; border-radius: 6px; background: rgba(255,85,0,0.15); color: var(--accent-2); margin-bottom: 10px; }
.summary__pay { display: flex; gap: 8px; margin-top: 16px; flex-wrap: wrap; }
.summary__pay span { font-size: 0.72rem; padding: 4px 10px; border-radius: 6px; background: rgba(255,255,255,0.05); border: 1px solid var(--line); color: var(--muted); transition: all 0.25s; }
.summary__pay span:hover { background: rgba(255,85,0,0.15); border-color: var(--accent); color: #fff; }
.cross-sell { display: flex; align-items: center; gap: 12px; padding: 14px 16px; background: rgba(34,197,94,0.08); border: 1px solid rgba(34,197,94,0.3); border-radius: var(--radius-sm); margin-top: 16px; cursor: pointer; transition: all 0.25s cubic-bezier(0.34, 1.56, 0.64, 1); }
.cross-sell:hover { background: rgba(34,197,94,0.12); transform: scale(1.02); }
.cross-sell input { width: 18px; height: 18px; accent-color: var(--success); flex-shrink: 0; }
.cross-sell__text { font-size: 0.82rem; color: #86efac; }
.cross-sell__text b { color: #fff; }

.price-table { width: 100%; border-collapse: collapse; background: var(--bg-soft); border: 1px solid var(--line); border-radius: var(--radius); overflow: hidden; font-size: 0.85rem; }
.price-table th, .price-table td { padding: 12px 10px; text-align: center; border-bottom: 1px solid var(--line); }
.price-table th { background: rgba(255,85,0,0.1); color: var(--accent-2); font-family: 'Unbounded', sans-serif; font-size: 0.75rem; font-weight: 700; }
.price-table td:first-child, .price-table th:first-child { text-align: left; padding-left: 16px; color: #fff; font-weight: 600; }
.price-table tr:last-child td { border-bottom: none; }
.price-table tr { transition: background 0.2s; }
.price-table tr:hover td { background: rgba(255,85,0,0.08); }
.price-wrap { overflow-x: auto; }

.faq { display: grid; gap: 10px; }
.faq-item { background: var(--bg-card); border: 1px solid var(--line); border-radius: var(--radius-sm); overflow: hidden; transition: border-color 0.3s, background 0.3s; }
.faq-item:hover { border-color: var(--line-strong); }
.faq-item.open { border-color: var(--accent); background: rgba(255,85,0,0.04); }
.faq-q { width: 100%; padding: 18px 22px; text-align: left; font-weight: 600; font-size: 0.95rem; display: flex; justify-content: space-between; align-items: center; gap: 12px; color: #fff; transition: color 0.25s; }
.faq-item.open .faq-q { color: var(--accent-2); }
.faq-q::after { content: '+'; color: var(--accent); font-size: 1.4rem; font-weight: 700; transition: .3s; }
.faq-item.open .faq-q::after { transform: rotate(45deg); }
.faq-a { max-height: 0; overflow: hidden; transition: max-height .35s ease; padding: 0 22px; color: var(--muted); font-size: 0.92rem; }
.faq-item.open .faq-a { max-height: 400px; padding-bottom: 18px; animation: fadeInUp 0.4s ease; }

.form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
.form-grid .field--full { grid-column: 1 / -1; }
.form-wrap { background: var(--bg-soft); border: 1px solid var(--line); border-radius: var(--radius); padding: 40px; }
.block-section--soft .form-wrap { background: #0A0B0E; }
.field { margin-bottom: 16px; }
.field label { display: block; font-size: 0.8rem; font-weight: 600; color: var(--muted); margin-bottom: 6px; text-transform: uppercase; letter-spacing: 0.06em; }
.field input, .field textarea { width: 100%; padding: 16px 18px; background: rgba(255,255,255,0.04); border: 1px solid var(--line); border-radius: var(--radius-sm); color: #fff; font-family: inherit; font-size: 1rem; transition: all 0.25s cubic-bezier(0.34, 1.56, 0.64, 1); }
.field textarea { resize: vertical; min-height: 100px; }
.field input:focus, .field textarea:focus { outline: none; border-color: var(--accent); background: rgba(255,255,255,0.07); transform: translateY(-2px); box-shadow: 0 8px 20px rgba(255,85,0,0.15); }
.field input[type="date"] { color-scheme: dark; cursor: pointer; }
.field input.error { border-color: #ef4444; animation: shake 0.4s ease; }
@keyframes shake { 0%, 100% { transform: translateX(0); } 20% { transform: translateX(-6px); } 40% { transform: translateX(6px); } 60% { transform: translateX(-4px); } 80% { transform: translateX(4px); } }
.field .hint { display: block; font-size: 0.72rem; color: var(--muted-2); margin-top: 4px; }
.field .error-text { display: none; font-size: 0.75rem; color: #fca5a5; margin-top: 4px; }
.field.has-error .error-text { display: block; }
.checkbox-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin-bottom: 8px; }
.checkbox-item { display: flex; align-items: center; gap: 10px; padding: 12px 16px; background: rgba(255,255,255,0.03); border: 1px solid var(--line); border-radius: var(--radius-sm); cursor: pointer; transition: all 0.25s cubic-bezier(0.34, 1.56, 0.64, 1); font-size: 0.9rem; }
.checkbox-item:hover { border-color: var(--line-strong); transform: translateX(4px); }
.checkbox-item input { width: 18px; height: 18px; accent-color: var(--accent); flex-shrink: 0; }
.checkbox-item.checked { border-color: var(--accent); background: rgba(255,85,0,0.06); animation: zoomIn 0.3s ease; }
.consent { display: flex; gap: 10px; align-items: flex-start; font-size: 0.8rem; color: var(--muted); margin: 18px 0 24px; }
.consent input { margin-top: 3px; accent-color: var(--accent); }
.form-msg { margin-top: 16px; padding: 14px; border-radius: var(--radius-sm); background: rgba(34,197,94,0.15); border: 1px solid var(--success); color: #86efac; font-size: 0.9rem; display: none; animation: fadeInUp 0.4s ease; }
.form-msg--error { background: rgba(239,68,68,0.15); border-color: #ef4444; color: #fca5a5; }
.form-msg--queued { background: rgba(250,204,21,0.15); border-color: #facc15; color: #fde047; }

.reviews-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
.review-card { background: var(--bg-card); border: 1px solid var(--line); border-radius: var(--radius); padding: 28px 26px; transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1), border-color 0.3s, box-shadow 0.3s; }
.review-card:hover { transform: translateY(-6px) rotate(-0.5deg); border-color: var(--accent); box-shadow: 0 20px 40px rgba(0,0,0,0.4); }
.review-card__head { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 14px; }
.review-card__name { font-weight: 700; font-size: 0.95rem; }
.review-card__source { font-size: 0.75rem; color: var(--muted); }
.review-card__stars { color: var(--accent); font-size: 0.9rem; letter-spacing: 2px; margin-bottom: 12px; transition: letter-spacing 0.3s; }
.review-card:hover .review-card__stars { letter-spacing: 4px; animation: pulse 1s ease infinite; }
.review-card__text { font-size: 0.92rem; color: var(--muted); line-height: 1.6; margin-bottom: 16px; }
.reviews-rating { display: flex; align-items: center; gap: 24px; margin-bottom: 36px; flex-wrap: wrap; }
.reviews-rating__num { font-family: 'Unbounded', sans-serif; font-size: 2.5rem; font-weight: 700; color: var(--accent); }
.reviews-rating__label { font-size: 0.9rem; color: var(--muted); }
.reviews-actions { margin-top: 24px; display: flex; gap: 12px; flex-wrap: wrap; }

.adv-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 20px; }
.adv-card { background: var(--bg-card); border: 1px solid var(--line); border-radius: var(--radius); padding: 32px 24px; transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1), border-color 0.3s, box-shadow 0.3s; }
.adv-card:hover { transform: translateY(-8px) scale(1.02); border-color: var(--accent); box-shadow: 0 20px 50px rgba(255,85,0,0.2); }
.adv-card__icon { width: 48px; height: 48px; border-radius: 12px; background: rgba(255,85,0,0.1); color: var(--accent); display: flex; align-items: center; justify-content: center; margin-bottom: 20px; transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1); }
.adv-card:hover .adv-card__icon { transform: rotate(-8deg) scale(1.1); background: var(--accent); color: #fff; }
.adv-card__icon svg { width: 24px; height: 24px; }
.adv-card h3 { font-size: 1rem; margin-bottom: 8px; text-transform: uppercase; }
.adv-card p { color: var(--muted); font-size: 0.88rem; }

.loyalty { background: linear-gradient(135deg, rgba(255,85,0,0.15), rgba(255,85,0,0.03)); border: 1px solid rgba(255,85,0,0.3); border-radius: var(--radius); padding: 32px; transition: border-color 0.3s; }
.loyalty:hover { border-color: rgba(255,85,0,0.6); }
.loyalty h3 { margin-bottom: 12px; }
.loyalty p { color: var(--muted); }
.partners { display: flex; gap: 16px; flex-wrap: wrap; align-items: center; }
.partner-logo { padding: 12px 24px; background: var(--bg-card); border: 1px solid var(--line); border-radius: var(--radius-sm); font-weight: 700; color: var(--muted); font-size: 0.9rem; transition: all 0.25s; }
.partner-logo:hover { border-color: var(--accent); color: var(--accent-2); transform: translateY(-3px); }
.legal-block { background: var(--bg-card); border: 1px solid var(--line); border-radius: var(--radius); padding: 36px; }
.legal-block h3 { margin-bottom: 16px; }
.legal-list { display: grid; gap: 12px; }
.legal-list li { display: flex; gap: 12px; align-items: flex-start; color: var(--muted); font-size: 0.92rem; transition: color 0.2s; }
.legal-list li:hover { color: #fff; }
.legal-list li::before { content: '✓'; color: var(--accent); font-weight: 700; flex-shrink: 0; }

.cert { background: linear-gradient(135deg, #FF5500, #FF7A33); border-radius: var(--radius); padding: 40px; color: #fff; display: grid; grid-template-columns: 1fr auto; gap: 24px; align-items: center; position: relative; overflow: hidden; }
.cert::after { content: ''; position: absolute; top: -50%; left: -50%; width: 200%; height: 200%; background: linear-gradient(45deg, transparent 30%, rgba(255,255,255,0.2) 50%, transparent 70%); animation: shimmer 4s linear infinite; pointer-events: none; }
.cert h3 { font-size: 1.6rem; margin-bottom: 8px; position: relative; z-index: 1; }
.cert p { opacity: 0.9; font-size: 0.95rem; position: relative; z-index: 1; }
.cert .btn { background: #fff; color: var(--accent); position: relative; z-index: 1; }
@media (max-width: 768px) { .cert { grid-template-columns: 1fr; } }

.job-block { background: linear-gradient(135deg, rgba(255,85,0,0.12), rgba(255,85,0,0.03)); border: 1px solid rgba(255,85,0,0.35); border-radius: var(--radius); padding: 36px; }
.job-block h3 { margin-bottom: 12px; }
.job-block p { color: var(--muted); margin-bottom: 16px; }
.job-block .job-contact { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }
.job-block .job-phone { font-family: 'Unbounded', sans-serif; font-size: 1.3rem; font-weight: 700; color: var(--accent-2); }

.map-box { border-radius: var(--radius); overflow: hidden; border: 1px solid var(--line); height: 340px; transition: border-color 0.3s, box-shadow 0.3s; }
.map-box:hover { border-color: var(--accent); box-shadow: 0 20px 50px rgba(255,85,0,0.15); }
.map-box iframe { width: 100%; height: 100%; border: 0; filter: invert(0.9) hue-rotate(180deg) contrast(0.9); }
@media (max-width: 768px) { .map-box { height: 280px; } }

.contacts-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 56px; align-items: start; }
.contact-list { display: grid; gap: 24px; margin-bottom: 32px; }
.contact-item small { display: block; font-size: 0.75rem; text-transform: uppercase; letter-spacing: 0.14em; color: var(--muted); margin-bottom: 4px; }
.contact-item strong { font-family: 'Unbounded', sans-serif; font-size: 1.05rem; font-weight: 600; line-height: 1.4; display: block; }
.contact-item a { color: var(--accent); }
.socials { display: flex; gap: 10px; margin-bottom: 28px; }
.socials a { width: 46px; height: 46px; border-radius: 10px; background: var(--bg-card); border: 1px solid var(--line); display: flex; align-items: center; justify-content: center; transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1); }
.socials a:hover { background: var(--accent); border-color: var(--accent); transform: translateY(-4px) rotate(6deg) scale(1.1); }
.socials svg { width: 20px; height: 20px; fill: #fff; }
.pay-methods { display: flex; gap: 12px; flex-wrap: wrap; margin-top: 20px; }
.pay-method { display: flex; align-items: center; gap: 8px; padding: 10px 16px; background: var(--bg-card); border: 1px solid var(--line); border-radius: var(--radius-sm); font-size: 0.85rem; transition: all 0.25s; }
.pay-method:hover { border-color: var(--accent); transform: translateY(-2px); }

.footer { border-top: 1px solid var(--line); padding: 48px 0 80px; font-size: 0.85rem; color: var(--muted); }
.footer__inner { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 24px; }
.footer__inner span { transition: color 0.3s; }
.footer__inner span:hover { color: var(--accent-2); }

.modal { position: fixed; inset: 0; z-index: 300; background: rgba(0,0,0,0.75); backdrop-filter: blur(6px); display: none; align-items: center; justify-content: center; padding: 20px; }
.modal.open { display: flex; }
.modal__box { background: var(--bg-soft); border: 1px solid var(--line); border-radius: var(--radius); padding: 36px 32px; max-width: 520px; width: 100%; position: relative; animation: modalIn 0.4s cubic-bezier(0.34, 1.56, 0.64, 1); max-height: 90vh; overflow-y: auto; }
@keyframes modalIn { from { transform: scale(0.9) translateY(30px); opacity: 0; } to { transform: scale(1) translateY(0); opacity: 1; } }
.modal__close { position: absolute; top: 12px; right: 12px; width: 34px; height: 34px; border-radius: 8px; background: rgba(255,255,255,0.06); transition: .2s; display: flex; align-items: center; justify-content: center; }
.modal__close:hover { background: var(--accent); transform: rotate(90deg); }
.modal h3 { font-size: 1.3rem; text-transform: uppercase; margin-bottom: 8px; }
.modal p { color: var(--muted); font-size: 0.88rem; margin-bottom: 20px; }
.modal__summary { background: rgba(255,85,0,0.08); border: 1px solid rgba(255,85,0,0.3); border-radius: var(--radius-sm); padding: 14px 16px; margin-bottom: 18px; font-size: 0.82rem; line-height: 1.55; }
.modal__summary strong { color: var(--accent); font-family: 'Unbounded', sans-serif; }
.modal__discount { background: rgba(34,197,94,0.12); border: 1px solid rgba(34,197,94,0.4); border-radius: var(--radius-sm); padding: 10px 14px; margin-bottom: 16px; font-size: 0.8rem; color: #86efac; display: none; }
.modal__discount.show { display: block; animation: zoomIn 0.4s ease; }

.time-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; margin-bottom: 8px; }
.time-slot { padding: 12px 8px; border-radius: var(--radius-sm); background: rgba(255,255,255,0.03); border: 1px solid var(--line); font-weight: 600; font-size: 0.85rem; text-align: center; transition: all 0.2s cubic-bezier(0.34, 1.56, 0.64, 1); color: #fff; }
.time-slot:hover:not(.busy):not(.selected) { border-color: var(--accent); background: rgba(255,85,0,0.1); transform: translateY(-2px); }
.time-slot:active:not(.busy) { transform: scale(0.92); }
.time-slot.selected { background: var(--accent); border-color: var(--accent); color: #fff; box-shadow: 0 4px 12px var(--accent-glow); animation: zoomIn 0.3s cubic-bezier(0.34, 1.56, 0.64, 1); }
.time-slot.busy { background: rgba(255,255,255,0.02); border-color: rgba(255,255,255,0.05); color: var(--muted-2); cursor: not-allowed; text-decoration: line-through; }
.time-slot.past { opacity: 0.4; cursor: not-allowed; }
.time-hint { font-size: 0.78rem; color: var(--muted); margin-top: 8px; }
@media (max-width: 480px) { .time-grid { grid-template-columns: repeat(3, 1fr); } }

.reveal { opacity: 0; transform: translateY(40px); transition: opacity .8s cubic-bezier(0.34, 1.2, 0.64, 1), transform .8s cubic-bezier(0.34, 1.2, 0.64, 1); }
.reveal.visible { opacity: 1; transform: translateY(0); }
.reveal-left { opacity: 0; transform: translateX(-50px); transition: opacity .8s cubic-bezier(0.34, 1.2, 0.64, 1), transform .8s cubic-bezier(0.34, 1.2, 0.64, 1); }
.reveal-left.visible { opacity: 1; transform: translateX(0); }
.reveal-right { opacity: 0; transform: translateX(50px); transition: opacity .8s cubic-bezier(0.34, 1.2, 0.64, 1), transform .8s cubic-bezier(0.34, 1.2, 0.64, 1); }
.reveal-right.visible { opacity: 1; transform: translateX(0); }
.reveal-zoom { opacity: 0; transform: scale(0.85); transition: opacity .7s ease, transform .7s cubic-bezier(0.34, 1.3, 0.64, 1); }
.reveal-zoom.visible { opacity: 1; transform: scale(1); }

.reviews-grid .reveal:nth-child(1) { transition-delay: 0s; }
.reviews-grid .reveal:nth-child(2) { transition-delay: 0.12s; }
.reviews-grid .reveal:nth-child(3) { transition-delay: 0.24s; }
.adv-grid .reveal:nth-child(1) { transition-delay: 0s; }
.adv-grid .reveal:nth-child(2) { transition-delay: 0.08s; }
.adv-grid .reveal:nth-child(3) { transition-delay: 0.16s; }
.adv-grid .reveal:nth-child(4) { transition-delay: 0.24s; }
.adv-grid .reveal:nth-child(5) { transition-delay: 0.32s; }

@keyframes fadeInUp { from { opacity: 0; transform: translateY(40px); } to { opacity: 1; transform: translateY(0); } }
@keyframes fadeInLeft { from { opacity: 0; transform: translateX(-40px); } to { opacity: 1; transform: translateX(0); } }
@keyframes fadeInRight { from { opacity: 0; transform: translateX(40px); } to { opacity: 1; transform: translateX(0); } }

.btn::before { content: ''; position: absolute; top: 0; left: -100%; width: 100%; height: 100%; background: linear-gradient(90deg, transparent, rgba(255,255,255,0.25), transparent); transition: left 0.6s; pointer-events: none; }
.btn:hover::before { left: 100%; }
.btn--primary:hover { animation: glowPulse 1.5s ease-in-out infinite; }
@keyframes glowPulse { 0%, 100% { box-shadow: 0 10px 30px var(--accent-glow); } 50% { box-shadow: 0 10px 50px rgba(255,85,0,0.7); } }
.btn:active { transform: scale(0.97); }

@media (max-width: 1100px) {
  .calc-layout, .storage-layout, .form-grid { grid-template-columns: 1fr; }
  .calc-summary { position: relative; top: 0; }
  .adv-grid { grid-template-columns: repeat(2, 1fr); }
  .reviews-grid { grid-template-columns: 1fr; }
  .contacts-grid { grid-template-columns: 1fr; }
  .checkbox-grid { grid-template-columns: 1fr; }
  .nav { display: none; }
  .header__clock { font-size: 0.78rem; padding: 6px 10px; }
}
@media (max-width: 768px) {
  .hero { padding: 110px 0 80px; min-height: auto; }
  .hero__usp { grid-template-columns: 1fr; gap: 20px; }
  .calc-config, .calc-summary, .form-wrap { padding: 24px 18px; }
  .adv-grid { grid-template-columns: 1fr; }
  .block-section { padding: 64px 0; }
  .summary__price { font-size: 2.2rem; }
  .calc-summary { position: sticky; bottom: 90px; top: auto; box-shadow: 0 -10px 40px rgba(0,0,0,0.6); }
  .header__radio { display: flex; }
  .radio-volume { display: none; }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
</head>
<body data-api="https://script.google.com/macros/s/AKfycbxBw2JVS0cuhqKP4atz8ZrCRDSn432rp59SwUsGptRxOgTl192W_6Rs7XeXR_4zndAL/exec">

<header class="header" id="header">
  <div class="container header__inner">
    <a href="#" class="brand">VOLT <span>BOOST</span></a>
    <nav class="nav">
      <a href="#tires">Шиномонтаж</a>
      <a href="#road">Выезд</a>
      <a href="#storage">Хранение</a>
      <a href="#sto">СТО</a>
      <a href="#parts">Запчасти</a>
      <a href="#contacts">Контакты</a>
    </nav>
    <div class="header__right">
      <div class="header__clock" id="uralClock">--:--:--</div>
      <div class="radio-group" id="radioGroup">
        <button class="header__radio" id="radioBtn" aria-label="Радио Рекорд" title="Радио Рекорд">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/></svg>
        </button>
        <div class="radio-eq"><span></span><span></span><span></span></div>
        <div class="radio-volume" id="radioVolume">
          <input type="range" id="volumeSlider" min="0" max="100" value="70" aria-label="Громкость">
        </div>
      </div>
      <a href="tel:+79222875789" class="header__phone">+7 (922) 287-57-89</a>
    </div>
  </div>
</header>

<div class="post-status" id="postStatus" aria-live="polite">Проверяем статус...</div>

<div class="sticky-call">
  <a href="tel:+79222875789" class="btn btn--primary">Позвонить</a>
  <a href="#tires" class="btn btn--ghost">Записаться</a>
</div>

<section class="hero">
  <div class="hero__grid"></div>
  <div class="container">
    <div class="hero__content">
      <div class="hero__kicker">VOLT BOOST · шиномонтаж · выезд · СТО · запчасти</div>
      <h1>Шиномонтаж, выезд, СТО и запчасти <span>без очередей</span></h1>
      <p class="hero__desc">Современное оборудование, бережное отношение к дискам, выездной шиномонтаж 24/7, замена масла, ремонт ходовой и подбор запчастей по VIN.</p>
      <div class="season-alert" id="seasonAlert" style="display:none;">
        <span class="season-alert__icon" id="seasonAlertIcon">📅</span>
        <span id="seasonAlertText"></span>
      </div>
      <div class="weather-widget" id="weatherWidget" style="display:none;">
        <div class="weather-widget__main">
          <span class="weather-widget__icon" id="weatherIcon">❄️</span>
          <div>
            <div class="weather-widget__temp" id="weatherTemp">--°</div>
            <div class="weather-widget__desc" id="weatherDesc">Загрузка...</div>
          </div>
        </div>
        <div class="weather-widget__advice" id="weatherAdvice"></div>
      </div>
      <div class="hero__actions">
        <a href="#tires" class="btn btn--primary btn--lg">Шиномонтаж</a>
        <a href="#road" class="btn btn--ghost btn--lg">Вызвать на дорогу</a>
      </div>
      <div class="hero__usp">
        <div><div class="usp__val">Шины · Выезд · СТО · Запчасти</div><div class="usp__label">Один сервис</div></div>
        <div><div class="usp__val">ТВ · Wi-Fi · кофе · PS4</div><div class="usp__label">Зона ожидания</div></div>
        <div><div class="usp__val">6 <span>мес</span></div><div class="usp__label">Гарантия на работы</div></div>
      </div>
    </div>
  </div>
</section>

<!-- ШИНЫ -->
<section class="block-section" id="tires">
  <div class="container">
    <div class="block-head reveal">
      <span class="block-head__tag">Шиномонтаж</span>
      <h2>Соберите свой заказ</h2>
      <p>Цены за комплект 4 колеса. Сезон +20% включается автоматически в пик.</p>
    </div>
    <div class="calc-layout">
      <div class="calc-config reveal-left">
        <div class="calc-group">
          <div class="calc-group__label"><b>01</b> Тип шин</div>
          <div class="pills" id="tireType">
            <button class="pill active" data-type="tubeless" aria-pressed="true">Без камер</button>
            <button class="pill" data-type="camera" aria-pressed="false">С камерами</button>
            <button class="pill" data-type="sensor" aria-pressed="false">С датчиками</button>
            <button class="pill" data-type="runflat" aria-pressed="false">RunFlat / &lt;45%</button>
          </div>
        </div>
        <div class="calc-group">
          <div class="calc-group__label"><b>02</b> Радиус колеса</div>
          <div class="pills" id="wheelRadius">
            <button class="pill" data-r="12" aria-pressed="false">R12</button><button class="pill" data-r="13" aria-pressed="false">R13</button>
            <button class="pill" data-r="14" aria-pressed="false">R14</button><button class="pill" data-r="15" aria-pressed="false">R15</button>
            <button class="pill active" data-r="16" aria-pressed="true">R16</button><button class="pill" data-r="17" aria-pressed="false">R17</button>
            <button class="pill" data-r="18" aria-pressed="false">R18</button><button class="pill" data-r="19" aria-pressed="false">R19</button>
            <button class="pill" data-r="20" aria-pressed="false">R20</button><button class="pill" data-r="21" aria-pressed="false">R21</button>
            <button class="pill" data-r="22" aria-pressed="false">R22</button><button class="pill" data-r="23" aria-pressed="false">R23</button>
            <button class="pill" data-r="24" aria-pressed="false">R24</button>
          </div>
        </div>
        <div class="calc-group">
          <div class="calc-group__label"><b>03</b> Количество колёс</div>
          <div class="qty-input">
            <button type="button" id="calcQtyMinus" aria-label="Уменьшить">−</button>
            <input type="number" id="calcQty" min="1" max="8" value="4">
            <button type="button" id="calcQtyPlus" aria-label="Увеличить">+</button>
          </div>
        </div>
        <div class="calc-group">
          <div class="calc-group__label"><b>04</b> Сезонность</div>
          <div class="toggle-row" style="cursor:default;">
            <div class="toggle-row__text">
              <b>Сезонная наценка +20%</b>
              <span id="seasonInfo">Проверяем сезон...</span>
            </div>
            <div class="toggle-switch" id="seasonIndicator"></div>
          </div>
        </div>
        <div class="calc-group">
          <div class="calc-group__label"><b>05</b> Срочность</div>
          <div class="toggle-row" id="urgencyToggle" role="switch" tabindex="0" aria-checked="false" aria-label="Срочный заказ">
            <div class="toggle-row__text"><b>Срочный заказ</b><span>+100% к стоимости, но не менее 5 000 ₽</span></div>
            <div class="toggle-switch"></div>
          </div>
        </div>
      </div>
      <aside class="calc-summary reveal-right">
        <div class="summary__tag">Итоговая стоимость</div>
        <div id="seasonBadge" class="summary__badge" style="display:none;">Сезон +20%</div>
        <div class="summary__price" id="summaryPrice" aria-live="polite">0 ₽</div>
        <div class="summary__sub" id="summarySub">Загрузка...</div>
        <ul class="summary__list" id="summaryList"></ul>
        <label class="cross-sell">
          <input type="checkbox" id="crossStorage">
          <span class="cross-sell__text"><b>+ хранение шин</b> — 1 000 ₽/мес за комплект</span>
        </label>
        <button class="btn btn--primary btn--block btn--lg" id="bookBtn" style="margin-top:16px;">Записаться по этой цене</button>
        <div class="summary__pay"><span>Наличные</span><span>Карта</span><span>СБП</span></div>
      </aside>
    </div>
  </div>
</section>

<!-- ПРАЙС -->
<section class="block-section block-section--soft" id="prices">
  <div class="container">
    <div class="block-head reveal">
      <span class="block-head__tag">Прайс</span>
      <h2>Цены на шиномонтаж</h2>
      <p>Расценки за комплект 4 колеса. Средние цены по Новому Уренгою + 500 ₽.</p>
    </div>
    <div class="price-wrap reveal-zoom">
      <table class="price-table" id="priceTable">
        <thead><tr><th>Услуга (за 4 колеса)</th><th>R12</th><th>R13</th><th>R14</th><th>R15</th><th>R16</th><th>R17</th><th>R18</th><th>R19</th><th>R20</th><th>R21</th><th>R22</th><th>R23</th><th>R24</th></tr></thead>
        <tbody></tbody>
      </table>
    </div>
  </div>
</section>

<!-- ВЫЕЗД -->
<section class="block-section" id="road">
  <div class="container">
    <div class="block-head reveal">
      <span class="block-head__tag">Выездной шиномонтаж</span>
      <h2>Помощь на дороге 24/7</h2>
      <p>Выезд 3 000 ₽ + работа. За городом + 30 ₽/км. Прокол — 2 500 ₽ фиксом (включая выезд).</p>
    </div>
    <div class="calc-layout">
      <div class="calc-config reveal-left">
        <div class="calc-group">
          <div class="calc-group__label"><b>01</b> Что случилось?</div>
          <div class="checklist" id="roadServices">
            <div class="check-item on" data-service="puncture" role="checkbox" tabindex="0" aria-checked="true"><div class="check-box"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><path d="M5 12l5 5L20 7"/></svg></div><div class="check-item__body"><div class="check-item__title">Прокол колеса — ремонт на месте</div><div class="check-item__sub">Фикс, включая выезд</div></div><div class="check-item__price">2 500 ₽</div></div>
            <div class="check-item" data-service="spare" role="checkbox" tabindex="0" aria-checked="false"><div class="check-box"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><path d="M5 12l5 5L20 7"/></svg></div><div class="check-item__body"><div class="check-item__title">Замена на запаску</div></div><div class="check-item__price">500 ₽</div></div>
            <div class="check-item" data-service="pump" role="checkbox" tabindex="0" aria-checked="false"><div class="check-box"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><path d="M5 12l5 5L20 7"/></svg></div><div class="check-item__body"><div class="check-item__title">Подкачка шин</div></div><div class="check-item__price">300 ₽</div></div>
            <div class="check-item" data-service="battery" role="checkbox" tabindex="0" aria-checked="false"><div class="check-box"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><path d="M5 12l5 5L20 7"/></svg></div><div class="check-item__body"><div class="check-item__title">Сел аккумулятор — прикурим</div></div><div class="check-item__price">500 ₽</div></div>
            <div class="check-item" data-service="fuel" role="checkbox" tabindex="0" aria-checked="false"><div class="check-box"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><path d="M5 12l5 5L20 7"/></svg></div><div class="check-item__body"><div class="check-item__title">Закончился бензин</div></div><div class="check-item__price">700 ₽</div></div>
            <div class="check-item" data-service="accident" role="checkbox" tabindex="0" aria-checked="false"><div class="check-box"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><path d="M5 12l5 5L20 7"/></svg></div><div class="check-item__body"><div class="check-item__title">ДТП — снять колесо</div></div><div class="check-item__price">1 000 ₽</div></div>
            <div class="check-item" data-service="warm" role="checkbox" tabindex="0" aria-checked="false"><div class="check-box"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><path d="M5 12l5 5L20 7"/></svg></div><div class="check-item__body"><div class="check-item__title">Отогрев зимой</div></div><div class="check-item__price">по договорённости</div></div>
          </div>
        </div>
        <div class="calc-group">
          <div class="calc-group__label"><b>02</b> Где вы находитесь?</div>
          <div class="field">
            <input type="text" id="roadLocation" placeholder="Например: трасса Новый Уренгой — Коротчаево, 15 км">
            <span class="hint">В городе — выезд 3 000 ₽. За городом + 30 ₽/км. Укажите км — посчитаем.</span>
          </div>
        </div>
        <div class="calc-group">
          <div class="calc-group__label"><b>03</b> За городом (км от города)</div>
          <div class="field">
            <input type="number" id="roadKm" min="0" max="500" value="0" placeholder="0">
            <span class="hint">Если вы в городе — оставьте 0.</span>
          </div>
        </div>
      </div>
      <aside class="calc-summary reveal-right">
        <div class="summary__tag">Стоимость выезда</div>
        <div class="summary__badge">Выезд 3 000 ₽ + работа</div>
        <div class="summary__price" id="roadPrice" aria-live="polite">0 ₽</div>
        <div class="summary__sub" id="roadSub">Загрузка...</div>
        <ul class="summary__list" id="roadList"></ul>
        <button class="btn btn--primary btn--block btn--lg" id="roadBookBtn">Вызвать мастера</button>
      </aside>
    </div>
  </div>
</section>

<!-- ХРАНЕНИЕ -->
<section class="block-section block-section--soft" id="storage">
  <div class="container">
    <div class="block-head reveal">
      <span class="block-head__tag">Хранение шин</span>
      <h2>Сезонное хранение</h2>
      <p>Отапливаемый склад. 1 000 ₽ в месяц за комплект из 4 колёс.</p>
    </div>
    <div class="storage-layout">
      <div class="calc-config reveal-left">
        <div class="calc-group">
          <div class="calc-group__label"><b>01</b> Количество колёс</div>
          <div class="qty-input">
            <button type="button" id="storageQtyMinus" aria-label="Уменьшить">−</button>
            <input type="number" id="storageQty" min="1" max="16" value="4">
            <button type="button" id="storageQtyPlus" aria-label="Увеличить">+</button>
          </div>
          <div class="qty-hint">1 000 ₽ / мес за 4 колеса. Для 1–3 колёс — 250 ₽ / мес за колесо.</div>
        </div>
        <div class="calc-group">
          <div class="calc-group__label"><b>02</b> Срок хранения</div>
          <div class="pills" id="storageMonths">
            <button class="pill" data-months="3" aria-pressed="false">3 месяца</button>
            <button class="pill active" data-months="6" aria-pressed="true">6 месяцев</button>
            <button class="pill" data-months="9" aria-pressed="false">9 месяцев</button>
            <button class="pill" data-months="12" aria-pressed="false">12 месяцев</button>
          </div>
        </div>
      </div>
      <aside class="calc-summary reveal-right">
        <div class="summary__tag">Стоимость хранения</div>
        <div class="summary__price" id="storagePrice" aria-live="polite">0 ₽</div>
        <div class="summary__sub" id="storageSub">Загрузка...</div>
        <ul class="summary__list" id="storageList"></ul>
        <button class="btn btn--primary btn--block btn--lg" id="storageBookBtn">Забронировать место</button>
      </aside>
    </div>
  </div>
</section>

<!-- СТО -->
<section class="block-section" id="sto">
  <div class="container">
    <div class="block-head reveal">
      <span class="block-head__tag">СТО</span>
      <h2>Ремонт и обслуживание</h2>
      <p>Опишите проблему — мастер перезвонит и назовёт стоимость после диагностики.</p>
    </div>
    <div class="form-wrap reveal-zoom">
      <form id="stoForm">
        <div class="field">
          <label>Что беспокоит?</label>
          <div class="checkbox-grid" id="stoNodes">
            <label class="checkbox-item"><input type="checkbox" value="Двигатель"> Двигатель</label>
            <label class="checkbox-item"><input type="checkbox" value="Ходовая"> Ходовая</label>
            <label class="checkbox-item"><input type="checkbox" value="Тормоза"> Тормоза</label>
            <label class="checkbox-item"><input type="checkbox" value="Жидкости"> Жидкости</label>
            <label class="checkbox-item"><input type="checkbox" value="Кондиционер"> Кондиционер</label>
            <label class="checkbox-item"><input type="checkbox" value="Электрика"> Электрика</label>
          </div>
        </div>
        <div class="field"><label>Опишите проблему</label><textarea id="stoProblem" placeholder="Например: стук в передней подвеске"></textarea></div>
        <div class="form-grid">
          <div class="field"><label>Имя *</label><input type="text" id="stoName" required></div>
          <div class="field"><label>Телефон *</label><input type="tel" id="stoPhone" required pattern="[\+\d\s\(\)-]{10,20}"></div>
          <div class="field"><label>Дата визита</label><input type="date" id="stoDate"></div>
          <div class="field">
            <label>Удобное время</label>
            <div class="time-grid" id="stoTimeGrid"></div>
          </div>
        </div>
        <label class="consent"><input type="checkbox" required><span>Согласен с политикой обработки персональных данных</span></label>
        <button type="submit" class="btn btn--primary btn--lg">Записаться на СТО</button>
        <div class="form-msg" id="stoMsg" role="status"></div>
      </form>
    </div>
  </div>
</section>

<!-- ЗАПЧАСТИ -->
<section class="block-section block-section--soft" id="parts">
  <div class="container">
    <div class="block-head reveal">
      <span class="block-head__tag">Запчасти</span>
      <h2>Заказ автозапчастей</h2>
      <p>Подберём и привезём. Для точного подбора нужен VIN.</p>
    </div>
    <div class="form-wrap reveal-zoom">
      <form id="partsForm">
        <div class="form-grid">
          <div class="field field--full" id="vinField">
            <label>VIN номер *</label>
            <input type="text" id="partsVin" required placeholder="17 символов" style="text-transform: uppercase;">
            <span class="hint">Без VIN подбор будет неточным.</span>
            <span class="error-text">VIN должен содержать ровно 17 символов (без I, O, Q)</span>
          </div>
          <div class="field"><label>Марка и модель</label><input type="text" id="partsModel"></div>
          <div class="field"><label>Год выпуска</label><input type="number" id="partsYear" min="1990" max="2027"></div>
          <div class="field field--full"><label>Что нужно *</label><textarea id="partsWhat" required placeholder="Например: передние тормозные колодки"></textarea></div>
          <div class="field"><label>Имя *</label><input type="text" id="partsName" required></div>
          <div class="field"><label>Телефон *</label><input type="tel" id="partsPhone" required pattern="[\+\d\s\(\)-]{10,20}"></div>
        </div>
        <label class="consent"><input type="checkbox" required><span>Согласен с политикой обработки персональных данных</span></label>
        <button type="submit" class="btn btn--primary btn--lg">Отправить заявку</button>
        <div class="form-msg" id="partsMsg" role="status"></div>
      </form>
    </div>
  </div>
</section>

<!-- FAQ -->
<section class="block-section" id="faq">
  <div class="container">
    <div class="block-head reveal"><span class="block-head__tag">FAQ</span><h2>Частые вопросы</h2></div>
    <div class="faq reveal">
      <div class="faq-item"><button class="faq-q">Сколько занимает шиномонтаж?</button><div class="faq-a">Комплект 4 колеса — обычно 40–60 минут. Если срочно — предупредите, сделаем быстрее.</div></div>
      <div class="faq-item"><button class="faq-q">Работаете с RunFlat и низким профилем?</button><div class="faq-a">Да, есть оборудование для жёсткого борта. Профиль 35–45 — с наценкой, потому что сложнее.</div></div>
      <div class="faq-item"><button class="faq-q">Можно приехать с ребёнком?</button><div class="faq-a">Да, в зоне ожидания есть PlayStation, телевизор, чай и кофе.</div></div>
      <div class="faq-item"><button class="faq-q">Оплата картой есть?</button><div class="faq-a">Да: наличные, карта, СБП. Для юрлиц — счёт и закрывающие документы.</div></div>
      <div class="faq-item"><button class="faq-q">Даёте гарантию?</button><div class="faq-a">6 месяцев на монтаж и балансировку. Если что-то не так — переделаем бесплатно.</div></div>
      <div class="faq-item"><button class="faq-q">Работаете с юрлицами и ИП?</button><div class="faq-a">Да, заключаем договоры, работаем с юрлицами, ИП и самозанятыми. Отсрочка, счёт, акты.</div></div>
    </div>
  </div>
</section>

<!-- ЛОЯЛЬНОСТЬ, ЮРЛИЦА, СЕРТИФИКАТ, ПАРТНЁРЫ, РАБОТА -->
<section class="block-section block-section--soft" id="extras">
  <div class="container">
    <div class="reveal" style="margin-bottom:32px">
      <div class="loyalty">
        <h3>Программа лояльности</h3>
        <p>Каждое 4-е переобувание — балансировка в подарок. Скидка 10% при записи вдвоём. Приведи друга — скидка 10% обоим.</p>
      </div>
    </div>
    <div class="reveal" style="margin-bottom:32px">
      <div class="legal-block">
        <h3>Работаем с юридическими лицами, ИП и самозанятыми</h3>
        <ul class="legal-list">
          <li>Заключаем договоры на обслуживание автопарка</li>
          <li>Выставляем счёт и предоставляем закрывающие документы</li>
          <li>Работаем с отсрочкой платежа для постоянных клиентов</li>
          <li>Обслуживаем корпоративные автомобили по заявке</li>
          <li>Подбор запчастей по VIN с гарантией</li>
        </ul>
        <div style="margin-top:20px"><a href="#contacts" class="btn btn--primary">Обсудить сотрудничество</a></div>
      </div>
    </div>
    <div class="reveal" style="margin-bottom:32px">
      <div class="cert">
        <div>
          <h3>Подарите переобувку</h3>
          <p>Сертификат на любую сумму — от 2 000 ₽. Отличный подарок к сезону.</p>
        </div>
        <a href="#contacts" class="btn btn--lg">Заказать сертификат</a>
      </div>
    </div>
    <div class="reveal" style="margin-bottom:32px">
      <div class="job-block">
        <h3>Работа у нас</h3>
        <p>Ищем шиномонтажников и мастеров СТО. Стабильная загрузка, современное оборудование, выплаты без задержек. Звоните — обсудим условия.</p>
        <div class="job-contact">
          <a href="tel:+79222875789" class="job-phone">+7 (922) 287-57-89</a>
          <a href="tel:+79222875789" class="btn btn--primary">Позвонить</a>
        </div>
      </div>
    </div>
    <div class="reveal">
      <h3 style="margin-bottom:20px;font-size:1.2rem;text-transform:uppercase">Партнёры</h3>
      <div class="partners">
        <span class="partner-logo">Кофейня рядом</span>
        <span class="partner-logo">Автомойка</span>
        <span class="partner-logo">Автосалон</span>
        <span class="partner-logo">Страховая</span>
      </div>
    </div>
  </div>
</section>

<!-- ОТЗЫВЫ -->
<section class="block-section" id="reviews">
  <div class="container">
    <div class="block-head reveal"><span class="block-head__tag">Отзывы</span><h2>Что говорят клиенты</h2></div>
    <div class="reviews-rating reveal">
      <div class="reviews-rating__num">4.9</div>
      <div><div class="review-card__stars">★★★★★</div><div class="reviews-rating__label">Средняя оценка на Яндекс.Картах и 2ГИС</div></div>
    </div>
    <div class="reviews-grid">
      <div class="review-card reveal"><div class="review-card__head"><div><div class="review-card__name">Алексей М.</div><div class="review-card__source">Яндекс.Карты</div></div></div><div class="review-card__stars">★★★★★</div><p class="review-card__text">Приехал на R20, боялся за литые диски. Всё аккуратно, без единой царапины.</p></div>
      <div class="review-card reveal"><div class="review-card__head"><div><div class="review-card__name">Марина К.</div><div class="review-card__source">2ГИС</div></div></div><div class="review-card__stars">★★★★★</div><p class="review-card__text">Записалась онлайн, приехала — сразу взяли. Балансировка отличная, вибрация ушла.</p></div>
      <div class="review-card reveal"><div class="review-card__head"><div><div class="review-card__name">Сергей П.</div><div class="review-card__source">Яндекс.Карты</div></div></div><div class="review-card__stars">★★★★★</div><p class="review-card__text">Вызывал выездной на трассе — приехали за 40 минут, заклеили прокол.</p></div>
    </div>
    <div class="reviews-actions reveal">
      <a href="https://yandex.ru/maps" target="_blank" class="btn btn--ghost">Читать все на Яндекс.Картах</a>
      <a href="https://2gis.ru/n_urengoy/search/%D0%B2%D0%BE%D0%BB%D1%8C%D1%82%20%D0%B1%D1%83%D1%81%D1%82%20/firm/70000001110132905/76.575229%2C66.069059" target="_blank" class="btn btn--ghost">Мы на 2ГИС</a>
    </div>
  </div>
</section>

<!-- ЗОНА ОЖИДАНИЯ -->
<section class="block-section block-section--soft" id="lounge">
  <div class="container">
    <div class="block-head reveal"><span class="block-head__tag">Зона ожидания</span><h2>Пока мы работаем — вы отдыхаете</h2></div>
    <div class="adv-grid">
      <div class="adv-card reveal"><div class="adv-card__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="7" width="20" height="14" rx="2"/><path d="M17 2l5 5M7 2L2 7"/></svg></div><h3>Телевизор</h3><p>Новости и спорт.</p></div>
      <div class="adv-card reveal"><div class="adv-card__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 8h1a4 4 0 010 8h-1M2 8h16v9a4 4 0 01-4 4H6a4 4 0 01-4-4V8z"/></svg></div><h3>Чай и кофе</h3><p>Бесплатно.</p></div>
      <div class="adv-card reveal"><div class="adv-card__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12.55a11 11 0 0114.08 0M1.42 9a16 16 0 0121.16 0M8.53 16.11a6 6 0 016.95 0M12 20h.01"/></svg></div><h3>Wi-Fi</h3><p>Быстрый интернет.</p></div>
      <div class="adv-card reveal"><div class="adv-card__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 18v-6a4 4 0 014-4h8a4 4 0 014 4v6M2 18h20M6 18v3M18 18v3"/></svg></div><h3>Диван</h3><p>Мягкая зона отдыха.</p></div>
      <div class="adv-card reveal"><div class="adv-card__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="6" width="20" height="12" rx="3"/><path d="M6 12h4M8 10v4M15 11h.01M18 13h.01"/></svg></div><h3>PlayStation 4</h3><p>2 геймпада.</p></div>
    </div>
  </div>
</section>

<!-- КАРТА -->
<section class="block-section" id="map">
  <div class="container">
    <div class="block-head reveal">
      <span class="block-head__tag">Как проехать</span>
      <h2>Мы на Таёжной, 137, пом. 55</h2>
      <p>Ориентиры: база дальнобойщиков, УТТ и СТ «Газпром добыча Ямбург», АЗС «Нефто» на Таёжной — в сторону аэропорта. Большие синие ворота.</p>
    </div>
    <div class="map-box reveal-zoom">
      <iframe src="https://yandex.ru/map-widget/v1/?ll=76.575229%2C66.069059&z=17&pt=76.575229,66.069059,pm2rdm" width="100%" height="100%" frameborder="0"></iframe>
    </div>
  </div>
</section>

<!-- КОНТАКТЫ -->
<section class="block-section block-section--soft" id="contacts">
  <div class="container">
    <div class="block-head reveal"><span class="block-head__tag">Контакты</span><h2>Ждём вас</h2></div>
    <div class="contacts-grid">
      <div class="reveal-left">
        <div class="contact-list">
          <div class="contact-item"><small>Адрес</small><strong>г. Новый Уренгой, ул. Таёжная, 137, пом. 55</strong></div>
          <div class="contact-item"><small>Телефон</small><strong><a href="tel:+79222875789">+7 (922) 287-57-89</a></strong></div>
          <div class="contact-item"><small>График (будни)</small><strong>18:00 — 22:00</strong></div>
          <div class="contact-item"><small>График (выходные)</small><strong>09:00 — 22:00</strong></div>
          <div class="contact-item"><small>Ориентиры</small><strong>База дальнобойщиков, УТТ и СТ «Газпром добыча Ямбург», АЗС «Нефто» — в сторону аэропорта</strong></div>
        </div>
        <div class="socials">
          <a href="#" aria-label="VK"><svg viewBox="0 0 24 24"><path d="M13.16 18.99c.61 0 .86-.41.85-.92-.03-1.92.71-2.95 2.06-1.6 1.49 1.49 1.8 2.52 3.6 2.52h3.2c.81 0 1.13-.26 1.13-.67 0-.86-1.42-2.39-2.63-3.5-1.69-1.57-1.77-1.6-.31-3.49 1.8-2.34 4.16-5.34 2.07-5.34h-3.98c-.77 0-.83.44-1.1 1.08-1 2.35-2.89 5.39-3.6 4.92-.75-.49-.41-2.41-.35-5.26.02-.75.01-1.27-1.14-1.54-.63-.15-1.24-.2-1.81-.2-2.27 0-3.84.95-2.95 1.12 1.57.29 1.42 3.69 1.05 5.16-.64 2.56-3.04-2.02-4.04-4.31-.24-.55-.32-.97-1.18-.97H2.97c-.82 0-.98.39-.98.84 0 .86 1.14 3.79 2.06 5.24C5.4 15.32 8.07 18.99 13.16 18.99z"/></svg></a>
          <a href="#" aria-label="Telegram"><svg viewBox="0 0 24 24"><path d="M9.04 15.47 8.82 18.7c.36 0 .52-.16.71-.35l1.71-1.64 3.55 2.6c.65.36 1.12.17 1.29-.6l2.34-10.96c.21-.97-.35-1.35-.99-1.12L3.6 11.18c-.95.37-.94.9-.17 1.14l3.98 1.24 9.24-5.82c.43-.26.83-.12.5.14l-7.6 6.87z"/></svg></a>
          <a href="#" aria-label="WhatsApp"><svg viewBox="0 0 24 24"><path d="M17.6 6.32A7.85 7.85 0 0 0 12 4a7.94 7.94 0 0 0-6.9 11.9L4 20l4.2-1.1A7.9 7.9 0 0 0 12 19.9a7.94 7.94 0 0 0 5.6-13.58zM12 18.5a6.6 6.6 0 0 1-3.36-.92l-.24-.14-2.5.65.67-2.43-.16-.25A6.6 6.6 0 1 1 12 18.5z"/></svg></a>
        </div>
        <div class="pay-methods">
          <div class="pay-method">💵 Наличные</div>
          <div class="pay-method">💳 Карта</div>
          <div class="pay-method">📱 СБП</div>
          <div class="pay-method">🧾 Счёт для юрлиц</div>
        </div>
        <div style="margin-top:16px">
          <a href="https://2gis.ru/n_urengoy/search/%D0%B2%D0%BE%D0%BB%D1%8C%D1%82%20%D0%B1%D1%83%D1%81%D1%82%20/firm/70000001110132905/76.575229%2C66.069059" target="_blank" class="btn btn--ghost">Мы на 2ГИС</a>
        </div>
      </div>
      <form class="form-wrap reveal-right" id="leadForm" style="padding:32px">
        <h3 style="margin-bottom:16px;text-transform:uppercase">Оставить заявку</h3>
        <div class="field"><input type="text" id="userName" placeholder="Имя" required></div>
        <div class="field"><input type="tel" id="userPhone" placeholder="Телефон" required pattern="[\+\d\s\(\)-]{10,20}"></div>
        <div class="field"><input type="text" id="userCar" placeholder="Расчёт стоимости" readonly></div>
        <label class="consent"><input type="checkbox" required><span>Согласен с политикой обработки данных</span></label>
        <button type="submit" class="btn btn--primary btn--block">Записаться</button>
        <div class="form-msg" id="formMsg" role="status"></div>
      </form>
    </div>
  </div>
</section>

<footer class="footer">
  <div class="container footer__inner">
    <span>© 2026 VOLT BOOST · Новый Уренгой, Таёжная 137, пом. 55</span>
    <span>Шиномонтаж, выезд, СТО и запчасти в ЯНАО</span>
  </div>
</footer>

<!-- МОДАЛКА -->
<div class="modal" id="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle" aria-hidden="true">
  <div class="modal__box">
    <button class="modal__close" id="modalClose" aria-label="Закрыть">✕</button>
    <h3 id="modalTitle">Записаться по этой цене</h3>
    <p>Перезвоним в течение 5 минут. Скидка 5% за онлайн-запись.</p>
    <div class="modal__discount" id="modalDiscount">✅ Скидка 5% применена</div>
    <div class="modal__summary" id="modalSummary"></div>
    <form id="modalForm">
      <div class="field"><input type="text" id="modalName" placeholder="Имя" required></div>
      <div class="field"><input type="tel" id="modalPhone" placeholder="Телефон" required pattern="[\+\d\s\(\)-]{10,20}"></div>
      <div class="field"><label>Дата</label><input type="date" id="modalDate" required></div>
      <div class="field">
        <label>Время</label>
        <div class="time-grid" id="timeGrid"></div>
        <div class="time-hint">Оранжевые — свободно, серые — занято или прошло.</div>
      </div>
      <button type="submit" class="btn btn--primary btn--block">Отправить</button>
      <div class="form-msg" id="modalMsg" role="status"></div>
    </form>
  </div>
</div>

<audio id="radioAudio" preload="none"></audio>

<script>
'use strict';

/* ============ КОНФИГ ============ */
const API_URL = document.body.dataset.api || 'https://script.google.com/macros/s/AKfycbxBw2JVS0cuhqKP4atz8ZrCRDSn432rp59SwUsGptRxOgTl192W_6Rs7XeXR_4zndAL/exec';
const TZ = 'Asia/Yekaterinburg';
const WORK_START = 18, WORK_END = 22, DAYS_AHEAD_MAX = 365;
const FETCH_TIMEOUT = 8000;
const QUEUE_KEY = 'vb_queue_v1';

const SEASON_CONFIG = {
  months: [5, 6, 7, 9, 10, 11],
  startMonths: [5, 9],
  surcharge: 0.2,
  names: { summer: 'Летний пик (май–июль)', winter: 'Зимний пик (сентябрь–ноябрь)' }
};

const PRICES = {
  tubeless: { 12: 2800, 13: 2800, 14: 2800, 15: 3300, 16: 3300, 17: 3700, 18: 4100, 19: 4600, 20: 5000, 21: 5400, 22: 5900, 23: 6400, 24: 6900 },
  camera:   { 12: 3000, 13: 3000, 14: 3000, 15: 3500, 16: 3500, 17: 3900, 18: 4300, 19: 4800, 20: 5300, 21: 5700, 22: 6200, 23: 6700, 24: 7200 },
  sensor:   { 12: 3000, 13: 3000, 14: 3000, 15: 3500, 16: 3500, 17: 3900, 18: 4300, 19: 4800, 20: 5300, 21: 5700, 22: 6200, 23: 6700, 24: 7200 },
  runflat:  { 12: 3000, 13: 3000, 14: 3000, 15: 3700, 16: 3700, 17: 4300, 18: 4900, 19: 5300, 20: 5700, 21: 6100, 22: 6600, 23: 7100, 24: 7600 }
};

const ROAD = {
  travelFee: 3000,
  perKm: 30,
  services: {
    puncture: { label: 'Прокол колеса — ремонт на месте', price: 2500, includesTravel: true },
    spare:    { label: 'Замена на запаску', price: 500, includesTravel: false },
    pump:     { label: 'Подкачка шин', price: 300, includesTravel: false },
    battery:  { label: 'Сел аккумулятор — прикурим', price: 500, includesTravel: false },
    fuel:     { label: 'Закончился бензин', price: 700, includesTravel: false },
    accident: { label: 'ДТП — снять колесо', price: 1000, includesTravel: false },
    warm:     { label: 'Отогрев зимой', price: 0, includesTravel: false, note: 'по договорённости' }
  }
};

/* ============ УТИЛИТЫ ============ */
function localDateStr(d = new Date()) {
  const y = d.getFullYear();
  const m = String(d.getMonth() + 1).padStart(2, '0');
  const day = String(d.getDate()).padStart(2, '0');
  return `${y}-${m}-${day}`;
}

function pluralWheels(n) {
  const m10 = n % 10, m100 = n % 100;
  if (m10 === 1 && m100 !== 11) return 'колесо';
  if (m10 >= 2 && m10 <= 4 && (m100 < 12 || m100 > 14)) return 'колеса';
  return 'колёс';
}

function isPastSlot(date, time) {
  const [h, m] = time.split(':').map(Number);
  const slotDate = new Date(date + 'T' + String(h).padStart(2, '0') + ':' + String(m).padStart(2, '0') + ':00');
  return slotDate.getTime() < Date.now();
}

/* ============ СЕЗОН ============ */
function getSeasonInfo() {
  const now = new Date();
  const m = now.getMonth() + 1;
  const d = now.getDate();
  const isActive = SEASON_CONFIG.months.includes(m);
  let nextStart = null;
  for (const sm of SEASON_CONFIG.startMonths) {
    let year = now.getFullYear();
    if (sm < m || (sm === m && d > 1)) year++;
    const start = new Date(year, sm - 1, 1);
    if (!nextStart || start < nextStart) nextStart = start;
  }
  let daysToStart = null;
  if (nextStart) daysToStart = Math.ceil((nextStart - now) / (86400000));
  let currentSeasonName = '';
  if (isActive) {
    if ([5, 6, 7].includes(m)) currentSeasonName = SEASON_CONFIG.names.summer;
    if ([9, 10, 11].includes(m)) currentSeasonName = SEASON_CONFIG.names.winter;
  }
  return { isActive, nextStart, daysToStart, month: m, day: d, currentSeasonName };
}
const SEASON = getSeasonInfo().isActive;

function updateSeasonAlert() {
  const el = document.getElementById('seasonAlert');
  const icon = document.getElementById('seasonAlertIcon');
  const text = document.getElementById('seasonAlertText');
  if (!el) return;
  const info = getSeasonInfo();
  el.className = 'season-alert';
  el.style.display = 'flex';
  if (info.isActive) {
    el.classList.add('season-alert--active');
    icon.textContent = '🔥';
    text.innerHTML = `<b>Сезон +20% активен</b> (${info.currentSeasonName}). Цены повышены — записывайтесь, чтобы не ждать в очереди.`;
  } else if (info.daysToStart !== null && info.daysToStart <= 7 && info.daysToStart >= 0) {
    el.classList.add('season-alert--soon');
    icon.textContent = '⚠️';
    const dateStr = info.nextStart.toLocaleDateString('ru-RU', { day: 'numeric', month: 'long' });
    text.innerHTML = `<b>С ${dateStr} наценка +20%.</b> Осталось ${info.daysToStart} дн. — успейте записаться по старой цене!`;
  } else if (info.daysToStart !== null) {
    el.classList.add('season-alert--calm');
    icon.textContent = '📅';
    const dateStr = info.nextStart.toLocaleDateString('ru-RU', { day: 'numeric', month: 'long' });
    text.innerHTML = `Сезонная наценка +20% начнётся <b>${dateStr}</b>. Запишитесь заранее — цены вырастут.`;
  } else {
    el.classList.add('season-alert--calm');
    icon.textContent = '📅';
    text.innerHTML = 'Сезонная наценка +20% действует в мае–июле и сентябре–ноябре.';
  }
}

/* ============ ЧАСЫ ============ */
function updateClock() {
  document.getElementById('uralClock').textContent = new Date().toLocaleTimeString('ru-RU', { timeZone: TZ, hour: '2-digit', minute: '2-digit', second: '2-digit', hour12: false });
}

/* ============ ПОГОДА ============ */
async function loadWeatherAndAdvice() {
  const widget = document.getElementById('weatherWidget');
  if (!widget) return;
  try {
    const url = 'https://api.open-meteo.com/v1/forecast?latitude=66.084&longitude=76.681&current=temperature_2m,apparent_temperature,precipitation,weather_code,wind_speed_10m&timezone=Asia%2FYekaterinburg';
    const res = await fetch(url);
    const data = await res.json();
    const cur = data.current;
    const temp = Math.round(cur.temperature_2m);
    const feels = Math.round(cur.apparent_temperature);
    const wind = Math.round(cur.wind_speed_10m);
    const code = cur.weather_code;
    const codes = {
      0:{icon:'☀️',desc:'Ясно'},1:{icon:'🌤️',desc:'Малооблачно'},2:{icon:'⛅',desc:'Переменная облачность'},3:{icon:'☁️',desc:'Пасмурно'},
      45:{icon:'🌫️',desc:'Туман'},48:{icon:'🌫️',desc:'Изморозь'},51:{icon:'🌦️',desc:'Морось'},53:{icon:'🌦️',desc:'Морось'},55:{icon:'🌧️',desc:'Морось'},
      61:{icon:'🌧️',desc:'Дождь'},63:{icon:'🌧️',desc:'Дождь'},65:{icon:'🌧️',desc:'Ливень'},71:{icon:'🌨️',desc:'Снег'},73:{icon:'🌨️',desc:'Снег'},
      75:{icon:'❄️',desc:'Сильный снег'},77:{icon:'❄️',desc:'Снежная крупа'},85:{icon:'🌨️',desc:'Снегопад'},86:{icon:'❄️',desc:'Сильный снегопад'},
      95:{icon:'⛈️',desc:'Гроза'},96:{icon:'⛈️',desc:'Гроза с градом'},99:{icon:'⛈️',desc:'Гроза с градом'}
    };
    const w = codes[code] || {icon:'🌡️',desc:'Погода'};
    document.getElementById('weatherIcon').textContent = w.icon;
    document.getElementById('weatherTemp').textContent = `${temp > 0 ? '+' : ''}${temp}°`;
    document.getElementById('weatherDesc').textContent = `Новый Уренгой · ${w.desc}, ощущается как ${feels > 0 ? '+' : ''}${feels}°, ветер ${wind} м/с`;
    let advice = '';
    const isSevereFrost = temp <= -15;
    const isSnow = [71,73,75,77,85,86].includes(code);
    const isRain = [51,53,55,61,63,65,80,81,82].includes(code);
    const isStrongWind = wind >= 10;
    const isHot = temp >= 25;
    if (isSevereFrost) advice = '🥶 Сильный мороз. Аккумулятор теряет до 40% ёмкости — если машина заводится тяжело, проверьте АКБ.';
    else if (isSnow) advice = '🌨️ Снегопад. Проверьте протектор: остаток менее 4 мм опасен на снежном накате.';
    else if (isRain) advice = '🌧️ Дождь и мокрый асфальт. Проверьте давление в шинах — недокачка ухудшает управляемость.';
    else if (isStrongWind) advice = `💨 Сильный ветер (${wind} м/с). На трассе держите руль крепче, снизьте скорость.`;
    else if (isHot) advice = '🔥 Жара. Зимняя резина на горячем асфальте «плывёт» — тормозной путь растёт.';
    else advice = '✅ Погода спокойная. Хорошее время записаться на шиномонтаж или СТО без спешки.';
    document.getElementById('weatherAdvice').textContent = advice;
    widget.style.display = 'flex';
  } catch (err) {
    console.warn('Погода:', err);
  }
}

/* ============ РАДИО ============ */
const radioGroup = document.getElementById('radioGroup');
const radioBtn = document.getElementById('radioBtn');
const radioAudio = document.getElementById('radioAudio');
const radioVolume = document.getElementById('radioVolume');
const volumeSlider = document.getElementById('volumeSlider');
let radioPlaying = false;
let volumeHideTimeout;
const RADIO_URL = 'https://radiorecord.hostingradio.ru/nashashlyki96.aacp';
radioAudio.volume = 0.7;
volumeSlider.addEventListener('input', () => { radioAudio.volume = volumeSlider.value / 100; });
radioGroup.addEventListener('mouseenter', () => { clearTimeout(volumeHideTimeout); radioVolume.classList.add('visible'); });
radioGroup.addEventListener('mouseleave', () => { volumeHideTimeout = setTimeout(() => radioVolume.classList.remove('visible'), 500); });
radioBtn.addEventListener('click', () => {
  if (radioPlaying) {
    radioAudio.pause();
    radioPlaying = false;
    radioGroup.classList.remove('playing');
    return;
  }
  if (!radioAudio.src) radioAudio.src = RADIO_URL;
  radioAudio.play().then(() => {
    radioPlaying = true;
    radioGroup.classList.add('playing');
    radioVolume.classList.add('visible');
    volumeHideTimeout = setTimeout(() => radioVolume.classList.remove('visible'), 3000);
  }).catch(err => { console.warn(err); alert('Не удалось запустить радио.'); });
});

/* ============ СТАТУС ПОСТА ============ */
let statusRetries = 0;
async function loadPostStatus() {
  const el = document.getElementById('postStatus');
  try {
    const res = await fetch(API_URL, { method: 'GET', cache: 'no-store' });
    const data = await res.json();
    if (!data.ok) throw new Error('not ok');
    if (data.status) {
      if (data.status.free) { el.className = 'post-status'; el.textContent = 'Свободно · ' + (data.status.now || ''); }
      else { el.className = 'post-status busy'; el.textContent = 'Занято до ' + (data.status.busyUntil || 'конца часа'); }
    } else { el.className = 'post-status'; el.textContent = 'Свободно'; }
    statusRetries = 0;
  } catch (err) {
    statusRetries++;
    if (statusRetries < 3) { el.textContent = 'Загрузка статуса...'; setTimeout(loadPostStatus, 2000); }
    else { el.className = 'post-status'; el.textContent = 'Запись открыта'; }
  }
}

/* ============ ПРАЙС-ТАБЛИЦА ============ */
function renderPriceTable() {
  const tbody = document.querySelector('#priceTable tbody');
  if (!tbody) return;
  const radii = [12,13,14,15,16,17,18,19,20,21,22,23,24];
  const rows = [
    { label: 'Без камер', key: 'tubeless' },
    { label: 'С камерами', key: 'camera' },
    { label: 'С датчиками', key: 'sensor' },
    { label: 'RunFlat / <45%', key: 'runflat' }
  ];
  tbody.innerHTML = rows.map(r => `<tr><td>${r.label}</td>${radii.map(rad => `<td>${PRICES[r.key][rad] ?? '—'} ₽</td>`).join('')}</tr>`).join('');
}

/* ============ АНИМАЦИЯ СЧЁТЧИКОВ ============ */
const counters = { tires: 0, storage: 0, road: 0 };
const animIds = { tires: 0, storage: 0, road: 0 };
function animateCount(el, key, target) {
  const start = counters[key] || 0;
  if (start === target) { el.textContent = target.toLocaleString('ru-RU') + ' ₽'; return; }
  const myId = ++animIds[key];
  const t0 = performance.now();
  el.classList.remove('bump');
  void el.offsetWidth;
  el.classList.add('bump');
  function tick(now) {
    if (animIds[key] !== myId) return;
    const prog = Math.min((now - t0) / 400, 1);
    const eased = 1 - Math.pow(1 - prog, 3);
    const cur = Math.round(start + (target - start) * eased);
    el.textContent = cur.toLocaleString('ru-RU') + ' ₽';
    if (prog < 1) requestAnimationFrame(tick);
    else { counters[key] = target; el.classList.remove('bump'); }
  }
  requestAnimationFrame(tick);
}

/* ============ ШИНЫ ============ */
const state = { type: 'tubeless', radius: 16, wheels: 4, urgency: false };
const summaryPrice = document.getElementById('summaryPrice');
const summarySub = document.getElementById('summarySub');
const summaryList = document.getElementById('summaryList');
const seasonBadge = document.getElementById('seasonBadge');
const modalSummary = document.getElementById('modalSummary');
const userCarInput = document.getElementById('userCar');

function typeLabel(t) { return { tubeless: 'Без камер', camera: 'С камерами', sensor: 'С датчиками', runflat: 'RunFlat / <45%' }[t]; }

function calculate() {
  const baseSet = PRICES[state.type][state.radius] || 0;
  const perWheel = baseSet / 4;
  const workTotal = Math.round(perWheel * state.wheels);
  const seasonExtra = SEASON ? Math.round(workTotal * SEASON_CONFIG.surcharge) : 0;
  const urgencyExtra = state.urgency ? Math.max(workTotal, 5000) : 0;
  const total = Math.round(workTotal + seasonExtra + urgencyExtra);
  return { total, breakdown: [
    { label: `${typeLabel(state.type)} R${state.radius} × ${state.wheels} ${pluralWheels(state.wheels)}`, value: workTotal },
    SEASON && { label: `Сезонная наценка +20%`, value: seasonExtra },
    state.urgency && { label: `Срочный заказ (+мин. 5 000 ₽)`, value: urgencyExtra }
  ].filter(Boolean) };
}

function render() {
  const r = calculate();
  animateCount(summaryPrice, 'tires', r.total);
  summarySub.textContent = `${typeLabel(state.type)} · R${state.radius} · ${state.wheels} ${pluralWheels(state.wheels)}${state.wheels === 4 ? ' (комплект)' : ''}`;
  summaryList.innerHTML = r.breakdown.map(i => `<li><span>${i.label}</span><span>${i.value.toLocaleString('ru-RU')} ₽</span></li>`).join('');
  seasonBadge.style.display = SEASON ? 'inline-block' : 'none';
  if (userCarInput) userCarInput.value = `Шины: ${typeLabel(state.type)}, R${state.radius}, ${state.wheels} ${pluralWheels(state.wheels)} — ${r.total.toLocaleString('ru-RU')} ₽`;
}

/* ============ ХРАНЕНИЕ ============ */
const storageState = { wheels: 4, months: 6 };
const storagePriceEl = document.getElementById('storagePrice');
const storageSubEl = document.getElementById('storageSub');
const storageListEl = document.getElementById('storageList');
function calculateStorage() {
  const monthly = storageState.wheels >= 4 ? Math.round((storageState.wheels / 4) * 1000) : storageState.wheels * 250;
  return Math.round(monthly * storageState.months);
}
function renderStorage() {
  const total = calculateStorage();
  animateCount(storagePriceEl, 'storage', total);
  const word = storageState.wheels === 1 ? 'колесо' : storageState.wheels < 5 ? 'колеса' : 'колёс';
  storageSubEl.textContent = `${storageState.wheels} ${word} × ${storageState.months} мес`;
  const monthly = Math.round(total / storageState.months);
  storageListEl.innerHTML = `
    <li><span>Тариф в месяц</span><span>${monthly.toLocaleString('ru-RU')} ₽</span></li>
    <li><span>Колёс</span><span>${storageState.wheels}</span></li>
    <li><span>Срок</span><span>${storageState.months} мес</span></li>
    <li><span>Итого</span><span>${total.toLocaleString('ru-RU')} ₽</span></li>`;
}

/* ============ ВЫЕЗД ============ */
const roadState = { services: { puncture: true, spare: false, pump: false, battery: false, fuel: false, accident: false, warm: false } };
const roadPriceEl = document.getElementById('roadPrice');
const roadSubEl = document.getElementById('roadSub');
const roadListEl = document.getElementById('roadList');
const roadKmInput = document.getElementById('roadKm');

function calculateRoad() {
  let work = 0, travel = ROAD.travelFee;
  const items = [];
  Object.keys(roadState.services).forEach(key => {
    if (!roadState.services[key]) return;
    const s = ROAD.services[key];
    if (s.note) { items.push({ label: s.label, value: null, note: s.note }); return; }
    if (s.includesTravel) { items.push({ label: s.label + ' (включая выезд)', value: s.price }); }
    else { work += s.price; items.push({ label: s.label, value: s.price }); }
  });
  const hasIncludedTravel = Object.keys(roadState.services).some(k => roadState.services[k] && ROAD.services[k].includesTravel);
  if (hasIncludedTravel) travel = 0;
  if (travel > 0) items.push({ label: 'Выезд по городу', value: travel });
  const km = Math.max(0, Number(roadKmInput.value) || 0);
  const kmFee = km * ROAD.perKm;
  if (kmFee > 0) items.push({ label: `За городом (${km} км × 30 ₽)`, value: kmFee });
  const total = items.reduce((sum, i) => sum + (i.value || 0), 0);
  return { total, items };
}
function renderRoad() {
  const r = calculateRoad();
  animateCount(roadPriceEl, 'road', r.total);
  const count = Object.values(roadState.services).filter(Boolean).length;
  roadSubEl.textContent = count ? `${count} ${count === 1 ? 'услуга' : count < 5 ? 'услуги' : 'услуг'}` : 'Выберите услугу';
  roadListEl.innerHTML = r.items.length
    ? r.items.map(i => `<li><span>${i.label}</span><span>${i.value != null ? i.value.toLocaleString('ru-RU') + ' ₽' : i.note}</span></li>`).join('')
    : '<li style="color:var(--muted-2);font-style:italic">Выберите услугу</li>';
}

/* ============ ОБРАБОТЧИКИ ПИЛЮЛЬ ============ */
function bindPillGroup(containerId, onChange) {
  const container = document.getElementById(containerId);
  if (!container) return;
  const pills = container.querySelectorAll('.pill');
  pills.forEach(b => b.addEventListener('click', () => {
    pills.forEach(x => { x.classList.remove('active'); x.setAttribute('aria-pressed', 'false'); });
    b.classList.add('active'); b.setAttribute('aria-pressed', 'true');
    onChange(b);
  }));
}

bindPillGroup('tireType', b => { state.type = b.dataset.type; render(); });
bindPillGroup('wheelRadius', b => { state.radius = Number(b.dataset.r); render(); });
bindPillGroup('storageMonths', b => { storageState.months = Number(b.dataset.months); renderStorage(); });

/* ============ TOGGLE СРОЧНОСТИ ============ */
const urgencyToggle = document.getElementById('urgencyToggle');
function toggleUrgency() {
  urgencyToggle.classList.toggle('on');
  state.urgency = urgencyToggle.classList.contains('on');
  urgencyToggle.setAttribute('aria-checked', String(state.urgency));
  render();
}
urgencyToggle.addEventListener('click', toggleUrgency);
urgencyToggle.addEventListener('keydown', e => {
  if (e.key === ' ' || e.key === 'Enter') { e.preventDefault(); toggleUrgency(); }
});

/* ============ QTY-INPUT ============ */
function bindQty(inputId, minusId, plusId, min, max, onChange) {
  const input = document.getElementById(inputId);
  const minus = document.getElementById(minusId);
  const plus = document.getElementById(plusId);
  if (!input || !minus || !plus) return;
  function set(v) {
    v = Number(v);
    if (isNaN(v) || v < min) v = min;
    if (v > max) v = max;
    input.value = v;
    onChange(v);
  }
  minus.addEventListener('click', () => set(Number(input.value) - 1));
  plus.addEventListener('click', () => set(Number(input.value) + 1));
  input.addEventListener('input', () => set(input.value));
}
bindQty('calcQty', 'calcQtyMinus', 'calcQtyPlus', 1, 8, v => { state.wheels = v; render(); });
bindQty('storageQty', 'storageQtyMinus', 'storageQtyPlus', 1, 16, v => { storageState.wheels = v; renderStorage(); });

/* ============ ЧЕК-ЛИСТ ВЫЕЗДА ============ */
document.querySelectorAll('#roadServices .check-item').forEach(it => {
  function toggle() {
    it.classList.toggle('on');
    const checked = it.classList.contains('on');
    it.setAttribute('aria-checked', String(checked));
    roadState.services[it.dataset.service] = checked;
    renderRoad();
  }
  it.addEventListener('click', toggle);
  it.addEventListener('keydown', e => {
    if (e.key === ' ' || e.key === 'Enter') { e.preventDefault(); toggle(); }
  });
});
if (roadKmInput) roadKmInput.addEventListener('input', renderRoad);

/* ============ FAQ ============ */
document.querySelectorAll('.faq-q').forEach(q => q.addEventListener('click', () => {
  const item = q.closest('.faq-item');
  document.querySelectorAll('.faq-item').forEach(i => i.classList.remove('open'));
  item.classList.add('open');
}));

/* ============ СЕТКА ВРЕМЕНИ (УНИФИЦИРОВАННАЯ) ============ */
let busySlotsCache = [];
let selectedTime = '';

async function loadBusySlots() {
  try {
    const res = await fetch(API_URL, { method: 'GET', cache: 'no-store' });
    const data = await res.json();
    if (data.ok) busySlotsCache = data.busy || [];
  } catch (err) { console.warn('busySlots:', err); }
}
function isSlotBusy(date, time) { return busySlotsCache.some(b => b.date === date && b.time === time); }
function generateTimes() { const out = []; for (let h = WORK_START; h < WORK_END; h++) out.push(String(h).padStart(2, '0') + ':00'); return out; }

function renderTimeGrid(container, date, { onSelect, respectBusy = false, initialSelected = '' } = {}) {
  if (!container) return;
  container.innerHTML = '';
  generateTimes().forEach(t => {
    const busy = respectBusy && date && isSlotBusy(date, t);
    const past = date && isPastSlot(date, t);
    const disabled = busy || past;
    const btn = document.createElement('button');
    btn.type = 'button';
    btn.className = 'time-slot' + (busy ? ' busy' : '') + (past ? ' past' : '') + (t === initialSelected && !disabled ? ' selected' : '');
    btn.textContent = t;
    btn.disabled = disabled;
    btn.setAttribute('aria-pressed', String(t === initialSelected && !disabled));
    btn.setAttribute('aria-label', `${t} ${busy ? 'занято' : past ? 'прошло' : 'свободно'}`);
    if (!disabled) {
      btn.addEventListener('click', () => {
        container.querySelectorAll('.time-slot').forEach(s => {
          s.classList.remove('selected');
          s.setAttribute('aria-pressed', 'false');
        });
        btn.classList.add('selected');
        btn.setAttribute('aria-pressed', 'true');
        onSelect?.(t);
      });
    }
    container.appendChild(btn);
  });
}

/* ============ МОДАЛКА: ОТКРЫТИЕ/ЗАКРЫТИЕ + FOCUS-TRAP ============ */
const modal = document.getElementById('modal');
const modalDateEl = document.getElementById('modalDate');
const timeGridEl = document.getElementById('timeGrid');
let lastFocused = null;
let modalContext = { type: 'tires' };

function openModal(context) {
  modalContext = context;
  lastFocused = document.activeElement;
  modal.classList.add('open');
  modal.setAttribute('aria-hidden', 'false');
  document.body.style.overflow = 'hidden';
  const firstInput = modal.querySelector('input, button, [tabindex]:not([tabindex="-1"])');
  if (firstInput) firstInput.focus();
}
function closeModal() {
  modal.classList.remove('open');
  modal.setAttribute('aria-hidden', 'true');
  document.body.style.overflow = '';
  if (lastFocused) lastFocused.focus();
}

document.addEventListener('keydown', e => {
  if (!modal.classList.contains('open')) return;
  if (e.key === 'Escape') { e.preventDefault(); closeModal(); return; }
  if (e.key === 'Tab') {
    const focusables = modal.querySelectorAll('button, input, [tabindex]:not([tabindex="-1"])');
    if (!focusables.length) return;
    const first = focusables[0], last = focusables[focusables.length - 1];
    if (e.shiftKey && document.activeElement === first) { e.preventDefault(); last.focus(); }
    else if (!e.shiftKey && document.activeElement === last) { e.preventDefault(); first.focus(); }
  }
});

document.getElementById('modalClose').addEventListener('click', closeModal);
modal.addEventListener('click', e => { if (e.target === modal) closeModal(); });

/* Инициализация даты в модалке */
if (modalDateEl) {
  const today = new Date(), maxDate = new Date();
  maxDate.setDate(today.getDate() + DAYS_AHEAD_MAX);
  modalDateEl.min = localDateStr(today);
  modalDateEl.max = localDateStr(maxDate);
  modalDateEl.value = localDateStr(today);
  modalDateEl.addEventListener('change', () => {
    selectedTime = '';
    renderTimeGrid(timeGridEl, modalDateEl.value, {
      onSelect: t => { selectedTime = t; },
      respectBusy: true
    });
  });
}

/* ============ СЕТКА ВРЕМЕНИ В СТО (без respectBusy, без даты-обязательности) ============ */
const stoTimeGrid = document.getElementById('stoTimeGrid');
let stoSelectedTime = '';
renderTimeGrid(stoTimeGrid, '', {
  onSelect: t => { stoSelectedTime = t; },
  respectBusy: false
});

/* ============ ОТПРАВКА С БУФЕРОМ ============ */
async function postOrder(payload) {
  const ctrl = new AbortController();
  const timer = setTimeout(() => ctrl.abort(), FETCH_TIMEOUT);
  try {
    const res = await fetch(API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'text/plain;charset=utf-8' },
      body: JSON.stringify(payload),
      signal: ctrl.signal
    });
    const data = await res.json();
    if (!data.ok) {
      if (data.error === 'slot busy') { await loadBusySlots(); return { ok: false, reason: 'busy' }; }
      return { ok: false, reason: data.error };
    }
    return { ok: true };
  } catch (err) {
    if (err.name === 'AbortError' || !navigator.onLine) {
      try {
        const queue = JSON.parse(localStorage.getItem(QUEUE_KEY) || '[]');
        queue.push({ ...payload, ts: Date.now() });
        localStorage.setItem(QUEUE_KEY, JSON.stringify(queue));
        return { ok: false, reason: 'queued' };
      } catch (e) {
        return { ok: false, reason: 'queue-failed' };
      }
    }
    return { ok: false, reason: String(err) };
  } finally {
    clearTimeout(timer);
  }
}

async function flushQueue() {
  let queue;
  try { queue = JSON.parse(localStorage.getItem(QUEUE_KEY) || '[]'); }
  catch { localStorage.removeItem(QUEUE_KEY); return; }
  if (!queue.length) return;
  const remaining = [];
  for (const item of queue) {
    const { ts, ...payload } = item;
    try {
      const res = await fetch(API_URL, {
        method: 'POST',
        headers: { 'Content-Type': 'text/plain;charset=utf-8' },
        body: JSON.stringify(payload)
      });
      const data = await res.json();
      if (!data.ok) remaining.push(item);
    } catch {
      remaining.push(item);
    }
  }
  if (remaining.length) localStorage.setItem(QUEUE_KEY, JSON.stringify(remaining));
  else localStorage.removeItem(QUEUE_KEY);
}

window.addEventListener('online', () => { flushQueue(); });

/* ============ ОТКРЫТИЕ МОДАЛКИ (с обновлением слотов) ============ */
async function openBookingWithFreshSlots(context, summaryHTML) {
  modalSummary.innerHTML = summaryHTML;
  await loadBusySlots();
  renderTimeGrid(timeGridEl, modalDateEl ? modalDateEl.value : '', {
    onSelect: t => { selectedTime = t; },
    respectBusy: true,
    initialSelected: selectedTime
  });
  document.getElementById('modalDiscount').classList.add('show');
  openModal(context);
}

document.getElementById('bookBtn').addEventListener('click', () => {
  const r = calculate();
  const cross = document.getElementById('crossStorage').checked;
  const crossText = cross ? '<div style="margin-top:6px;color:#86efac">+ Хранение шин: 1 000 ₽/мес (уточним при звонке)</div>' : '';
  const html = `<div style="color:var(--muted);margin-bottom:6px">Шиномонтаж:</div><div>${typeLabel(state.type)}, R${state.radius}, ${state.wheels} ${pluralWheels(state.wheels)}</div>${r.breakdown.map(b => `<div>${b.label}: ${b.value.toLocaleString('ru-RU')} ₽</div>`).join('')}${crossText}<div style="margin-top:8px">Итого: <strong>${r.total.toLocaleString('ru-RU')} ₽</strong></div>`;
  openBookingWithFreshSlots({ type: 'tires', cross }, html);
});

document.getElementById('storageBookBtn').addEventListener('click', () => {
  const total = calculateStorage();
  const word = storageState.wheels === 1 ? 'колесо' : storageState.wheels < 5 ? 'колеса' : 'колёс';
  const html = `<div style="color:var(--muted);margin-bottom:6px">Хранение:</div><div>${storageState.wheels} ${word} × ${storageState.months} мес</div><div style="margin-top:8px">Итого: <strong>${total.toLocaleString('ru-RU')} ₽</strong></div>`;
  openBookingWithFreshSlots({ type: 'storage' }, html);
});

document.getElementById('roadBookBtn').addEventListener('click', () => {
  const r = calculateRoad();
  const html = `<div style="color:var(--muted);margin-bottom:6px">Выезд:</div>${r.items.map(i => `<div>${i.label}: ${i.value != null ? i.value.toLocaleString('ru-RU') + ' ₽' : i.note}</div>`).join('')}<div style="margin-top:8px">Итого: <strong>${r.total.toLocaleString('ru-RU')} ₽</strong></div>`;
  openBookingWithFreshSlots({ type: 'road' }, html);
});

/* ============ ОТПРАВКА ИЗ МОДАЛКИ ============ */
document.getElementById('modalForm').addEventListener('submit', async (e) => {
  e.preventDefault();
  const name = document.getElementById('modalName').value.trim();
  const phone = document.getElementById('modalPhone').value.trim();
  const date = modalDateEl.value;
  const time = selectedTime;
  if (!date || !time) { alert('Выберите дату и время'); return; }
  let summary, total, source;
  if (modalContext.type === 'storage') {
    const t = calculateStorage(); const w = storageState.wheels; const word = w === 1 ? 'колесо' : w < 5 ? 'колеса' : 'колёс';
    summary = `${w} ${word} × ${storageState.months} мес`; total = t.toLocaleString('ru-RU') + ' ₽'; source = 'Хранение';
  } else if (modalContext.type === 'road') {
    const r = calculateRoad(); summary = r.items.map(i => `${i.label}: ${i.value != null ? i.value.toLocaleString('ru-RU') + ' ₽' : i.note}`).join('; '); total = r.total.toLocaleString('ru-RU') + ' ₽'; source = 'Выезд';
  } else {
    const r = calculate(); summary = `${typeLabel(state.type)}, R${state.radius}, ${state.wheels} ${pluralWheels(state.wheels)}; ` + r.breakdown.map(b => `${b.label}: ${b.value.toLocaleString('ru-RU')} ₽`).join('; '); total = r.total.toLocaleString('ru-RU') + ' ₽'; source = 'Шиномонтаж';
  }
  const msgEl = document.getElementById('modalMsg');
  msgEl.style.display = 'block'; msgEl.className = 'form-msg'; msgEl.textContent = 'Проверяем...';
  const result = await postOrder({ name, phone, date, time, summary: `[${source}] ${summary}`, total });
  if (result.ok) {
    msgEl.textContent = 'Заявка принята! Скидка 5% применена.';
    setTimeout(() => { closeModal(); e.target.reset(); msgEl.style.display = 'none'; document.getElementById('modalDiscount').classList.remove('show'); }, 2000);
  } else if (result.reason === 'queued') {
    msgEl.className = 'form-msg form-msg--queued';
    msgEl.textContent = 'Нет связи — заявка сохранена и будет отправлена автоматически.';
  } else if (result.reason === 'busy') {
    msgEl.className = 'form-msg form-msg--error'; msgEl.textContent = 'Это время заняли, выберите другое';
  } else {
    msgEl.className = 'form-msg form-msg--error'; msgEl.textContent = 'Ошибка. Позвоните: +7 (922) 287-57-89';
  }
});

/* ============ СТО ============ */
document.querySelectorAll('#stoNodes .checkbox-item').forEach(item => {
  const input = item.querySelector('input');
  input.addEventListener('change', () => item.classList.toggle('checked', input.checked));
});
document.getElementById('stoForm').addEventListener('submit', async (e) => {
  e.preventDefault();
  const nodes = Array.from(document.querySelectorAll('#stoNodes input:checked')).map(i => i.value);
  const problem = document.getElementById('stoProblem').value.trim();
  const name = document.getElementById('stoName').value.trim();
  const phone = document.getElementById('stoPhone').value.trim();
  const date = document.getElementById('stoDate').value;
  const time = stoSelectedTime;
  const msgEl = document.getElementById('stoMsg');
  msgEl.style.display = 'block'; msgEl.className = 'form-msg'; msgEl.textContent = 'Отправляем...';
  const summary = `[СТО] Узлы: ${nodes.join(', ') || '—'}${problem ? '; Проблема: ' + problem : ''}${date ? '; Дата: ' + date : ''}${time ? '; Время: ' + time : ''}`;
  const result = await postOrder({ name, phone, date: date || '', time: time || '', summary, total: 'после диагностики' });
  if (result.ok) { msgEl.textContent = 'Заявка отправлена!'; setTimeout(() => { e.target.reset(); document.querySelectorAll('#stoNodes .checkbox-item').forEach(i => i.classList.remove('checked')); stoSelectedTime = ''; renderTimeGrid(stoTimeGrid, '', { onSelect: t => { stoSelectedTime = t; } }); msgEl.style.display = 'none'; }, 2000); }
  else if (result.reason === 'queued') { msgEl.className = 'form-msg form-msg--queued'; msgEl.textContent = 'Нет связи — заявка сохранена.'; }
  else { msgEl.className = 'form-msg form-msg--error'; msgEl.textContent = 'Ошибка. Позвоните: +7 (922) 287-57-89'; }
});

/* ============ ЗАПЧАСТИ ============ */
const partsVin = document.getElementById('partsVin');
partsVin.addEventListener('input', () => {
  partsVin.value = partsVin.value.toUpperCase().replace(/[^A-HJ-NPR-Z0-9]/g, '').slice(0, 17);
});
document.getElementById('partsForm').addEventListener('submit', async (e) => {
  e.preventDefault();
  const vin = partsVin.value.trim();
  const vinField = document.getElementById('vinField');
  if (vin.length !== 17) { vinField.classList.add('has-error'); partsVin.classList.add('error'); partsVin.focus(); return; }
  vinField.classList.remove('has-error'); partsVin.classList.remove('error');
  const model = document.getElementById('partsModel').value.trim();
  const year = document.getElementById('partsYear').value.trim();
  const what = document.getElementById('partsWhat').value.trim();
  const name = document.getElementById('partsName').value.trim();
  const phone = document.getElementById('partsPhone').value.trim();
  const msgEl = document.getElementById('partsMsg');
  msgEl.style.display = 'block'; msgEl.className = 'form-msg'; msgEl.textContent = 'Отправляем...';
  const summary = `[Запчасти] VIN: ${vin}; Марка: ${model || '—'}; Год: ${year || '—'}; Что: ${what}`;
  const result = await postOrder({ name, phone, date: '', time: '', summary, total: 'подбор и поставка' });
  if (result.ok) { msgEl.textContent = 'Заявка отправлена!'; setTimeout(() => { e.target.reset(); msgEl.style.display = 'none'; }, 2000); }
  else if (result.reason === 'queued') { msgEl.className = 'form-msg form-msg--queued'; msgEl.textContent = 'Нет связи — заявка сохранена.'; }
  else { msgEl.className = 'form-msg form-msg--error'; msgEl.textContent = 'Ошибка. Позвоните: +7 (922) 287-57-89'; }
});

/* ============ LEAD-ФОРМА ============ */
document.getElementById('leadForm').addEventListener('submit', async (e) => {
  e.preventDefault();
  const name = document.getElementById('userName').value.trim();
  const phone = document.getElementById('userPhone').value.trim();
  const car = userCarInput ? userCarInput.value : '';
  const msgEl = document.getElementById('formMsg');
  msgEl.style.display = 'block'; msgEl.className = 'form-msg'; msgEl.textContent = 'Отправляем...';
  const result = await postOrder({ name, phone, date: '', time: '', summary: `[Заявка] ${car || 'без расчёта'}`, total: '' });
  if (result.ok) { msgEl.textContent = 'Заявка отправлена!'; setTimeout(() => { e.target.reset(); msgEl.style.display = 'none'; }, 2000); }
  else if (result.reason === 'queued') { msgEl.className = 'form-msg form-msg--queued'; msgEl.textContent = 'Нет связи — заявка сохранена.'; }
  else { msgEl.className = 'form-msg form-msg--error'; msgEl.textContent = 'Ошибка. Позвоните: +7 (922) 287-57-89'; }
});

/* ============ HEADER + REVEAL ============ */
const header = document.getElementById('header');
window.addEventListener('scroll', () => header.classList.toggle('scrolled', window.scrollY > 50));

const io = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.classList.add('visible');
      io.unobserve(e.target);
    }
  });
}, { threshold: 0.12, rootMargin: '0px 0px -40px 0px' });
document.querySelectorAll('.reveal, .reveal-left, .reveal-right, .reveal-zoom').forEach(el => io.observe(el));

document.querySelectorAll('a[href^="#"]').forEach(a => a.addEventListener('click', (e) => {
  const href = a.getAttribute('href'); if (href === '#') return;
  const t = document.querySelector(href);
  if (t) { e.preventDefault(); const y = t.getBoundingClientRect().top + window.scrollY - 80; window.scrollTo({ top: y, behavior: 'smooth' }); }
}));

/* ============ INIT ============ */
try {
  updateSeasonAlert();
  setInterval(updateSeasonAlert, 3600000);
  updateClock();
  setInterval(updateClock, 1000);
  loadWeatherAndAdvice();
  renderPriceTable();
  loadPostStatus();
  setInterval(loadPostStatus, 30000);
  loadBusySlots();
  flushQueue();

  render();
  renderStorage();
  renderRoad();

  if (SEASON) {
    document.getElementById('seasonIndicator').classList.add('on');
    document.getElementById('seasonInfo').textContent = 'Сейчас сезон — наценка +20% включена автоматически';
  } else {
    document.getElementById('seasonInfo').textContent = 'Сейчас не сезон — наценки нет';
  }
} catch (err) {
  console.error('Ошибка инициализации:', err);
}
</script>

</body>
</html>
