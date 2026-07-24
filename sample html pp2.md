

<!DOCTYPE html>

<html lang="en" data-theme="dark">

&#x20; <head>

&#x20;   <meta charset="UTF-8" />

&#x20;   <meta name="viewport" content="width=device-width, initial-scale=1.0" />

&#x20;   <meta name="theme-color" content="#070b16" />

&#x20;   <meta name="description" content="Portfolio of Payagalage Dishan Sanjaya Perera, founder of ALFA Network LK Pvt Ltd, cybersecurity enthusiast, and network security consultant based in Tokyo." />

&#x20;   <meta name="author" content="Payagalage Dishan Sanjaya Perera" />

&#x20;   <title>Dishan Sanjaya Perera | Portfolio</title>

&#x20;   <style>

&#x20;     :root {

&#x20;       color-scheme: dark;

&#x20;       --bg: #030508;

&#x20;       --bg-elevated: rgba(15, 20, 25, 0.6);

&#x20;       --bg-strong: rgba(255, 255, 255, 0.12);

&#x20;       --text: #f7f7f7;

&#x20;       --muted: #8b949e;

&#x20;       --accent: #52e1c2;

&#x20;       --accent-2: #7c83ff;

&#x20;       --border: rgba(82, 225, 194, 0.15);

&#x20;       --shadow: 0 24px 70px rgba(0, 0, 0, 0.8);

&#x20;       --radius: 24px;

&#x20;       --surface: linear-gradient(145deg, rgba(15,20,25,0.8), rgba(82,225,194,0.05));

&#x20;     }



&#x20;     html\[data-theme="light"] {

&#x20;       color-scheme: light;

&#x20;       --bg: #f4f4f6;

&#x20;       --bg-elevated: rgba(255, 255, 255, 0.95);

&#x20;       --bg-strong: rgba(10, 10, 10, 0.07);

&#x20;       --text: #111111;

&#x20;       --muted: #555555;

&#x20;       --accent: #009688;

&#x20;       --accent-2: #3f51b5;

&#x20;       --border: rgba(17, 17, 17, 0.12);

&#x20;       --shadow: 0 20px 60px rgba(17, 17, 17, 0.12);

&#x20;       --surface: linear-gradient(145deg, rgba(255,255,255,0.98), rgba(250,242,242,0.96));

&#x20;     }



&#x20;     \* { box-sizing: border-box; margin: 0; padding: 0; }

&#x20;     html { scroll-behavior: smooth; }

&#x20;     body {

&#x20;       font-family: Inter, "Segoe UI", Roboto, Arial, sans-serif;

&#x20;       background: var(--bg);

&#x20;       color: var(--text);

&#x20;       line-height: 1.7;

&#x20;       overflow-x: hidden;

&#x20;       transition: background 0.3s ease, color 0.3s ease;

&#x20;     }



&#x20;     /\* Cyber Background Canvas \*/

&#x20;     #cyber-bg { position: fixed; top: 0; left: 0; width: 100vw; height: 100vh; z-index: -2; pointer-events: none; }



&#x20;     /\* Subtle Grid Overlay \*/

&#x20;     body::before {

&#x20;       content: ""; position: fixed; inset: 0;

&#x20;       background-image: linear-gradient(rgba(82,225,194,0.03) 1px, transparent 1px), linear-gradient(90deg, rgba(82,225,194,0.03) 1px, transparent 1px);

&#x20;       background-size: 50px 50px; mask-image: linear-gradient(to bottom, rgba(0,0,0,0.8), transparent 90%);

&#x20;       pointer-events: none; z-index: -1;

&#x20;     }



&#x20;     .orb { position: fixed; border-radius: 50%; filter: blur(60px); opacity: 0.15; pointer-events: none; animation: float 12s ease-in-out infinite; z-index: -1; }

&#x20;     .orb.one { width: 300px; height: 300px; background: var(--accent); top: 5%; left: -5%; }

&#x20;     .orb.two { width: 250px; height: 250px; background: var(--accent-2); bottom: 10%; right: -5%; animation-duration: 16s; }



&#x20;     @keyframes float { 0%, 100% { transform: translateY(0) scale(1); } 50% { transform: translateY(-30px) scale(1.05); } }



&#x20;     a { color: inherit; text-decoration: none; }

&#x20;     img { max-width: 100%; display: block; }

&#x20;     button, input, textarea { font: inherit; }



&#x20;     .container { width: min(1160px, calc(100% - 2rem)); margin: 0 auto; }



&#x20;     .nav { position: sticky; top: 0; z-index: 50; backdrop-filter: blur(20px); background: rgba(3, 5, 8, 0.8); border-bottom: 1px solid var(--border); }

&#x20;     html\[data-theme="light"] .nav { background: rgba(245,247,255,0.8); }

&#x20;     .nav-inner { display: flex; justify-content: space-between; align-items: center; padding: 1rem 0; gap: 1rem; }

&#x20;     

&#x20;     .brand { font-weight: 800; letter-spacing: 0.24em; text-transform: uppercase; font-size: 1rem; padding: 0.3rem 0.5rem; border-radius: 999px; background: linear-gradient(135deg, rgba(82,225,194,0.18), rgba(0,0,0,0.38)); border: 1px solid var(--border); box-shadow: inset 0 1px 0 rgba(255,255,255,0.12); color: var(--accent); }

&#x20;     

&#x20;     .nav-links { display: flex; gap: 1.2rem; align-items: center; color: var(--muted); }

&#x20;     .nav-links a { position: relative; transition: color 0.3s ease; font-size: 0.95rem; }

&#x20;     .nav-links a::after { content: ''; position: absolute; bottom: -4px; left: 0; width: 0; height: 2px; background: linear-gradient(90deg, var(--accent), var(--accent-2)); transition: width 0.3s ease; }

&#x20;     .nav-links a:hover { color: var(--text); }

&#x20;     .nav-links a:hover::after { width: 100%; }

&#x20;     

&#x20;     .nav-toggle, .theme-toggle, .lang-toggle, .terminal-toggle { border: 1px solid var(--border); background: var(--bg-elevated); color: var(--text); padding: 0.65rem 0.8rem; border-radius: 999px; cursor: pointer; transition: all 0.3s ease, transform 0.2s ease; }

&#x20;     .nav-toggle:hover, .theme-toggle:hover, .lang-toggle:hover, .terminal-toggle:hover { border-color: var(--accent); background: rgba(82,225,194,0.1); color: var(--accent); transform: scale(1.05); }

&#x20;     .terminal-toggle { font-family: monospace; font-weight: bold; }

&#x20;     .nav-toggle { display: none; }



&#x20;     .hero { padding: 2.2rem 0 2.6rem; position: relative; min-height: calc(100vh - 72px); display: flex; align-items: center; }

&#x20;     .hero-grid { display: grid; gap: 2rem; grid-template-columns: 1.1fr 0.9fr; align-items: start; width: 100%; }

&#x20;     .eyebrow { display: inline-flex; align-items: center; gap: 0.6rem; padding: 0.65rem 0.9rem; border-radius: 999px; background: rgba(82,225,194,0.1); color: var(--accent); border: 1px solid rgba(82,225,194,0.24); margin-bottom: 1rem; box-shadow: inset 0 1px 0 rgba(255,255,255,0.05); font-family: monospace; }

&#x20;     h1, h2, h3 { line-height: 1.1; letter-spacing: -0.03em; }

&#x20;     .hero h1 { font-size: clamp(2.3rem, 4.6vw, 4.2rem); margin-bottom: 1rem; max-width: 700px; }

&#x20;     .hero p { font-size: 1.03rem; color: var(--muted); max-width: 650px; margin-bottom: 1.4rem; font-weight: 500; }

&#x20;     .hero-actions { display: flex; flex-wrap: wrap; gap: 1rem; margin-bottom: 1.4rem; }

