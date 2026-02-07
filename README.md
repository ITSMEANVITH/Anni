<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Butterfly Magic Cards</title>
    <link href="https://fonts.googleapis.com/css2?family=Shadows+Into+Light&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Segoe UI', system-ui, sans-serif;
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            transition: background-image 1.2s ease-in-out;
            overflow: hidden;
        }
        .card-container {
            position: relative;
            width: 90%;
            max-width: 380px;
            height: 520px;
            perspective: 1200px;
        }
        .card {
            position: absolute;
            inset: 0;
            background: rgba(255, 255, 255, 0.82);
            border-radius: 28px;
            box-shadow: 0 15px 40px rgba(0,0,0,0.2);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 25px 18px;
            opacity: 0;
            transform: scale(0.8) rotateX(15deg);
            transition: all 0.8s cubic-bezier(0.34, 1.56, 0.64, 1);
            cursor: pointer;
            backdrop-filter: blur(4px);
        }
        .card.active {
            opacity: 1;
            transform: scale(1) rotateX(0);
        }
        .card.pop-in {
            animation: popIn 0.9s forwards;
        }
        @keyframes popIn {
            0% { opacity: 0; transform: scale(0.7) rotate(-8deg) translateY(30px); }
            60% { opacity: 0.8; transform: scale(1.05) rotate(2deg) translateY(-10px); }
            100% { opacity: 1; transform: scale(1) rotate(0) translateY(0); }
        }
        .card-content {
            width: 100%;
            padding: 0 12px 20px;
            box-sizing: border-box;
            z-index: 2;
        }
        h1, p {
            margin: 8px 0;
            line-height: 1.55;
            word-wrap: break-word;
            word-break: break-all;
            overflow-wrap: anywhere;
            hyphens: auto;
            z-index: 2;
        }
        .hint {
            position: absolute;
            bottom: 12px;
            font-size: 0.95em;
            color: #666;
            opacity: 0.9;
            font-style: italic;
            z-index: 2;
        }
        .bouquet-img {
            max-width: 90%;
            max-height: 280px;
            opacity: 0;
            transform: scale(0.6) translateY(40px);
            transition: all 1.5s ease-out;
            margin: 20px auto;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(255, 105, 180, 0.4);
        }
        .bouquet-img.show {
            opacity: 1;
            transform: scale(1) translateY(0);
        }
        /* Card 10 special image & text style */
        .final-img {
            max-width: 85%;
            max-height: 320px;
            border-radius: 16px;
            box-shadow: 0 8px 25px rgba(255,105,180,0.4);
            margin: 15px auto;
        }
        .from-text {
            font-family: 'Shadows Into Light', cursive;
            font-size: 2.2em;
            color: #ff69b4;
            text-shadow: 0 0 15px rgba(255,105,180,0.6);
            margin-top: 15px;
            letter-spacing: 1px;
        }

        /* Card 1 */
        #card1 h1 {
            font-family: 'Shadows Into Light', cursive;
            font-size: 2.6em;
            font-weight: bold;
            color: #ff1493;
            text-shadow: 0 0 10px #ff69b4, 0 0 20px #ba55d3, 0 0 30px #8a2be2;
        }
        #card1 .word {
            opacity: 0;
            display: inline-block;
            transform: translateY(40px);
            transition: opacity 0.8s ease-out, transform 0.8s ease-out;
        }
        #card1 .word.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Card 2 */
        #card2 h1 {
            font-family: 'Shadows Into Light', cursive;
            font-size: 2.6em;
            color: #c71585;
            text-shadow: 0 0 15px #ffb6c1;
            margin-bottom: 20px;
        }
        #card2 .ranju-text {
            font-family: 'Shadows Into Light', cursive;
            font-size: 3.2em;
            background: linear-gradient(90deg, #ff69b4, #ff1493, #ba55d3);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            color: #ff1493;
            text-shadow: 0 0 25px rgba(186, 85, 211, 0.8);
            margin: 20px 0;
            letter-spacing: 3px;
        }
        #card2 .emoji {
            font-size: 7em;
            margin: 35px 0;
            color: #ff1493;
            text-shadow: 0 0 15px #ff69b4, 0 0 30px #ff1493, 0 0 45px #ba55d3;
            animation: pulse-emoji 2.5s infinite ease-in-out;
            z-index: 3;
        }

        /* Card 3 */
        #card3 h1 {
            font-family: 'Shadows Into Light', cursive;
            font-size: 3.2em;
            color: #ff69b4;
            text-shadow: 0 0 25px #ffb6c1, 0 0 40px #ff1493;
            letter-spacing: 2px;
            margin-bottom: 20px;
            z-index: 2;
        }
        #card3 .content-text {
            font-family: 'Comic Sans MS', cursive, sans-serif;
            font-size: 1.55em;
            background: linear-gradient(90deg, #ff9eca, #ff69b4, #c71585);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            color: #ff69b4;
            text-shadow: 0 0 12px rgba(255,105,180,0.4);
            line-height: 1.65;
            margin: 0 8px 20px;
            letter-spacing: 0.4px;
            z-index: 2;
        }
        #card3 .wink-emoji,
        #card3 .content-emoji {
            font-size: 5em;
            display: block;
            margin: 10px auto 0;
            color: #ff1493;
            text-shadow: 0 0 35px #ff69b4, 0 0 55px #ba55d3;
            animation: float-emoji 6s infinite ease-in-out;
            z-index: 3;
        }
        @keyframes float-emoji {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-25px) rotate(10deg); }
        }

        /* Card 4 */
        #card4 h1 {
            font-family: 'Shadows Into Light', cursive;
            font-size: 3.5em;
            color: #ff85c0;
            text-shadow: 0 0 25px #ffb6c1, 0 0 40px #ff69b4;
            letter-spacing: 3px;
            margin-bottom: 25px;
            z-index: 2;
        }
        #card4 .content-text {
            font-family: 'Shadows Into Light', cursive;
            font-size: 1.8em;
            background: linear-gradient(90deg, #ffe4e1, #ff9eca, #ff85c0);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            color: #ff85c0;
            text-shadow: 0 0 15px rgba(255, 182, 193, 0.7);
            line-height: 1.6;
            margin: 0 10px 20px;
            letter-spacing: 1px;
            z-index: 2;
        }

        /* Card 5 */
        #card5 h1 {
            font-family: 'Shadows Into Light', cursive;
            font-size: 3.2em;
            color: #ff9eca;
            text-shadow: 0 0 25px #ffb6c1, 0 0 40px #ff85c0;
            letter-spacing: 2px;
            margin-bottom: 20px;
            z-index: 2;
        }
        #card5 .content-text {
            font-family: 'Shadows Into Light', cursive;
            font-size: 1.7em;
            background: linear-gradient(90deg, #fff0f5, #ff9eca, #ff85c0);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            color: #ff9eca;
            text-shadow: 0 0 15px rgba(255, 182, 193, 0.8);
            line-height: 1.55;
            margin: 0 12px;
            letter-spacing: 1.2px;
            z-index: 2;
        }

        /* Card 6 */
        #card6 h1 {
            font-family: 'Shadows Into Light', cursive;
            font-size: 3.4em;
            color: #dda0dd;
            text-shadow: 0 0 25px #f3e5f5, 0 0 40px #c8a2c8;
            letter-spacing: 3px;
            margin-bottom: 25px;
            z-index: 2;
        }
        #card6 .content-text {
            font-family: 'Shadows Into Light', cursive;
            font-size: 1.9em;
            background: linear-gradient(90deg, #f3e5f5, #dda0dd, #c8a2c8);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            color: #dda0dd;
            text-shadow: 0 0 20px rgba(221, 160, 221, 0.7);
            line-height: 1.6;
            margin: 0 10px 20px;
            letter-spacing: 1.5px;
            animation: float-glow 5s ease-in-out infinite;
            z-index: 2;
        }
        @keyframes float-glow {
            0%, 100% { transform: translateY(0); opacity: 1; }
            50% { transform: translateY(-10px); opacity: 0.9; }
        }

        /* Card 7 */
        #card7 h1 {
            font-family: 'Shadows Into Light', cursive;
            font-size: 3.5em;
            color: #ff6b81;
            text-shadow: 0 0 25px #ff9ca8, 0 0 40px #ff4757;
            letter-spacing: 3px;
            margin-bottom: 25px;
            z-index: 2;
        }
        #card7 .content-text {
            font-family: 'Shadows Into Light', cursive;
            font-size: 1.9em;
            background: linear-gradient(90deg, #ffebee, #ff9eca, #ff4757);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            color: #ff6b81;
            text-shadow: 0 0 20px rgba(255, 107, 129, 0.6);
            line-height: 1.6;
            margin: 0 10px 20px;
            letter-spacing: 1.2px;
            z-index: 2;
        }

        /* Card 8 */
        #card8 h1 {
            font-family: 'Shadows Into Light', cursive;
            font-size: 3.2em;
            color: #ff85c0;
            text-shadow: 0 0 25px #ffb6c1, 0 0 40px #ff69b4;
            letter-spacing: 2px;
            margin-bottom: 40px;
            z-index: 2;
        }
        #card8 .no-button {
            font-family: 'Shadows Into Light', cursive;
            font-size: 2.5em;
            background: linear-gradient(90deg, #ff9eca, #ff69b4);
            color: white;
            padding: 15px 50px;
            border-radius: 50px;
            border: none;
            cursor: pointer;
            box-shadow: 0 10px 30px rgba(255,105,180,0.5);
            transition: all 0.3s;
            z-index: 3;
        }
        #card8 .no-button:active {
            transform: scale(0.95);
        }

        /* Card 9 */
        #card9 h1 {
            font-family: 'Shadows Into Light', cursive;
            font-size: 3em;
            color: #ff6b81;
            text-shadow: 0 0 25px #ffb6c1;
            margin-bottom: 20px;
            z-index: 2;
        }

        /* Card backgrounds */
        #card1 { border: 3px solid #ff9eca; background: linear-gradient(135deg, rgba(255,182,193,0.3), rgba(255,255,255,0.5)); }
        #card2 { border: 4px double #a78bfa; background: linear-gradient(to bottom, rgba(216,191,216,0.4), white); box-shadow: 0 0 30px rgba(167,139,250,0.4); }
        #card3 { border-radius: 40% 10% 30% 10%; border: 5px solid #ffd1dc; background: radial-gradient(circle, #fff0f5, white); }
        #card4 { border: none; background: linear-gradient(45deg, #ffe4e1, #f8f8ff); box-shadow: inset 0 0 40px rgba(255,182,193,0.5); }
        #card5 { border: 3px dashed #ff69b4; background: rgba(255,250,250,0.9); transform-origin: center; }
        #card5.active { animation: bounce 1.5s infinite alternate; }
        @keyframes bounce { from { transform: translateY(0); } to { transform: translateY(-10px); } }
        #card6 { border-radius: 50px; border: 6px solid #dda0dd; background: linear-gradient(to right, #f3e5f5, white); }
        #card7 { box-shadow: 0 0 50px rgba(255,105,180,0.6); background: rgba(255,228,225,0.85); }
        #card8 { border: 4px solid #ffb6c1; border-style: dotted; background: linear-gradient(135deg, #fffaf0, #ffe4e1); }
        #card9 { background: radial-gradient(circle at top, #fff0f5, white 70%); border-radius: 20px 20px 60px 60px; }
        #card10 { border: 5px double #ff1493; background: linear-gradient(to top, #ffc0cb, white); box-shadow: 0 20px 60px rgba(255,20,147,0.4); }
    </style>
