<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Technomagic · by Shaheer Mudassar</title>
    <!-- Fonts & Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&family=Quicksand:wght@400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            background: #0b0d1e;
            color: #e3e3fc;
            font-family: 'Quicksand', sans-serif;
            line-height: 1.6;
            overflow-x: hidden;
        }
        h1, h2, h3 {
            font-family: 'Space Grotesk', sans-serif;
            font-weight: 700;
            letter-spacing: -0.02em;
        }
        /* gear / magic background */
        .bg-whir {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background-image: radial-gradient(circle at 30% 40%, #2a2f6b 0%, #0c0f23 80%);
            z-index: -2;
        }
        .gear-overlay {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200" opacity="0.1"><path fill="none" stroke="%234b4fb0" stroke-width="1.5" d="M100 40l20 60h60l-50 35 20 60-50-35-50 35 20-60-50-35h60l20-60z"/><circle cx="100" cy="100" r="18" fill="none" stroke="%234b4fb0" stroke-width="1.5"/><circle cx="100" cy="100" r="8" fill="%234b4fb0" opacity="0.5"/></svg>') repeat;
            background-size: 120px 120px;
            z-index: -1;
            pointer-events: none;
        }
        .wrapper {
            max-width: 1200px;
            margin: 0 auto;
            padding: 1.5rem 2rem 4rem;
        }
        /* header / nav */
        .header-bar {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 0 2rem;
            border-bottom: 1px solid rgba(170, 180, 255, 0.2);
        }
        .logo {
            font-size: 2rem;
            font-weight: 700;
            background: linear-gradient(145deg, #b5c9ff, #6f8cff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .logo span {
            font-size: 1.2rem;
            background: none;
            -webkit-text-fill-color: #a5b3e0;
            font-weight: 400;
            margin-left: 0.2rem;
        }
        .nav-links a {
            color: #cdd6ff;
            margin-left: 2rem;
            text-decoration: none;
            font-weight: 600;
            transition: 0.2s;
            border-bottom: 2px solid transparent;
            padding-bottom: 4px;
        }
        .nav-links a:hover {
            border-bottom-color: #8a9cff;
            color: white;
        }
        /* HERO */
        .hero {
            display: flex;
            flex-wrap: wrap;
            gap: 3rem;
            margin: 4rem 0 5rem;
            align-items: center;
        }
        .hero-text {
            flex: 1 1 300px;
        }
        .hero-text .tagline {
            color: #b3c2ff;
            font-size: 1.2rem;
            border-left: 4px solid #5f7bff;
            padding-left: 1.2rem;
            margin-bottom: 1.5rem;
        }
        .hero-text h1 {
            font-size: 4rem;
            line-height: 1;
            background: linear-gradient(to right, #f0e9ff, #b7cbff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .hero-text .author-badge {
            font-size: 1.5rem;
            color: #ccd9ff;
            margin-bottom: 1.8rem;
        }
        .hero-text .author-badge i {
            color: #ffd966;
            margin-right: 0.5rem;
        }
        .hero-desc {
            font-size: 1.2rem;
            max-width: 500px;
            margin-bottom: 2rem;
            color: #cfdcff;
        }
        .btn-group {
            display: flex;
            gap: 1.2rem;
            flex-wrap: wrap;
        }
        .btn {
            background: rgba(25, 30, 60, 0.8);
            border: 1px solid #4060c0;
            padding: 0.9rem 2rem;
            border-radius: 50px;
            font-weight: 700;
            color: white;
            text-decoration: none;
            backdrop-filter: blur(6px);
            transition: 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 0.7rem;
        }
        .btn-primary {
            background: #3f54c7;
            border-color: #8ca3ff;
            box-shadow: 0 8px 18px rgba(0, 30, 200, 0.3);
        }
        .btn-primary:hover {
            background: #5b70e0;
            transform: scale(1.05);
        }
        .btn-outline:hover {
            background: rgba(70, 90, 200, 0.3);
            border-color: #96abff;
        }
        .hero-cover {
            flex: 0 1 320px;
            background: rgba(15, 20, 45, 0.7);
            backdrop-filter: blur(8px);
            border: 2px solid #354fac;
            border-radius: 30px;
            padding: 2rem 1.5rem;
            text-align: center;
            box-shadow: 0 30px 40px rgba(0,0,0,0.6);
        }
        .cover-glow {
            font-size: 5rem;
            filter: drop-shadow(0 0 15px #7590ff);
            margin-bottom: 1rem;
        }
        .cover-glow i {
            color: #d7deff;
        }
        .cover-glow span {
            font-size: 3rem;
            margin: 0 0.3rem;
        }
        .book-icons {
            display: flex;
            justify-content: center;
            gap: 1.8rem;
            font-size: 1.5rem;
            color: #b8c7ff;
        }
        .bunny-msg {
            background: #151d3d;
            border-radius: 40px;
            padding: 0.6rem 1.4rem;
            font-size: 1.1rem;
            display: inline-block;
            border: 1px solid #788eff;
        }
        /* characters grid */
        .section-title {
            font-size: 2.8rem;
            margin: 4rem 0 2rem;
            background: linear-gradient(145deg, #c7d4ff, #98abff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .char-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 2rem;
            margin: 3rem 0;
        }
        .char-card {
            background: rgba(18, 22, 55, 0.7);
            backdrop-filter: blur(4px);
            border: 1px solid #3a4799;
            border-radius: 30px;
            padding: 2rem 1rem;
            transition: 0.3s;
            text-align: center;
            box-shadow: 0 18px 25px -15px #000;
        }
        .char-card:hover {
            border-color: #9cb0ff;
            transform: translateY(-8px);
            background: #1e255e;
        }
        .char-avatar {
            font-size: 3.5rem;
            margin-bottom: 0.5rem;
        }
        .power-tag {
            background: #282f6b;
            border-radius: 40px;
            padding: 0.3rem 1rem;
            font-size: 0.9rem;
            display: inline-block;
            margin: 1rem 0 0.5rem;
            color: #cedcff;
        }
        /* pixel / game chapter */
        .pixel-chapter {
            background: #0e123bb0;
            border: 3px dashed #5d73dd;
            border-radius: 50px;
            padding: 2.5rem 2rem;
            margin: 4rem 0;
            backdrop-filter: blur(6px);
        }
        .pixel-flex {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
            align-items: center;
        }
        .pixel-block {
            flex: 1 1 200px;
            font-size: 4rem;
            text-align: center;
        }
        .pixel-block small {
            display: block;
            font-size: 0.8rem;
            color: #b3bef5;
        }
        .sword-name {
            font-family: monospace;
            font-size: 1rem;
            background: #121b47;
            padding: 0.5rem 1rem;
            border-radius: 60px;
            border: 1px solid #778cff;
            max-width: 400px;
            margin: 1rem 0;
            word-break: break-word;
        }
        /* quotes */
        .quote-box {
            background: #111639;
            border-left: 10px solid #6e89ff;
            padding: 2rem;
            border-radius: 2rem 2rem 2rem 0;
            margin: 3rem 0;
            font-style: italic;
        }
        /* about author */
        .author-section {
            display: flex;
            flex-wrap: wrap;
            gap: 2.5rem;
            background: #141b48;
            border-radius: 70px;
            padding: 2.5rem;
            margin: 4rem 0;
            align-items: center;
        }
        .author-emoji {
            font-size: 7rem;
            filter: drop-shadow(0 0 10px gold);
            background: #212b70;
            border-radius: 60%;
            padding: 0.5rem;
        }
        .author-bio p {
            margin: 0.7rem 0;
        }
        .mit-dream {
            color: #ffd966;
            font-weight: bold;
        }
        .acknowledge {
            background: #1d2357;
            padding: 1rem 2rem;
            border-radius: 100px;
            margin: 2rem 0;
        }
        /* footer */
        .footer {
            margin-top: 5rem;
            border-top: 1px solid #2f3870;
            padding: 2rem 0 1rem;
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            color: #98a3dd;
        }
        .coming-soon {
            background: #332c6b;
            border-radius: 60px;
            padding: 0.4rem 1.8rem;
            font-weight: 700;
            border: 1px solid #ffb870;
            color: #ffdaa0;
        }
        .small-note {
            font-size: 0.9rem;
            color: #aab1e6;
        }
        .glow {
            text-shadow: 0 0 8px #aab9ff;
        }
        @media (max-width: 700px) {
            .hero-text h1 { font-size: 3rem; }
            .nav-links a { margin-left: 1rem; }
        }
    </style>
</head>
<body>
    <div class="bg-whir"></div>
    <div class="gear-overlay"></div>

    <div class="wrapper">
        <!-- header -->
        <header class="header-bar">
            <div class="logo">⚙️ TECHNO·MAGIC <span>— by Shaheer</span></div>
            <div class="nav-links">
                <a href="#story">story</a>
                <a href="#rulers">rulers</a>
                <a href="#pixel">pixel world</a>
                <a href="#author">author</a>
            </div>
        </header>

        <!-- Hero -->
        <section class="hero">
            <div class="hero-text">
                <div class="tagline"><i class="fas fa-wand-sparkles"></i> 2025 · middle-grade fantasy</div>
                <h1>TECHNOMAGIC</h1>
                <div class="author-badge"><i class="fas fa-crown"></i> Shaheer Mudassar (age 8)</div>
                <p class="hero-desc">Max, Ryan & Alora rule Magitech Manor — where gears talk, bunnies advise, and a stubborn wizard Alma vows to destroy them. Tech, magic & talking bunnies collide.</p>
                <div class="btn-group">
                    <a href="#" class="btn btn-primary"><i class="fas fa-book-open"></i> read chapter 1</a>
                    <a href="#" class="btn btn-outline"><i class="fas fa-fire"></i> meet Alma</a>
                </div>
                <div style="margin-top: 1.8rem;">
                    <span class="bunny-msg"><i class="fas fa-carrot"></i> Snower & Fluff say: “left ahead … danger waits”</span>
                </div>
            </div>
            <div class="hero-cover">
                <div class="cover-glow">
                    <i class="fas fa-cogs"></i><span>📖</span><i class="fas fa-feather"></i>
                </div>
                <h2 style="color:#d2d9ff;">Magitech Manor</h2>
                <div class="book-icons">
                    <i class="fas fa-robot"></i>
                    <i class="fas fa-dragon"></i>
                    <i class="fas fa-paw"></i>
                </div>
                <p style="margin:1rem 0 0; font-size:0.95rem;">3 rulers · 1 talking owl · 33 days</p>
                <hr style="border-color:#33418f; margin:1rem 0;">
                <p><i class="fas fa-quote-left"></i> I must destroy the rulers of Magitech!<br> —Alma, the Male Witch</p>
            </div>
        </section>

        <!-- characters / rulers -->
        <h2 class="section-title" id="rulers">⚡ the rulers · 8 years old</h2>
        <div class="char-grid">
            <div class="char-card"><div class="char-avatar">👦🏻🔧</div><h3>Max</h3><p>wild ideas · portable 3D printer · “never know when you need a gadget”</p><span class="power-tag">invents anything</span></div>
            <div class="char-card"><div class="char-avatar">🧠🔓</div><h3>Ryan</h3><p>puzzle mind · property manipulation (thin/thick) · green = unlock, red = bring to life</p><span class="power-tag">logic shaper</span></div>
            <div class="char-card"><div class="char-avatar">❄️🐇</div><h3>Alora</h3><p>snow globe with Snower (serious) & Fluff (silly) · endless advice</p><span class="power-tag">bunny wisdom</span></div>
            <div class="char-card"><div class="char-avatar">🦉⚡</div><h3>Oliver & Alma</h3><p>owl sidekick · Alma: stubborn wizard, fainting spells turned to rage</p><span class="power-tag">“Male witch”</span></div>
        </div>

        <!-- pixel / game world chapter 4 -->
        <div class="pixel-chapter" id="pixel">
            <div class="pixel-flex">
                <div class="pixel-block">🟧🟧<br><small>block world</small></div>
                <div>
                    <h2 style="color:#f5e67c;">⬜ good ol’ game ⬜</h2>
                    <p>10 jumping pads · 10 speed pads · 3 tries. They turned one block tall! Faced the spider boss (100 hearts, half zombie half skeleton).</p>
                    <div class="sword-name"><i class="fas fa-sword"></i> Swordy, the Ultra‑Fighting Laisereye 200x, Pro‑Enchanted, Unpointioned 2000x, Mega High‑Tech Netherite Loyal … 2,000,000,000x</div>
                </div>
                <div class="pixel-block">🕷️💀<br><small>100 hearts</small></div>
            </div>
        </div>

        <!-- quote: Alma's curse -->
        <div class="quote-box">
            <i class="fas fa-quote-right" style="font-size:2rem; opacity:0.7;"></i>
            <p style="font-size:1.5rem;">“For years, a sickness plagued me... I must destroy the sources of it: the rulers of Magitech!”</p>
            <p>— Alma, on the front page of the newsbook</p>
        </div>

        <!-- journey highlights in columns -->
        <h2 class="section-title" id="story">🗝️ the adventure</h2>
        <div style="display: flex; flex-wrap: wrap; gap: 2rem; margin-bottom: 3rem;">
            <div style="flex:1; min-width:200px;"><i class="fas fa-tree"></i> <strong>Whispering Woods</strong><br>three paths: Thunder Thighs, Fire Fun, Treasure Time (wrong choice → cage)</div>
            <div style="flex:1; min-width:200px;"><i class="fas fa-crown"></i> <strong>177,775 steps</strong><br>moving stairs, one month prison, giant robot smash</div>
            <div style="flex:1; min-width:200px;"><i class="fas fa-skull"></i> <strong>Alma's tower</strong><br>death potions, nullification, last‑second power: thicken air around Alma</div>
        </div>

        <!-- spoiler: victory & new district -->
        <div style="background: #12193f; border-radius: 40px; padding: 2rem; border: 1px solid #5065d3;">
            <p><i class="fas fa-check-circle" style="color:#7efa9a;"></i> <strong>the fainting burned away forever</strong> – mismanaged magic, not power. They return after 33 days, Magitech becomes district <strong>Technomagic</strong> in Domada (later renamed Magidom).</p>
            <p class="small-note" style="margin-top:1rem;">⚙️ Nolan & Lily succeed the mayor · Oliver still searches for his sister Samantha.</p>
        </div>

        <!-- about author -->
        <h2 class="section-title" id="author">🧙 about Shaheer</h2>
        <div class="author-section">
            <div class="author-emoji">👦🏽🚀</div>
            <div class="author-bio">
                <p><strong>Muhammad Shaheer Mudassar</strong> · born Oct 1, 2016 · 4th grade author.</p>
                <p>🇸🇦 lived in Saudi Arabia, dreams of <span class="mit-dream">MIT & Massachusetts</span>. Loves Minecraft, Alexa, and reading. Wrote <em>Technomagic</em> manuscript on Sep 19, 2025. YouTube: TheRedRaven (@realredgameded).</p>
                <p><i class="fas fa-heart" style="color:#ff8080;"></i> “My mother encouraged me, gave me the notebook. Thanks to Khala Jani for proofreading.”</p>
            </div>
        </div>

        <!-- sequel tease -->
        <div style="display: flex; justify-content: space-between; align-items: center; background: #1c235b; padding: 1rem 2rem; border-radius: 100px; margin: 2rem 0;">
            <span><i class="fas fa-owl"></i> Oliver's sister = <strong>Samantha</strong></span>
            <span class="coming-soon"><i class="fas fa-star"></i> Technomagic: Samantha's revenge · October 2025</span>
        </div>

        <!-- dictionary snippet & PS -->
        <div class="acknowledge">
            <p><span style="font-weight:bold;">📚 dictionary:</span> Magitech · 3D Printer (creates objects higher than -1,000,000 m) · Property Manipulation · Nullification Potion.</p>
            <p class="small-note">P.S. Keep an eye on Oliver. He still hasn't found his sister, Samantha.</p>
        </div>

        <!-- footer with publish simulation -->
        <footer class="footer">
            <div>© 2025 Shaheer Mudassar · All rights reserved · This is a work of fiction.</div>
            <div><i class="fas fa-globe"></i> technomagicbook.com (you can build it!)</div>
        </footer>

        <!-- how to publish / code hint -->
        <div style="margin: 2rem 0 0; background: #0a0e28; border-radius: 30px; padding: 1.8rem; border: 1px solid #3050b0;">
            <h3 style="color:#bbd0ff;"><i class="fas fa-code"></i> want to publish this site?</h3>
            <p style="display: flex; gap: 1rem; flex-wrap: wrap;">
                <span style="background:#192350; padding:0.4rem 1.2rem; border-radius:60px;">1. Buy domain (or use GitHub Pages)</span>
                <span style="background:#192350; padding:0.4rem 1.2rem; border-radius:60px;">2. Upload HTML/CSS to hosting</span>
                <span style="background:#192350; padding:0.4rem 1.2rem; border-radius:60px;">3. Share on social @TheRedRaven</span>
            </p>
            <p class="small-note">This page is fully responsive — ready to deploy. Add your own illustrations later.</p>
            <!-- tiny interactive -->
            <div style="margin-top:1rem;" onclick="alert('Tech, magic & bunnies — unstoppable!')">
                <i class="fas fa-mouse-pointer"></i> click for <strong>rulers' motto</strong>
            </div>
        </div>

        <!-- the end -->
        <div style="text-align: center; margin-top: 5rem; font-size: 1.4rem;">
            <span style="background:#3d479b; padding:0.3rem 2rem; border-radius: 60px;">⚡ THE END? just the beginning ⚡</span>
            <p class="small-note" style="margin-top:1rem;">Max: “Tech, magic, and bunnies. That's all it takes.”</p>
        </div>
    </div>

    <!-- a tiny confetti / interactive snow globe effect (simple) -->
    <script>
        // just a tiny interactive flavour: bunny message on snow globe click
        document.querySelectorAll('.char-card')[2]?.addEventListener('click', function() {
            alert('❄️🐇 Snower & Fluff do a cartwheel: “They say we’re brave. But also careful.”');
        });
        // show sword name on click
        document.querySelector('.sword-name')?.addEventListener('click', function() {
            this.style.backgroundColor = '#2d3790';
            this.style.transition='0.3s';
            alert('Swordy, the Ultra-Fighting Laisereye 200x ... fully charged!');
        });
    </script>
</body>
</html>