&#x20;     .btn { display: inline-flex; align-items: center; justify-content: center; gap: 0.55rem; border-radius: 999px; padding: 0.9rem 1.2rem; font-weight: 700; border: 1px solid transparent; transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease; cursor: pointer; }

&#x20;     .btn:hover { transform: translateY(-2px); }

&#x20;     .btn-primary { color: #000; background: linear-gradient(135deg, var(--accent), #2ec7b8); box-shadow: 0 14px 36px rgba(82,225,194,0.25); animation: pulse-glow 2.5s ease-in-out infinite; }

&#x20;     @keyframes pulse-glow { 0%, 100% { box-shadow: 0 14px 36px rgba(82,225,194,0.25); } 50% { box-shadow: 0 14px 48px rgba(82,225,194,0.4); } }

&#x20;     .btn-primary:hover { animation: none; box-shadow: 0 18px 48px rgba(82,225,194,0.5); }

&#x20;     .btn-secondary { border-color: var(--border); background: var(--bg-elevated); transition: all 0.3s ease; }

&#x20;     .btn-secondary:hover { border-color: var(--accent); background: rgba(82,225,194,0.08); color: var(--accent); }

&#x20;     

&#x20;     .hero-stats { display: flex; gap: 0.9rem; flex-wrap: wrap; }

&#x20;     .stat-card { min-width: 140px; padding: 0.95rem 1rem; border-radius: 16px; border: 1px solid var(--border); background: var(--bg-elevated); backdrop-filter: blur(12px); border-left: 4px solid var(--accent); }

&#x20;     .stat-card strong { display: block; font-size: 1.2rem; margin-bottom: 0.2rem; font-family: monospace; color: var(--accent); }

&#x20;     

&#x20;     .hero-card { position: relative; padding: 1rem; border-radius: 30px; border: 1px solid var(--border); background: var(--surface); box-shadow: var(--shadow); overflow: hidden; margin-top: -0.8rem; }

&#x20;     .hero-card::before, .hero-card::after { content: ""; position: absolute; border-radius: 50%; filter: blur(20px); opacity: 0.6; }

&#x20;     .hero-card::before { width: 200px; height: 200px; background: rgba(82,225,194,0.15); top: -40px; right: -25px; }

&#x20;     .hero-card::after { width: 180px; height: 180px; background: rgba(124,131,255,0.15); bottom: -40px; left: -25px; }

&#x20;     .portrait { position: relative; z-index: 1; border-radius: 24px; overflow: hidden; border: 1px solid rgba(255,255,255,0.08); }

&#x20;     .portrait svg { width: 100%; height: auto; display: block; }



&#x20;     .panel { padding: 4.5rem 0; }

&#x20;     .section-title { display: flex; justify-content: space-between; gap: 1rem; align-items: end; margin-bottom: 1.6rem; padding: 0.95rem 1.1rem; border-radius: 18px; background: linear-gradient(135deg, rgba(82,225,194,0.08), rgba(0,0,0,0.5)); border: 1px solid rgba(82,225,194,0.2); box-shadow: inset 0 1px 0 rgba(255,255,255,0.05), 0 0 20px rgba(82,225,194,0.05); border-left: 6px solid var(--accent); }

&#x20;     .section-title h2 { font-size: clamp(1.55rem, 2.4vw, 2rem); }

&#x20;     .section-title p { color: var(--muted); }

&#x20;     

&#x20;     .grid-2 { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1.2rem; }

&#x20;     .grid-3 { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1.2rem; }

&#x20;     

&#x20;     .card { border-radius: var(--radius); border: 1px solid var(--border); background: var(--bg-elevated); backdrop-filter: blur(12px); box-shadow: var(--shadow); padding: 1.3rem 1.25rem; position: relative; overflow: hidden; transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1), border-color 0.3s ease, box-shadow 0.3s ease; display: flex; flex-direction: column; gap: 0.75rem;}

&#x20;     .card:hover { transform: translateY(-8px) scale(1.01); border-color: var(--accent); box-shadow: 0 40px 100px rgba(82,225,194,0.12); }

&#x20;     .card::before { content: ""; position: absolute; inset: 0; background: linear-gradient(135deg, rgba(82,225,194,0.05), transparent 58%, rgba(124,131,255,0.03)); opacity: 0.9; pointer-events: none; }

&#x20;     .card h3 { font-size: 1.08rem; margin-bottom: 0.28rem; letter-spacing: -0.01em; color: var(--accent); }

&#x20;     .card p { color: var(--muted); font-size: 0.97rem; line-height: 1.7; flex-grow: 1; }

&#x20;     

&#x20;     .about p { color: var(--muted); margin-top: 0.7rem; font-size: 1rem; }

&#x20;     .avatar-pill { display: inline-flex; align-items: center; gap: 0.65rem; padding: 0.7rem 0.9rem; border: 1px solid var(--border); border-radius: 999px; background: rgba(0,0,0,0.4); margin-top: 1rem; }

&#x20;     .avatar-pill strong { font-size: 0.95rem; }

&#x20;     

&#x20;     .icon-badge { display: inline-flex; align-items: center; justify-content: center; width: 2.7rem; height: 2.7rem; border-radius: 14px; background: rgba(0,0,0,0.5); border: 1px solid rgba(82,225,194,0.4); font-size: 1.1rem; box-shadow: inset 0 1px 0 rgba(255,255,255,0.1), 0 0 14px rgba(82,225,194,0.2); transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1), border-color 0.3s ease; color: var(--accent); }

&#x20;     .card:hover .icon-badge { transform: translateY(-4px) scale(1.08) rotate(8deg); border-color: var(--accent); box-shadow: inset 0 1px 0 rgba(255,255,255,0.1), 0 0 24px rgba(82,225,194,0.4); }

&#x20;     

&#x20;     .statement-list { display: grid; gap: 0.8rem; margin-top: 1rem; }

&#x20;     .statement-item { padding: 0.85rem 0.95rem; border-radius: 14px; background: rgba(0,0,0,0.3); border: 1px solid rgba(82,225,194,0.15); border-left: 3px solid var(--accent); }

&#x20;     .statement-item strong { display: block; margin-bottom: 0.2rem; color: var(--text); }

&#x20;     .statement-item p { margin: 0; font-size: 0.95rem; }



&#x20;     .project-top, .blog-top { display: flex; justify-content: space-between; gap: 0.8rem; align-items: flex-start; }

&#x20;     .project-tags { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-top: 0.2rem; }

&#x20;     .project-tags .chip { padding: 0.4rem 0.65rem; font-size: 0.8rem; background: rgba(82,225,194,0.1); border: 1px solid rgba(82,225,194,0.2); border-radius: 999px; color: var(--accent); font-family: monospace;}

&#x20;     

&#x20;     .achievement-badge { display: inline-flex; align-items: center; justify-content: center; width: 2.5rem; height: 2.5rem; border-radius: 12px; background: rgba(0,0,0,0.5); border: 1px solid rgba(82,225,194,0.4); font-size: 1.2rem; transition: all 0.3s ease; color: var(--accent); margin-bottom: 0.5rem; }

&#x20;     .card:hover .achievement-badge { transform: scale(1.12) rotate(-8deg); box-shadow: 0 0 20px rgba(82,225,194,0.3); }



&#x20;     .review-author { display: flex; align-items: center; gap: 0.8rem; margin-top: 1rem; border-top: 1px solid var(--border); padding-top: 1rem;}

&#x20;     .review-author-img { width: 40px; height: 40px; border-radius: 50%; background: var(--accent-2); display: flex; align-items: center; justify-content: center; font-weight: bold; color: #fff; }

&#x20;     .review-author-info strong { display: block; font-size: 0.9rem; color: var(--text); }

&#x20;     .review-author-info span { font-size: 0.8rem; color: var(--muted); font-family: monospace; }