</head>
<body id="body">
    <div class="card-container">
        <div class="card" id="card1">
            <h1 id="special-text">Sommmetthhing Specialll Just for Youuu <span class="emoji">✨</span></h1>
            <div class="hint">Tap to continue →</div>
        </div>
        <div class="card" id="card2">
            <h1>A Little Surprise Just for You 🌸</h1>
            <p class="ranju-text">Rrrrrrannjuuu🦋🎀!!!!!!!!!!!</p>
            <span class="emoji">✨</span>
            <div class="hint">Tap to continue →</div>
        </div>
        <div class="card" id="card3">
            <h1>Cuttie-Pieee</h1>
            <div class="card-content">
                <p class="content-text">
                    Ur chandh gwopi u look ie good ie literally nija words sak agala ninn beauty expresss madake ashtu Beautttiffull n Mesmeriziing idhiya neenu
                </p>
                <div class="wink-emoji">😉</div>
                <div class="content-emoji">🦋</div>
            </div>
            <div class="hint">Tap to continue →</div>
        </div>
        <div class="card" id="card4">
            <h1>Eyeees</h1>
            <div class="card-content">
                <p class="content-text">
                    Idhrali yashtu magic idhe andhre when i see it I'll be just lost inside it makes me melt falling again n again
                </p>
            </div>
            <div class="hint">Tap to continue →</div>
        </div>
        <div class="card" id="card5">
            <h1>Cheeeks</h1>
            <div class="card-content">
                <p class="content-text">
                    soft-soft nyc-nyc glamouring shining attractive
                </p>
            </div>
            <div class="hint">Tap to continue →</div>
        </div>
        <div class="card" id="card6">
            <h1>Your A Princessss</h1>
            <div class="card-content">
                <p class="content-text">
                    ur like a gem rare to find ur very smart intelligent beautiful loving caring adorable ela neene
                </p>
            </div>
            <div class="hint">Tap to continue →</div>
        </div>
        <div class="card" id="card7">
            <h1>Rose Day</h1>
            <div class="card-content">
                <p class="content-text">
                    Every rose reminds me of you – soft, beautiful, full of love and magic. Happy Rose Day, my forever favorite person 🌹💕
                </p>
            </div>
            <div class="hint">Tap to continue →</div>
        </div>
        <div class="card" id="card8">
            <h1>Did u receive a flower?</h1>
            <button class="no-button" id="noBtn">NO</button>
            <div class="hint">Tap anywhere else to continue</div>
        </div>
        <div class="card" id="card9">
            <h1>Here are flowers for u from my end</h1>
            <img src="https://images.pexels.com/photos/56866/garden-rose-red-pink-56866.jpeg?auto=compress&cs=tinysrgb&w=1260&h=750&dpr=2"
                 alt="Beautiful Red Rose Bouquet"
                 class="bouquet-img"
                 id="bouquetImg">
            <div class="hint">Tap anywhere to continue →</div>
        </div>
        <div class="card" id="card10">
            <h1>Special for you 💖</h1>
            <img src="https://i.ibb.co/v411p18c/IMG-20260207-133407.jpg" 
                 alt="From Anniiii" 
                 class="final-img">
            <p class="from-text">From ur Annoeeing Person Anniiii 💕</p>
            <div class="hint">Tap anywhere to loop!</div>
        </div>
    </div>

    <!-- Sweet modal for NO button -->
    <div id="sweetModal" style="display:none; position:fixed; inset:0; background:rgba(0,0,0,0.6); z-index:9999; justify-content:center; align-items:center;">
        <div style="background:white; padding:35px 45px; border-radius:25px; text-align:center; max-width:340px; box-shadow:0 15px 40px rgba(255,105,180,0.6);">
            <p style="font-family:'Shadows Into Light',cursive; font-size:2em; color:#ff69b4; margin:0 0 25px;">dw I'm their alva 💕</p>
            <button onclick="document.getElementById('sweetModal').style.display='none'" style="background:#ff69b4; color:white; border:none; padding:12px 40px; border-radius:30px; font-size:1.4em; cursor:pointer;">OK</button>
        </div>
    </div>

    <script>
        const body = document.getElementById('body');
        const cards = document.querySelectorAll('.card');
        let currentCard = 0;
        const backgrounds = [
            "https://images.rawpixel.com/image_800/cHJpdmF0ZS9sci9pbWFnZXMvd2Vic2l0ZS8yMDI0LTAxL3Jhd3BpeGVsX29mZmljZV80NV9fZmVtaW5pbmVfYnV0dGVyZmx5X2JhY2tncm91bmRfcGlua19ib3JkZXJfdl8yODQ3YzZmNy02YWM3LTRjNTUtYWM3YS1kODFiZGU4N2U2ODlfMS5qcGc.jpg",
            "https://img.freepik.com/free-vector/watercolor-colorful-butterfly-background_23-2150127741.jpg?semt=ais_hybrid&w=740&q=80",
            "https://media.craiyon.com/2025-09-11/wAMpWVcORKymbU-7CTYZiw.webp",
            "https://img.freepik.com/free-vector/watercolor-soft-pink-flower-garden-background_65186-3352.jpg?semt=ais_hybrid&w=740&q=80",
            "https://pngmagic.com/product_images/light-pink-background-with-flower-wallpaper_14b.jpeg",
            "https://img.freepik.com/free-photo/fantasy-landscape-with-butterfly_23-2151451725.jpg?semt=ais_hybrid&w=740&q=80",
            "https://images.stockcake.com/public/1/d/e/1dedd92f-17b6-4dc1-a44a-163d445c9091/cosmic-hearts-unite-stockcake.jpg",
            "https://thumbs.dreamstime.com/b/soft-pink-purple-hearts-drifting-across-sparkling-cosmic-background-evoking-romantic-celestial-love-scene-floating-358325186.jpg",
            "https://thumbs.dreamstime.com/b/delicate-pink-rose-flowers-green-fern-leaves-frame-light-beige-background-soft-floral-arrangement-creates-gentle-border-fresh-408169799.jpg",
            "https://wallpapers.com/images/hd/glitter-pink-butterfly-decoration-xupjgjq7namdxl9a.jpg"
        ];
        function showCard(index) {
            cards.forEach(c => c.classList.remove('active', 'pop-in'));
            cards[index].classList.add('active', 'pop-in');
            body.style.backgroundImage = `url(${backgrounds[index]})`;
            if (index === 0) {
                animateWords();
            }
            // Card 8: NO button shows sweet modal
            if (index === 7) {
                document.getElementById('noBtn').onclick = function(e) {
                    e.stopPropagation();
                    document.getElementById('sweetModal').style.display = 'flex';
                };
            }
            // Card 9: show red bouquet image automatically
            if (index === 8) {
                setTimeout(() => {
                    document.getElementById('bouquetImg').classList.add('show');
                }, 600); // delay for smooth reveal
            }
        }
        function animateWords() {
            const textElement = document.getElementById('special-text');
            const textContent = "Sommmetthhing Specialll Just for Youuu ✨";
            const words = textContent.split(' ');
            textElement.innerHTML = '';
            words.forEach((word, i) => {
                const span = document.createElement('span');
                span.classList.add('word');
                span.textContent = word + ' ';
                span.style.transitionDelay = `${i * 0.5}s`;
                textElement.appendChild(span);
            });
            setTimeout(() => {
                const wordSpans = textElement.querySelectorAll('.word');
                wordSpans.forEach((span, i) => {
                    setTimeout(() => {
                        span.classList.add('visible');
                    }, i * 500);
                });
            }, 500);
        }
        showCard(currentCard);
        document.querySelector('.card-container').addEventListener('click', (e) => {
            if (e.target.tagName === 'BUTTON') return;
            currentCard = (currentCard + 1) % cards.length;
            showCard(currentCard);
        });
    </script>
</body>
</html>