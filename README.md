
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Echa!</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Pacifico&display=swap');

        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 99%, #fad0c4 100%);
            overflow: hidden;
            font-family: 'Dancing Script', cursive;
        }

        /* Container for the whole scene */
        .scene {
            position: relative;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }

        /* The Birds */
        .birds-container {
            position: absolute;
            top: -60px;
            width: 300px;
            display: flex;
            justify-content: space-between;
            z-index: 10;
            font-size: 60px;
        }

        .bird {
            animation: birdHover 2s infinite ease-in-out;
            filter: drop-shadow(0 5px 5px rgba(0,0,0,0.2));
        }

        .bird.left { transform: rotate(-10deg); }
        .bird.right { transform: rotate(10deg); }

        @keyframes birdHover {
            0%, 100% { transform: translateY(0) rotate(var(--r)); }
            50% { transform: translateY(-10px) rotate(var(--r)); }
        }

        /* The Envelope */
        .envelope {
            position: relative;
            width: 320px;
            height: 220px;
            background-color: #fff;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
            cursor: pointer;
            transition: transform 0.3s;
            z-index: 5;
        }

        .envelope:hover {
            transform: translateY(-5px);
        }

        /* The Flap of the envelope */
        .flap {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100px;
            background-color: #f0f0f0;
            border-top-left-radius: 10px;
            border-top-right-radius: 10px;
            transform-origin: top;
            transition: transform 0.6s ease-in-out;
            z-index: 6;
            border-bottom: 1px solid #ddd;
        }

        /* Triangle shape for the flap using CSS borders */
        .flap::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 0;
            height: 0;
            border-style: solid;
            border-width: 0 160px 100px 160px;
            border-color: transparent transparent #fff transparent;
            transform-origin: top;
        }
        
        /* Inner triangle shadow */
        .flap::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 0;
            height: 0;
            border-style: solid;
            border-width: 0 160px 100px 160px;
            border-color: transparent transparent #e6e6e6 transparent;
            transform: translateY(1px); /* slight offset */
        }

        /* The Letter Content */
        .letter {
            position: absolute;
            top: 10px;
            left: 20px;
            width: 280px;
            height: 180px;
            background-color: #fff;
            border-radius: 5px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 10px;
            box-sizing: border-box;
            opacity: 0;
            transform: translateY(20px);
            transition: all 0.8s ease-in-out 0.4s; /* Delay to wait for flap */
            z-index: 4;
            overflow: hidden;
        }

        .letter-content {
            font-size: 18px;
            color: #d6336c;
            line-height: 1.4;
            white-space: pre-wrap; /* Preserves line breaks */
        }

        /* Open State Classes */
        .envelope.open .flap {
            transform: rotateX(180deg);
        }

        .envelope.open .letter {
            opacity: 1;
            transform: translateY(-80px) scale(1.1);
            z-index: 7;
        }

        /* The Teddy Bear */
        .bear-container {
            margin-top: 50px;
            font-size: 80px;
            opacity: 0;
            transition: opacity 1s ease-in-out 1s; /* Appears after card opens */
        }

        .bear-container.visible {
            opacity: 1;
            animation: bearDance 1s infinite;
        }

        @keyframes bearDance {
            0%, 100% { transform: scale(1) rotate(0deg); }
            25% { transform: scale(1.1) rotate(-5deg); }
            75% { transform: scale(1.1) rotate(5deg); }
        }

        /* Floating Elements (Balloons & Hearts) */
        .floater {
            position: absolute;
            bottom: -100px;
            font-size: 30px;
            animation: floatUp linear forwards;
            z-index: 1;
        }

        @keyframes floatUp {
            0% {
                transform: translateY(0) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(-120vh) rotate(360deg);
                opacity: 0;
            }
        }

        /* Instructions */
        .instruction {
            position: absolute;
            bottom: 20px;
            color: #fff;
            font-family: sans-serif;
            font-size: 14px;
            opacity: 0.7;
        }

    </style>
</head>
<body>

    <div class="scene">
        <!-- Birds -->
        <div class="birds-container">
            <div class="bird left" style="--r: -10deg;">🦜</div>
            <div class="bird right" style="--r: 10deg;">🦜</div>
        </div>

        <!-- Envelope -->
        <div class="envelope" id="envelope" onclick="openCard()">
            <div class="flap"></div>
            <div class="letter">
                <div class="letter-content">
Happy Birthday, Echa. 🎂💞

Today isn't just about celebrating the day you were born… it's about celebrating the light you bring into my life.

Before you, my days were just normal days. But after you, everything feels different — brighter, softer, more meaningful. You don't even realize how much your smile heals me and how much your presence comforts my heart.

I don’t know what the future holds, but I know one thing — I’m grateful that in this lifetime, I got to know someone as special as you.

On your birthday, I don’t just wish you happiness… I wish you a life full of dreams coming true, strength when things get hard, and love that always makes you feel safe.

And silently, from my heart… I’ll always wish to be someone who makes your world a little more beautiful. 💖✨
                </div>
            </div>
        </div>

        <!-- Teddy Bear -->
        <div class="bear-container" id="bear">
            🐻
        </div>
    </div>

    <div class="instruction">Click the envelope to open!</div>

    <!-- Audio Element -->
    <audio id="birthdaySong" loop>
        <source src="https://www.happybirthdayaudio.com/song/traditional-happy-birthday-song" type="audio/mpeg">
        Your browser does not support the audio element.
    </audio>

    <script>
        let isOpened = false;

        function openCard() {
            if (isOpened) return;
            isOpened = true;

            const envelope = document.getElementById('envelope');
            const bear = document.getElementById('bear');
            const song = document.getElementById('birthdaySong');

            // 1. Open the envelope
            envelope.classList.add('open');

            // 2. Start the floating balloons/hearts
            startFloating();

            // 3. Show the bear and play music
            setTimeout(() => {
                bear.classList.add('visible');
                song.volume = 0.8; 
                song.play().catch(error => console.log("Audio play failed (browser policy): ", error));
            }, 1000);
        }

        function startFloating() {
            const symbols = ['🎈', '❤️', '💖', '💕', '🎀', '✨'];
            const colors = ['#ff4d4d', '#ff9a9e', '#fad0c4', '#a18cd1', '#fbc2eb'];

            setInterval(() => {
                createFloater();
            }, 300); // Create a new item every 300ms
        }

        function createFloater() {
            const floater = document.createElement('div');
            floater.classList.add('floater');
            
            // Randomize content
            const symbols = ['🎈', '❤️', '💖', '💕', '✨'];
            const randomSymbol = symbols[Math.floor(Math.random() * symbols.length)];
            floater.innerText = randomSymbol;
            
            // Randomize position
            const randomLeft = Math.random() * 100;
            floater.style.left = randomLeft + 'vw';
            
            // Randomize animation speed
            const duration = Math.random() * 3 + 4; // 4 to 7 seconds
            floater.style.animationDuration = duration + 's';
            
            document.body.appendChild(floater);

            // Remove element after animation to keep DOM clean
            setTimeout(() => {
                floater.remove();
            }, duration * 1000);
        }
    </script>
</body>
</html>
```