&#x20;     .quote-mark { font-size: 2rem; color: rgba(82,225,194,0.3); position: absolute; top: 1rem; right: 1rem; font-family: serif; line-height: 1; }

&#x20;     

&#x20;     .blog-date { font-family: monospace; font-size: 0.85rem; color: var(--accent-2); }

&#x20;     .blog-link { display: inline-flex; align-items: center; gap: 0.4rem; color: var(--accent); font-weight: 600; font-size: 0.9rem; margin-top: auto; transition: gap 0.2s ease; }

&#x20;     .blog-link:hover { gap: 0.6rem; }

&#x20;     

&#x20;     .skill-list { display: grid; gap: 1rem; }

&#x20;     .skill-item { display: grid; gap: 0.4rem; }

&#x20;     .skill-head { display: flex; justify-content: space-between; font-size: 0.95rem; color: var(--muted); font-family: monospace; }

&#x20;     .bar-track { position: relative; width: 100%; height: 6px; border-radius: 999px; background: rgba(255,255,255,0.05); overflow: hidden; }

&#x20;     .bar-fill { position: absolute; inset: 0 auto 0 0; width: 0; border-radius: inherit; background: linear-gradient(90deg, var(--accent), var(--accent-2)); transition: width 0.8s ease; box-shadow: 0 0 10px var(--accent); }

&#x20;     

&#x20;     .timeline { position: relative; display: grid; gap: 1rem; }

&#x20;     .timeline::before { content: ""; position: absolute; left: 12px; top: 2px; bottom: 2px; width: 2px; background: rgba(82,225,194,0.2); }

&#x20;     .timeline-item { position: relative; padding-left: 2.2rem; }

&#x20;     .timeline-item::before { content: ""; position: absolute; left: 6px; top: 0.5rem; width: 14px; height: 14px; border-radius: 50%; background: var(--bg); border: 2px solid var(--accent); box-shadow: 0 0 10px rgba(82,225,194,0.5); }

&#x20;     .timeline-item span { color: var(--accent); font-family: monospace; font-size: 0.85rem; }



&#x20;     .contact-card { display: grid; gap: 1.2rem; grid-template-columns: 0.95fr 1.05fr; }

&#x20;     .contact-list { display: grid; gap: 0.8rem; }

&#x20;     .contact-item { display: flex; gap: 0.8rem; align-items: center; padding: 0.9rem 1rem; border-radius: 16px; border: 1px solid var(--border); background: rgba(0,0,0,0.4); transition: all 0.3s ease; }

&#x20;     .contact-item:hover { border-color: var(--accent); background: rgba(82,225,194,0.05); box-shadow: inset 0 1px 0 rgba(255,255,255,0.05), 0 0 18px rgba(82,225,194,0.1); }

&#x20;     

&#x20;     form { display: grid; gap: 0.9rem; }

&#x20;     input, textarea { width: 100%; padding: 0.9rem 1rem; border-radius: 14px; border: 1px solid var(--border); background: rgba(0,0,0,0.5); color: var(--text); outline: none; transition: all 0.3s ease; font-family: inherit; }

&#x20;     input:focus, textarea:focus { border-color: var(--accent); box-shadow: 0 0 0 4px rgba(82,225,194,0.15); background: rgba(0,0,0,0.8); }

&#x20;     textarea { min-height: 120px; resize: vertical; }

&#x20;     

&#x20;     .footer { padding: 2rem 0 3rem; color: var(--muted); text-align: center; border-top: 1px solid var(--border); margin-top: 2rem; }

&#x20;     .reveal { opacity: 0; transform: translateY(18px); transition: opacity 0.7s cubic-bezier(0.25, 0.46, 0.45, 0.94), transform 0.7s cubic-bezier(0.25, 0.46, 0.45, 0.94); }

&#x20;     .reveal.visible { opacity: 1; transform: translateY(0); }

&#x20;     .sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border-width: 0; }



&#x20;     /\* Terminal Overlay Window \*/

&#x20;     .terminal-overlay { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.85); backdrop-filter: blur(10px); z-index: 9999; display: flex; align-items: center; justify-content: center; opacity: 1; transition: opacity 0.3s ease; }

&#x20;     .terminal-overlay.hidden { opacity: 0; pointer-events: none; }

&#x20;     .terminal-window { width: 90%; max-width: 800px; height: 60vh; background: #0d1117; border: 1px solid var(--accent); border-radius: 8px; display: flex; flex-direction: column; overflow: hidden; box-shadow: 0 0 40px rgba(82,225,194,0.2); }

&#x20;     .terminal-header { background: #161b22; padding: 0.5rem 1rem; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #30363d; font-family: monospace; color: #8b949e; }

&#x20;     .terminal-header button { background: transparent; border: none; color: #ff5555; cursor: pointer; font-size: 1rem; }

&#x20;     .terminal-body { padding: 1rem; flex-grow: 1; overflow-y: auto; font-family: monospace; color: var(--accent); font-size: 1rem; }

&#x20;     .terminal-input-line { display: flex; padding: 0 1rem 1rem 1rem; font-family: monospace; background: #0d1117; }

&#x20;     .prompt { color: var(--accent-2); margin-right: 0.5rem; }

&#x20;     #terminal-input { background: transparent; border: none; color: #f0f6fc; outline: none; flex-grow: 1; padding: 0; font-family: monospace; font-size: 1rem; }



&#x20;     @media (max-width: 980px) {

&#x20;       .nav-links { display: none; position: absolute; top: 64px; right: 1rem; flex-direction: column; background: var(--bg-elevated); border: 1px solid var(--border); padding: 1rem; border-radius: 16px; backdrop-filter: blur(20px); box-shadow: var(--shadow); }

&#x20;       .nav-links.open { display: flex; }

&#x20;       .nav-toggle { display: inline-flex; }

&#x20;     }

&#x20;     @media (max-width: 920px) {

&#x20;       .hero { min-height: auto; padding: 3rem 0 2.5rem; }

&#x20;       .hero-grid, .contact-card { grid-template-columns: 1fr; }

&#x20;       .grid-3 { grid-template-columns: 1fr 1fr; }

&#x20;     }

&#x20;     @media (max-width: 720px) {

&#x20;       .grid-2, .grid-3 { grid-template-columns: 1fr; }

&#x20;       .section-title { flex-direction: column; align-items: start; }

&#x20;     }

&#x20;   </style>

&#x20; </head>

&#x20; <body>

&#x20;   <!-- Cyber Node Network Background -->

&#x20;   <canvas id="cyber-bg"></canvas>



&#x20;   <div class="orb one"></div>

&#x20;   <div class="orb two"></div>



&#x20;   <!-- Terminal Overlay (Hidden by default) -->

&#x20;   <div id="terminal-overlay" class="terminal-overlay hidden">

&#x20;     <div class="terminal-window">

&#x20;       <div class="terminal-header">

&#x20;         <span>root@dishan-sys:\~</span>

&#x20;         <button id="close-terminal">✖</button>

&#x20;       </div>

&#x20;       <div id="terminal-output" class="terminal-body">

&#x20;         <p>ALFA OS \[Version 2.0.4]<br>(c) Dishan Sanjaya Perera. Security Protocols Initiated.</p>

&#x20;         <p>Type 'help' to see available commands.</p>

&#x20;       </div>

&#x20;       <div class="terminal-input-line">

&#x20;         <span class="prompt">guest@dishan:\~$</span>

&#x20;         <input type="text" id="terminal-input" autocomplete="off" spellcheck="false" />

&#x20;       </div>

&#x20;     </div>

&#x20;   </div>



&#x20;   <header class="nav">

&#x20;     <div class="container nav-inner">

&#x20;       <a href="#top" class="brand">\&lt;Dishan Sanjaya Perera/\&gt;</a>

&#x20;       <button class="nav-toggle" aria-label="Toggle navigation">☰</button>

&#x20;       <nav class="nav-links" aria-label="Main navigation">

&#x20;         <a href="#about" data-en="About" data-ja="について">About</a>

&#x20;         <a href="#services" data-en="Services" data-ja="サービス">Services</a>

&#x20;         <a href="#skills" data-en="Skills" data-ja="スキル">Skills</a>

&#x20;         <a href="#projects" data-en="Work" data-ja="作品">Work</a>

&#x20;         <a href="#achievements" data-en="Achievements" data-ja="実績">Achievements</a>

&#x20;         <a href="#blog" data-en="Blog" data-ja="ブログ">Blog</a>

&#x20;         <a href="#reviews" data-en="Reviews" data-ja="レビュー">Reviews</a>

&#x20;         <a href="#contact" data-en="Contact" data-ja="お問い合わせ">Contact</a>

&#x20;         <button class="theme-toggle" type="button" aria-label="Toggle theme">☀︎</button>

&#x20;         <button class="lang-toggle" type="button" aria-label="Toggle language">🌐</button>

&#x20;         <button id="open-terminal" class="terminal-toggle" type="button" aria-label="Open Terminal">\&gt;\_</button>

&#x20;       </nav>

&#x20;     </div>

&#x20;   </header>



&#x20;   <main id="top">

&#x20;     <section class="hero container">

&#x20;       <div class="hero-grid">

&#x20;         <div class="reveal">

&#x20;           <div class="eyebrow" data-translate="eyebrow">Initializing Secure Environment...</div>

&#x20;           <h1 data-translate="heroTitle">Securing networks, building trust, and shaping the future of cybersecurity.</h1>

&#x20;           <p data-translate="heroDesc">Technology entrepreneur and cybersecurity-focused strategist based in Tokyo, building secure digital environments and turning complex security challenges into practical, trusted solutions.</p>

&#x20;           <div class="hero-actions">

&#x20;             <a class="btn btn-primary" href="#projects" data-translate="exploreBtn">Explore my work</a>

&#x20;             <a class="btn btn-secondary" href="resume.txt" download data-translate="downloadBtn">Download Resume</a>

&#x20;             <a class="btn btn-secondary" href="public\_key.asc" download>🔑 PGP Key</a>

&#x20;           </div>

&#x20;           <div class="hero-stats">

&#x20;             <div class="stat-card">

&#x20;               <strong data-count="8">0</strong>

&#x20;               <span data-translate="yearsLabel">Years in Cyber Defense</span>

&#x20;             </div>

&#x20;             <div class="stat-card">

&#x20;               <strong data-count="20">0</strong>

&#x20;               <span data-translate="initiativesLabel">Security Audits</span>

&#x20;             </div>

&#x20;             <div class="stat-card">

&#x20;               <strong data-count="100">0</strong>

&#x20;               <span data-translate="focusLabel">% Focus on Resilience</span>

&#x20;             </div>

&#x20;           </div>

&#x20;         </div>



&#x20;         <div class="hero-card reveal">

&#x20;           <div class="portrait" aria-hidden="true">

&#x20;             <svg viewBox="0 0 520 620" role="img">

&#x20;               <rect width="520" height="620" fill="#030508" />

&#x20;               <circle cx="260" cy="220" r="120" fill="#52e1c2" opacity="0.8" />

&#x20;               <rect x="112" y="320" width="296" height="220" rx="34" fill="url(#g)" />

&#x20;               <circle cx="260" cy="198" r="88" fill="#f3d1bb" />

&#x20;               <path d="M166 330c26-94 124-124 188-88 56 31 74 110 44 166H166Z" fill="#111827" />

&#x20;               <circle cx="232" cy="196" r="8" fill="#111827" />

&#x20;               <circle cx="286" cy="196" r="8" fill="#111827" />

&#x20;               <path d="M232 244c16 18 40 18 56 0" stroke="#111827" stroke-width="8" stroke-linecap="round" fill="none" />

&#x20;               <defs>

&#x20;                 <linearGradient id="g" x1="0" x2="1" y1="0" y2="1">

&#x20;                   <stop offset="0%" stop-color="#2ec7b8" />

&#x20;                   <stop offset="100%" stop-color="#52e1c2" />

&#x20;                 </linearGradient>

&#x20;               </defs>

&#x20;             </svg>

&#x20;           </div>

&#x20;         </div>

&#x20;       </div>

&#x20;     </section>



&#x20;     <section id="about" class="panel">

&#x20;       <div class="container">

&#x20;         <div class="section-title reveal">

&#x20;           <h2 data-section-title="aboutTitle">System Overview</h2>

&#x20;           <p data-section-desc="aboutDesc">Security-driven professional focusing on architectural integrity and risk mitigation.</p>

&#x20;         </div>

&#x20;         <div class="grid-2">

&#x20;           <div class="card about reveal">

&#x20;             <h3>Execution Profile</h3>

&#x20;             <p>My journey began with a fundamental question: <strong>How can we build digital systems that are both powerful and secure?</strong> What started as curiosity about network behavior under pressure evolved into a deep commitment to security resilience, architectural integrity, and responsible innovation.</p>

&#x20;             <p>Over eight years, I've moved from exploration to execution—building platforms, advising organizations, and contributing to the cybersecurity ecosystem. Every project reinforced one belief: <strong>Security isn't an afterthought; it's a foundation.</strong></p>

&#x20;             <div class="avatar-pill">

&#x20;               <span>🛡️</span>

&#x20;               <strong>Open for cybersecurity consulting \& architecture</strong>

&#x20;             </div>

&#x20;           </div>

&#x20;           <div class="card about reveal">

&#x20;             <h3>Core Directives</h3>

&#x20;             <div class="statement-list">

&#x20;               <div class="statement-item">

&#x20;                 <strong>Architectural security thinking</strong>

&#x20;                 <p>Building systems from first principles with threat modeling embedded at every layer.</p>

&#x20;               </div>

&#x20;               <div class="statement-item">

&#x20;                 <strong>Deep technical expertise</strong>

&#x20;                 <p>Combining hands-on security research and network architecture knowledge.</p>

&#x20;               </div>

&#x20;               <div class="statement-item">

&#x20;                 <strong>Disciplined execution</strong>

&#x20;                 <p>Delivering results with a calm approach to complex, high-stakes security challenges.</p>

&#x20;               </div>

&#x20;             </div>

&#x20;           </div>

&#x20;         </div>

&#x20;       </div>

&#x20;     </section>



&#x20;     <section id="services" class="panel">

&#x20;       <div class="container">

&#x20;         <div class="section-title reveal">

&#x20;           <h2 data-section-title="servicesTitle">Active Modules</h2>

&#x20;           <p data-section-desc="servicesDesc">Cybersecurity consulting and technology strategy.</p>

&#x20;         </div>

&#x20;         <div class="grid-3" id="services-grid"></div>

&#x20;       </div>

&#x20;     </section>



&#x20;     <section id="skills" class="panel">

&#x20;       <div class="container">

&#x20;         <div class="section-title reveal">

&#x20;           <h2 data-section-title="skillsTitle">Technical Proficiencies</h2>

&#x20;           <p data-section-desc="skillsDesc">Practical expertise in security operations and testing.</p>

&#x20;         </div>

&#x20;         <div class="grid-2">

&#x20;           <div class="card reveal">

&#x20;             <div class="skill-list" id="skills-list"></div>

&#x20;           </div>

&#x20;           <div class="card reveal">

&#x20;             <h3>Execution Logs</h3>

&#x20;             <div class="timeline">

&#x20;               <div class="timeline-item">

&#x20;                 <span>2024 — Present</span>

&#x20;                 <h3>Founder \& CEO, ALFA Network LK Pvt Ltd</h3>

&#x20;                 <p>Leading a growing platform focused on network security solutions, consulting, and education.</p>

&#x20;               </div>

&#x20;               <div class="timeline-item">

&#x20;                 <span>2022 — Present</span>

&#x20;                 <h3>Cybersecurity Consultant</h3>

&#x20;                 <p>Advising organizations on network security assessment, wireless security, and resilience strategies.</p>

&#x20;               </div>

&#x20;               <div class="timeline-item">

&#x20;                 <span>2020 — 2022</span>

&#x20;                 <h3>Technology Research</h3>

&#x20;                 <p>Exploring emerging technologies and building practical knowledge around security testing.</p>

&#x20;               </div>

&#x20;             </div>

&#x20;           </div>

&#x20;         </div>

&#x20;       </div>

&#x20;     </section>



&#x20;     <section id="projects" class="panel">

&#x20;       <div class="container">

&#x20;         <div class="section-title reveal">

&#x20;           <h2 data-section-title="projectsTitle">Deployed Operations</h2>

&#x20;           <p data-section-desc="projectsDesc">Security-focused initiatives shaping my professional path.</p>

&#x20;         </div>

&#x20;         <div class="grid-3" id="projects-grid"></div>

&#x20;       </div>

&#x20;     </section>



&#x20;     <!-- NEW: Achievements Section -->

&#x20;     <section id="achievements" class="panel">

&#x20;       <div class="container">

&#x20;         <div class="section-title reveal">

&#x20;           <h2 data-section-title="achievementsTitle">Certifications \& Accolades</h2>

&#x20;           <p data-section-desc="achievementsDesc">Verified credentials and professional milestones.</p>

&#x20;         </div>

&#x20;         <div class="grid-3" id="achievements-grid"></div>

&#x20;       </div>

&#x20;     </section>



&#x20;     <!-- NEW: Blog Section -->

&#x20;     <section id="blog" class="panel">

&#x20;       <div class="container">

&#x20;         <div class="section-title reveal">

&#x20;           <h2 data-section-title="blogTitle">Threat Intel \& Insights</h2>

&#x20;           <p data-section-desc="blogDesc">Latest articles on network architecture and vulnerability research.</p>

&#x20;         </div>

&#x20;         <div class="grid-3" id="blog-grid"></div>

&#x20;       </div>

&#x20;     </section>



&#x20;     <!-- NEW: Reviews / Testimonials Section -->

&#x20;     <section id="reviews" class="panel">

&#x20;       <div class="container">

&#x20;         <div class="section-title reveal">

&#x20;           <h2 data-section-title="reviewsTitle">Clearance Records</h2>

&#x20;           <p data-section-desc="reviewsDesc">Endorsements from clients and industry peers.</p>

&#x20;         </div>

&#x20;         <div class="grid-3" id="reviews-grid"></div>

&#x20;       </div>

&#x20;     </section>



&#x20;     <section id="contact" class="panel">

&#x20;       <div class="container">

&#x20;         <div class="section-title reveal">

&#x20;           <h2 data-section-title="contactTitle">Establish Connection</h2>

&#x20;           <p data-section-desc="contactDesc">Open for strategic collaborations and security-focused partnerships.</p>

&#x20;         </div>

&#x20;         <div class="contact-card">

&#x20;           <div class="card reveal">

&#x20;             <div class="contact-list">

&#x20;               <div class="contact-item">✉️ dishan077sanjaya@gmail.com</div>

&#x20;               <div class="contact-item">📍 Tokyo, Japan</div>

&#x20;               <div class="contact-item">📱 +81 70 8516 2317</div>

&#x20;               <div class="contact-item">🌐 www.alfanetworklk.com</div>

&#x20;             </div>

&#x20;           </div>

&#x20;           <div class="card reveal">

&#x20;             <form action="#" method="POST">

&#x20;               <label for="name" class="sr-only">Your name</label>

&#x20;               <input type="text" id="name" name="name" placeholder="Target Identifier (Name)" required />

&#x20;               <label for="email" class="sr-only">Your email</label>

&#x20;               <input type="email" id="email" name="email" placeholder="Return Address (Email)" required />

&#x20;               <label for="message" class="sr-only">Your message</label>

&#x20;               <textarea id="message" name="message" placeholder="Encrypted Payload (Message content)" required></textarea>

&#x20;               <button class="btn btn-primary" type="submit">Execute Transmission</button>

&#x20;             </form>

&#x20;           </div>

&#x20;         </div>

&#x20;       </div>

&#x20;     </section>

&#x20;   </main>



&#x20;   <footer class="footer">

&#x20;     <div class="container">

&#x20;       <p>© <span id="year"></span> Dishan Sanjaya Perera. Built with care, clarity, and a premium cybersecurity-focused feel.</p>

&#x20;     </div>

&#x20;   </footer>



&#x20;   <script>

&#x20;     // --- CYBER NODE NETWORK BACKGROUND ANIMATION ---

&#x20;     const canvas = document.getElementById('cyber-bg');

&#x20;     const ctx = canvas.getContext('2d');

&#x20;     let width, height;

&#x20;     let particles = \[];

&#x20;     

&#x20;     function getAccentColor() {

&#x20;       return document.documentElement.getAttribute('data-theme') === 'light' 

&#x20;         ? 'rgba(0, 150, 136, ' 

&#x20;         : 'rgba(82, 225, 194, ';

&#x20;     }



&#x20;     function initCanvas() {

&#x20;       width = canvas.width = window.innerWidth;

&#x20;       height = canvas.height = window.innerHeight;

&#x20;     }

&#x20;     

&#x20;     window.addEventListener('resize', initCanvas);

&#x20;     initCanvas();



&#x20;     class Particle {

&#x20;       constructor() {

&#x20;         this.x = Math.random() \* width;

&#x20;         this.y = Math.random() \* height;

&#x20;         this.vx = (Math.random() - 0.5) \* 0.7;

&#x20;         this.vy = (Math.random() - 0.5) \* 0.7;

&#x20;         this.radius = Math.random() \* 1.5 + 0.5;

&#x20;       }

&#x20;       update() {

&#x20;         this.x += this.vx;

&#x20;         this.y += this.vy;

&#x20;         if (this.x < 0 || this.x > width) this.vx \*= -1;

&#x20;         if (this.y < 0 || this.y > height) this.vy \*= -1;

&#x20;       }

&#x20;       draw() {

&#x20;         ctx.beginPath();

&#x20;         ctx.arc(this.x, this.y, this.radius, 0, Math.PI \* 2);

&#x20;         ctx.fillStyle = getAccentColor() + '0.7)';

&#x20;         ctx.fill();

&#x20;       }

&#x20;     }



&#x20;     const particleCount = window.innerWidth < 768 ? 40 : 80;

&#x20;     for (let i = 0; i < particleCount; i++) {

&#x20;       particles.push(new Particle());

&#x20;     }



&#x20;     let mouse = { x: null, y: null };

&#x20;     window.addEventListener('mousemove', (e) => { mouse.x = e.x; mouse.y = e.y; });

&#x20;     window.addEventListener('mouseout', () => { mouse.x = null; mouse.y = null; });



&#x20;     function animateCanvas() {

&#x20;       ctx.clearRect(0, 0, width, height);

&#x20;       const accentStr = getAccentColor();

&#x20;       

&#x20;       for (let i = 0; i < particles.length; i++) {

&#x20;         particles\[i].update();

&#x20;         particles\[i].draw();

&#x20;         

&#x20;         for (let j = i + 1; j < particles.length; j++) {

&#x20;           let dx = particles\[i].x - particles\[j].x;

&#x20;           let dy = particles\[i].y - particles\[j].y;

&#x20;           let dist = Math.sqrt(dx \* dx + dy \* dy);

&#x20;           

&#x20;           if (dist < 120) {

&#x20;             ctx.beginPath();

&#x20;             ctx.moveTo(particles\[i].x, particles\[i].y);

&#x20;             ctx.lineTo(particles\[j].x, particles\[j].y);

&#x20;             ctx.strokeStyle = accentStr + (1 - dist/120) \* 0.4 + ')';

&#x20;             ctx.lineWidth = 0.5;

&#x20;             ctx.stroke();

&#x20;           }

&#x20;         }



&#x20;         if (mouse.x \&\& mouse.y) {

&#x20;           let dxMouse = particles\[i].x - mouse.x;

&#x20;           let dyMouse = particles\[i].y - mouse.y;

&#x20;           let distMouse = Math.sqrt(dxMouse \* dxMouse + dyMouse \* dyMouse);

&#x20;           if (distMouse < 150) {

&#x20;             ctx.beginPath();

&#x20;             ctx.moveTo(particles\[i].x, particles\[i].y);

&#x20;             ctx.lineTo(mouse.x, mouse.y);

&#x20;             ctx.strokeStyle = accentStr + (1 - distMouse/150) \* 0.5 + ')';

&#x20;             ctx.lineWidth = 0.8;

&#x20;             ctx.stroke();

&#x20;           }

&#x20;         }

&#x20;       }

&#x20;       requestAnimationFrame(animateCanvas);

&#x20;     }

&#x20;     animateCanvas();



&#x20;     // --- DATA ARRAYS ---

&#x20;     const services = \[

&#x20;       { icon: '🛡️', title\_en: 'Security Architecture', title\_ja: 'セキュリティアーキテクチャ', text\_en: 'Strategic guidance on building secure systems, threat modeling, and resilience planning.', text\_ja: '安全なシステム構築、脅威モデリング、レジリエンス計画に関する戦略的ガイダンス。' },

&#x20;       { icon: '📡', title\_en: 'Network Auditing', title\_ja: 'ネットワーク監査', text\_en: 'Deep-dive evaluations of infrastructure, wireless environments, and access controls.', text\_ja: 'インフラ、無線環境、アクセス制御の詳細な評価。' },

&#x20;       { icon: '🔒', title\_en: 'Risk Mitigation', title\_ja: 'リスク軽減', text\_en: 'Growth-focused strategy ensuring digital initiatives scale with compliance.', text\_ja: 'デジタルイニシアティブがコンプライアンスと共にスケールする戦略。' }

&#x20;     ];



&#x20;     const skills = \[

&#x20;       { label\_en: 'Network Security', label\_ja: 'ネットワークセキュリティ', value: 95 },

&#x20;       { label\_en: 'Wireless Penetration', label\_ja: '無線ペネトレーション', value: 92 },

&#x20;       { label\_en: 'Threat Analysis', label\_ja: '脅威分析', value: 91 },

&#x20;       { label\_en: 'System Hardening', label\_ja: 'システム堅牢化', value: 89 },

&#x20;       { label\_en: 'Security Architecture', label\_ja: 'セキュリティアーキテクチャ', value: 87 }

&#x20;     ];



&#x20;     const projects = \[

&#x20;       { title\_en: 'ALFA Network Platform', title\_ja: 'ALFA Network プラットフォーム', type\_en: 'Cybersecurity Node', type\_ja: 'セキュリティノード', tags\_en: \['Security', 'Infrastructure'], tags\_ja: \['セキュリティ', 'インフラ'], text\_en: 'Platform designed to provide practical security solutions and navigate digital transformations securely.', text\_ja: '実用的なセキュリティソリューションを提供するプラットフォーム。', impact\_en: 'Sustained trust at scale.', impact\_ja: '大規模な信頼構築。' },

&#x20;       { title\_en: 'Wireless Security Lab', title\_ja: '無線セキュリティラボ', type\_en: 'Research Environment', type\_ja: '研究環境', tags\_en: \['Wireless', 'Auditing'], tags\_ja: \['無線', '監査'], text\_en: 'Dedicated environment for rigorous wireless security methodology development.', text\_ja: '厳密な無線セキュリティ手法開発に専念した環境。', impact\_en: 'Advancing defense methodologies.', impact\_ja: '防衛手法の推進。' },

&#x20;       { title\_en: 'Threat Defense Hub', title\_ja: '脅威防衛ハブ', type\_en: 'Knowledge Matrix', type\_ja: 'ナレッジマトリックス', tags\_en: \['Training', 'Analysis'], tags\_ja: \['トレーニング', '分析'], text\_en: 'Collection of technical guides designed to make security knowledge accessible.', text\_ja: 'セキュリティ知識をアクセス可能にする技術ガイド集。', impact\_en: 'Democratizing security protocols.', impact\_ja: 'セキュリティプロトコルの民主化。' }

&#x20;     ];



&#x20;     const achievements = \[

&#x20;       { icon: '📜', title\_en: 'Certified Ethical Hacker (CEH)', title\_ja: '認定ホワイトハッカー (CEH)', text\_en: 'EC-Council verified proficiency in ethical hacking and network security protocols.', text\_ja: 'EC-Councilによる倫理的ハッキングとネットワークセキュリティの証明。' },

&#x20;       { icon: '🏆', title\_en: 'Cyber Defense Award 2023', title\_ja: 'サイバー防衛アワード 2023', text\_en: 'Recognized for outstanding contributions to enterprise network infrastructure resilience.', text\_ja: '企業ネットワークインフラのレジリエンスへの貢献に対する表彰。' },

&#x20;       { icon: '🛡️', title\_en: 'Cisco CCNA Security', title\_ja: 'Cisco CCNA セキュリティ', text\_en: 'Advanced validation of skills required to develop a security infrastructure and mitigate threats.', text\_ja: 'セキュリティインフラの開発と脅威の軽減に必要なスキルの高度な証明。' }

&#x20;     ];



&#x20;     const blog = \[

&#x20;       { date: 'Oct 12, 2025', title\_en: 'Zero Trust Architecture in Modern Networks', title\_ja: '最新ネットワークにおけるゼロトラスト・アーキテクチャ', text\_en: 'Exploring the shift from perimeter-based security to identity-first verification models.', text\_ja: '境界ベースのセキュリティからIDファーストの検証モデルへの移行について。', link: '#' },

&#x20;       { date: 'Aug 04, 2025', title\_en: 'Auditing Wireless Protocols: A Deep Dive', title\_ja: '無線プロトコルの監査：詳細な分析', text\_en: 'Practical methodologies for identifying vulnerabilities in WPA3 and enterprise environments.', text\_ja: 'WPA3および企業環境における脆弱性を特定するための実践的な手法。', link: '#' },

&#x20;       { date: 'Jun 21, 2025', title\_en: 'Social Engineering \& Threat Vectors', title\_ja: 'ソーシャルエンジニアリングと脅威ベクトル', text\_en: 'Why human psychology remains the most exploitable layer in cybersecurity defense.', text\_ja: 'なぜ人間の心理がサイバーセキュリティ防衛において最も悪用されやすい層なのか。', link: '#' }

&#x20;     ];



&#x20;     const reviews = \[

&#x20;       { quote\_en: "Dishan's architectural approach to our network security overhaul was flawless. He didn't just patch systems; he built a resilient foundation.", quote\_ja: "私たちのネットワークセキュリティ見直しにおけるディシャンのアプローチは完璧でした。システムにパッチを当てるだけでなく、弾力性のある基盤を構築してくれました。", name: 'Hiroshi T.', role\_en: 'CTO, TechLogistics Tokyo', role\_ja: 'CTO, TechLogistics Tokyo', initial: 'H' },

&#x20;       { quote\_en: "The depth of his wireless auditing caught vulnerabilities we didn't even know existed. Highly recommended for any serious enterprise.", quote\_ja: "彼の無線監査の深さは、私たちが存在すら知らなかった脆弱性を発見しました。真剣な企業に強くお勧めします。", name: 'Sarah L.', role\_en: 'Director of IT, Apex Systems', role\_ja: 'ITディレクター, Apex Systems', initial: 'S' },

&#x20;       { quote\_en: "ALFA Network transformed how we handle threat mitigation. Dishan combines elite technical skills with clear, strategic communication.", quote\_ja: "ALFA Networkは、脅威軽減への対応方法を変革しました。エリートレベルの技術スキルと明確で戦略的なコミュニケーションを兼ね備えています。", name: 'Kenji M.', role\_en: 'Operations Lead, Nexus Group', role\_ja: 'オペレーションリード, Nexus Group', initial: 'K' }

&#x20;     ];



&#x20;     const translations = {

&#x20;       en: {

&#x20;         eyebrow: 'Initializing Secure Environment...',

&#x20;         heroTitle: 'Securing networks, building trust, and shaping the future of cybersecurity.',

&#x20;         heroDesc: 'Technology entrepreneur and cybersecurity-focused strategist based in Tokyo, building secure digital environments and turning complex security challenges into practical, trusted solutions.',

&#x20;         exploreBtn: 'Explore my work',

&#x20;         downloadBtn: 'Download Resume',

&#x20;         yearsLabel: 'Years in Cyber Defense',

&#x20;         initiativesLabel: 'Security Audits',

&#x20;         focusLabel: '% Focus on Resilience',

&#x20;         aboutTitle: 'System Overview',

&#x20;         aboutDesc: 'Security-driven professional focusing on architectural integrity and risk mitigation.',

&#x20;         servicesTitle: 'Active Modules',

&#x20;         servicesDesc: 'Cybersecurity consulting and technology strategy.',

&#x20;         skillsTitle: 'Technical Proficiencies',

&#x20;         skillsDesc: 'Practical expertise in security operations and testing.',

&#x20;         projectsTitle: 'Deployed Operations',

&#x20;         projectsDesc: 'Security-focused initiatives shaping my professional path.',

&#x20;         achievementsTitle: 'Certifications \& Accolades',

&#x20;         achievementsDesc: 'Verified credentials and professional milestones.',

&#x20;         blogTitle: 'Threat Intel \& Insights',

&#x20;         blogDesc: 'Latest articles on network architecture and vulnerability research.',

&#x20;         reviewsTitle: 'Clearance Records',

&#x20;         reviewsDesc: 'Endorsements from clients and industry peers.',

&#x20;         contactTitle: 'Establish Connection',

&#x20;         contactDesc: 'Open for strategic collaborations and security-focused partnerships.'

&#x20;       },

&#x20;       ja: {

&#x20;         eyebrow: '安全な環境を初期化中...',

&#x20;         heroTitle: 'ネットワークを守り、信頼を構築し、サイバーセキュリティの未来を形作ります。',

&#x20;         heroDesc: '東京を拠点とするテクノロジー起業家。安全なデジタル環境を構築し、複雑なセキュリティ課題を実用的なソリューションへと変えています。',

&#x20;         exploreBtn: '作品を見る',

&#x20;         downloadBtn: '履歴書をダウンロード',

&#x20;         yearsLabel: 'サイバー防衛年数',

&#x20;         initiativesLabel: 'セキュリティ監査',

&#x20;         focusLabel: '% レジリエンスへのフォーカス',

&#x20;         aboutTitle: 'システム概要',

&#x20;         aboutDesc: 'アーキテクチャの完全性とリスク軽減に焦点を当てたプロフェッショナル。',

&#x20;         servicesTitle: 'アクティブモジュール',

&#x20;         servicesDesc: '最新のサイバーセキュリティコンサルティング。',

&#x20;         skillsTitle: '技術的熟練度',

&#x20;         skillsDesc: 'セキュリティ運用とテストの実践的専門知識。',

&#x20;         projectsTitle: '展開済みオペレーション',

&#x20;         projectsDesc: 'プロフェッショナルパスを形作るセキュリティ施策。',

&#x20;         achievementsTitle: '資格と実績',

&#x20;         achievementsDesc: '検証済みの資格とプロフェッショナルなマイルストーン。',

&#x20;         blogTitle: '脅威インテル＆インサイト',

&#x20;         blogDesc: 'ネットワークアーキテクチャと脆弱性調査に関する最新記事。',

&#x20;         reviewsTitle: 'クリアランス記録',

&#x20;         reviewsDesc: 'クライアントや業界の同業者からの推薦。',

&#x20;         contactTitle: '接続を確立',

&#x20;         contactDesc: '戦略的なコラボレーションとセキュリティに焦点を当てたパートナーシップをお待ちしております。'

&#x20;       }

&#x20;     };



&#x20;     // --- RENDERING \& UI LOGIC ---

&#x20;     const grids = {

&#x20;       services: document.getElementById('services-grid'),

&#x20;       skills: document.getElementById('skills-list'),

&#x20;       projects: document.getElementById('projects-grid'),

&#x20;       achievements: document.getElementById('achievements-grid'),

&#x20;       blog: document.getElementById('blog-grid'),

&#x20;       reviews: document.getElementById('reviews-grid')

&#x20;     };

&#x20;     

&#x20;     const year = document.getElementById('year');

&#x20;     if (year) year.textContent = new Date().getFullYear();



&#x20;     let currentLang = localStorage.getItem('portfolio-lang') || 'en';

&#x20;     const langToggle = document.querySelector('.lang-toggle');



&#x20;     const renderAllContent = () => {

&#x20;       const lang = currentLang === 'en' ? 'en' : 'ja';

&#x20;       const t = translations\[lang];

&#x20;       

&#x20;       document.querySelectorAll('.nav-links a\[data-en]').forEach(el => {

&#x20;         el.textContent = currentLang === 'en' ? el.getAttribute('data-en') : el.getAttribute('data-ja');

&#x20;       });



&#x20;       document.querySelectorAll('\[data-section-title], \[data-section-desc], \[data-translate]').forEach(el => {

&#x20;         const key = el.getAttribute('data-section-title') || el.getAttribute('data-section-desc') || el.getAttribute('data-translate');

&#x20;         if (t\[key]) el.textContent = t\[key];

&#x20;       });



&#x20;       if (grids.services) {

&#x20;         grids.services.innerHTML = services.map(s => `

&#x20;           <article class="card reveal">

&#x20;             <div class="icon-badge">${s.icon}</div>

&#x20;             <h3>${s\['title\_' + lang]}</h3>

&#x20;             <p>${s\['text\_' + lang]}</p>

&#x20;           </article>

&#x20;         `).join('');

&#x20;       }

&#x20;       if (grids.skills) {

&#x20;         grids.skills.innerHTML = skills.map(s => `

&#x20;           <div class="skill-item">

&#x20;             <div class="skill-head"><span>> ${s\['label\_' + lang]}</span><strong>\[${s.value}%]</strong></div>

&#x20;             <div class="bar-track"><div class="bar-fill" data-value="${s.value}"></div></div>

&#x20;           </div>

&#x20;         `).join('');

&#x20;       }

&#x20;       if (grids.projects) {

&#x20;         grids.projects.innerHTML = projects.map(p => `

&#x20;           <article class="card reveal">

&#x20;             <div class="project-top">

&#x20;               <strong>${p\['title\_' + lang]}</strong>

&#x20;               <span style="font-family:monospace; color:var(--accent); font-size: 0.85rem;">${p\['type\_' + lang]}</span>

&#x20;             </div>

&#x20;             <p>${p\['text\_' + lang]}</p>

&#x20;             <div class="project-tags">${p\['tags\_' + lang].map(tag => `<span class="chip">${tag}</span>`).join('')}</div>

&#x20;           </article>

&#x20;         `).join('');

&#x20;       }

&#x20;       if (grids.achievements) {

&#x20;         grids.achievements.innerHTML = achievements.map(a => `

&#x20;           <article class="card reveal">

&#x20;             <div class="achievement-badge">${a.icon}</div>

&#x20;             <h3>${a\['title\_' + lang]}</h3>

&#x20;             <p>${a\['text\_' + lang]}</p>

&#x20;           </article>

&#x20;         `).join('');

&#x20;       }

&#x20;       if (grids.blog) {

&#x20;         grids.blog.innerHTML = blog.map(b => `

&#x20;           <article class="card reveal">

&#x20;             <div class="blog-top"><span class="blog-date">> ${b.date}</span></div>

&#x20;             <h3>${b\['title\_' + lang]}</h3>

&#x20;             <p>${b\['text\_' + lang]}</p>

&#x20;             <a href="${b.link}" class="blog-link">Read Log <span aria-hidden="true">→</span></a>

&#x20;           </article>

&#x20;         `).join('');

&#x20;       }

&#x20;       if (grids.reviews) {

&#x20;         grids.reviews.innerHTML = reviews.map(r => `

&#x20;           <article class="card reveal">

&#x20;             <div class="quote-mark">"</div>

&#x20;             <p style="font-style: italic; position:relative; z-index:2;">${r\['quote\_' + lang]}</p>

&#x20;             <div class="review-author">

&#x20;               <div class="review-author-img">${r.initial}</div>

&#x20;               <div class="review-author-info">

&#x20;                 <strong>${r.name}</strong>

&#x20;                 <span>${r\['role\_' + lang]}</span>

&#x20;               </div>

&#x20;             </div>

&#x20;           </article>

&#x20;         `).join('');

&#x20;       }

&#x20;     };

&#x20;     

&#x20;     renderAllContent();

&#x20;     

&#x20;     if (langToggle) {

&#x20;       langToggle.textContent = currentLang === 'en' ? '🌐 EN' : '🌐 JP';

&#x20;       langToggle.addEventListener('click', () => {

&#x20;         currentLang = currentLang === 'en' ? 'ja' : 'en';

&#x20;         localStorage.setItem('portfolio-lang', currentLang);

&#x20;         langToggle.textContent = currentLang === 'en' ? '🌐 EN' : '🌐 JP';

&#x20;         location.reload();

&#x20;       });

&#x20;     }



&#x20;     const html = document.documentElement;

&#x20;     const themeToggle = document.querySelector('.theme-toggle');

&#x20;     const savedTheme = localStorage.getItem('portfolio-theme');

&#x20;     if (savedTheme) html.setAttribute('data-theme', savedTheme);

&#x20;     

&#x20;     if (themeToggle) {

&#x20;       themeToggle.textContent = html.getAttribute('data-theme') === 'light' ? '🌙' : '☀︎';

&#x20;       themeToggle.addEventListener('click', () => {

&#x20;         const next = html.getAttribute('data-theme') === 'light' ? 'dark' : 'light';

&#x20;         html.setAttribute('data-theme', next);

&#x20;         localStorage.setItem('portfolio-theme', next);

&#x20;         themeToggle.textContent = next === 'light' ? '🌙' : '☀︎';

&#x20;       });

&#x20;     }



&#x20;     const navToggle = document.querySelector('.nav-toggle');

&#x20;     const navLinks = document.querySelector('.nav-links');

&#x20;     if (navToggle \&\& navLinks) {

&#x20;       navToggle.addEventListener('click', () => navLinks.classList.toggle('open'));

&#x20;       document.querySelectorAll('.nav-links a').forEach(link => {

&#x20;         link.addEventListener('click', () => navLinks.classList.remove('open'));

&#x20;       });

&#x20;     }



&#x20;     const observer = new IntersectionObserver((entries) => {

&#x20;       entries.forEach(entry => {

&#x20;         if (entry.isIntersecting) {

&#x20;           entry.target.classList.add('visible');

&#x20;           observer.unobserve(entry.target);

&#x20;         }

&#x20;       });

&#x20;     }, { threshold: 0.12 });

&#x20;     

&#x20;     // Setup observation after a tiny delay so dynamically created elements are caught

&#x20;     setTimeout(() => {

&#x20;       document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

&#x20;       

&#x20;       const bars = document.querySelectorAll('.bar-fill');

&#x20;       const barObserver = new IntersectionObserver((entries, obs) => {

&#x20;         entries.forEach(entry => {

&#x20;           if (entry.isIntersecting) {

&#x20;             entry.target.style.width = entry.target.dataset.value + '%';

&#x20;             obs.unobserve(entry.target);

&#x20;           }

&#x20;         });

&#x20;       }, { threshold: 0.5 });

&#x20;       bars.forEach(bar => barObserver.observe(bar));

&#x20;     }, 100);



&#x20;     const counters = document.querySelectorAll('\[data-count]');

&#x20;     const runCounters = () => {

&#x20;       counters.forEach(counter => {

&#x20;         const target = Number(counter.dataset.count);

&#x20;         const duration = 1200;

&#x20;         const startTime = performance.now();

&#x20;         const step = (time) => {

&#x20;           const progress = Math.min((time - startTime) / duration, 1);

&#x20;           counter.textContent = Math.floor(progress \* target);

&#x20;           if (progress < 1) requestAnimationFrame(step);

&#x20;         };

&#x20;         requestAnimationFrame(step);

&#x20;       });

&#x20;     };



&#x20;     const heroStats = document.querySelector('.hero-stats');

&#x20;     if (heroStats) {

&#x20;       const counterObserver = new IntersectionObserver((entries, obs) => {

&#x20;         if (entries\[0].isIntersecting) { runCounters(); obs.disconnect(); }

&#x20;       }, { threshold: 0.5 });

&#x20;       counterObserver.observe(heroStats);

&#x20;     }



&#x20;     // --- TERMINAL LOGIC ---

&#x20;     const terminalOverlay = document.getElementById('terminal-overlay');

&#x20;     const openTerminalBtn = document.getElementById('open-terminal');

&#x20;     const closeTerminalBtn = document.getElementById('close-terminal');

&#x20;     const terminalInput = document.getElementById('terminal-input');

&#x20;     const terminalOutput = document.getElementById('terminal-output');



&#x20;     if (openTerminalBtn) openTerminalBtn.addEventListener('click', () => { terminalOverlay.classList.remove('hidden'); setTimeout(() => terminalInput.focus(), 100); });

&#x20;     if (closeTerminalBtn) closeTerminalBtn.addEventListener('click', () => terminalOverlay.classList.add('hidden'));



&#x20;     if (terminalInput) {

&#x20;       terminalInput.addEventListener('keydown', (e) => {

&#x20;         if (e.key === 'Enter') {

&#x20;           const command = terminalInput.value.trim().toLowerCase();

&#x20;           terminalInput.value = '';

&#x20;           

&#x20;           const echo = document.createElement('p');

&#x20;           echo.innerHTML = `<span style="color: var(--accent-2);">guest@dishan:\~$</span> ${command}`;

&#x20;           terminalOutput.appendChild(echo);

&#x20;           

&#x20;           const response = document.createElement('p');

&#x20;           switch (command) {

&#x20;             case 'help': response.innerHTML = "Commands: <br> - <strong>whoami</strong>: User info<br> - <strong>skills</strong>: Core competencies<br> - <strong>clear</strong>: Clear screen<br> - <strong>exit</strong>: Close terminal"; break;

&#x20;             case 'whoami': response.textContent = "Dishan Sanjaya Perera - Founder \& CEO @ ALFA Network LK Pvt Ltd."; break;

&#x20;             case 'skills': response.textContent = "Network Security \[95%] | Risk Assessment \[91%] | Penetration Testing \[89%]"; break;

&#x20;             case 'clear': terminalOutput.innerHTML = ''; return;

&#x20;             case 'exit': terminalOverlay.classList.add('hidden'); return;

&#x20;             case '': return;

&#x20;             default: response.textContent = `Command not found: ${command}. Type 'help' for available commands.`; response.style.color = "#ff5555";

&#x20;           }

&#x20;           terminalOutput.appendChild(response);

&#x20;           terminalOutput.scrollTop = terminalOutput.scrollHeight;

&#x20;         }

&#x20;       });

&#x20;     }

&#x20;   </script>

&#x20; </body>

</html>

