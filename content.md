<!DOCTYPE html>

<html lang="ru">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Мопс на Сапсане 2.0</title>

    <style>

        body {

            margin: 0;

            padding: 0;

            background: linear-gradient(180deg, #0b011d 0%, #160737 100%);

            color: #fff;

            font-family: Arial, sans-serif;

            display: flex;

            flex-direction: column;

            align-items: center;

            height: 100vh;

            overflow: hidden;

        }

        .game-screen {

            position: relative;

            width: 100%;

            flex: 1;

            display: flex;

            justify-content: center;

            align-items: center;

        }

        .train-container {

            position: relative;

            width: 90%;

            max-width: 400px;

        }

        .train {

            width: 100%;

            height: auto;

        }

        .pug {

            position: absolute;

            width: 60px;

            top: -45px;

            left: 45%;

            transition: transform 0.5s ease, top 0.5s ease;

        }

        .pug.falling {

            transform: translateY(150px) rotate(180deg);

            opacity: 0;

        }

        .dashboard {

            width: 90%;

            background: rgba(255, 255, 255, 0.03);

            border: 1px solid rgba(255, 255, 255, 0.1);

            border-radius: 12px;

            padding: 15px;

            margin-bottom: 20px;

        }

        .stats-grid {

            display: flex;

            justify-content: space-between;

            margin-bottom: 15px;

        }

        .stat-box {

            flex: 1;

            background: rgba(0, 0, 0, 0.4);

            border-radius: 8px;

            padding: 10px;

            text-align: center;

            margin: 0 5px;

            font-size: 11px;

            text-transform: uppercase;

            color: #8c82a6;

        }

        .stat-box span {

            display: block;

            font-size: 16px;

            font-weight: bold;

            margin-top: 5px;

        }

        .controls {

            display: flex;

            justify-content: space-between;

            width: 100%;

            gap: 10px;

        }

        button {

            flex: 1;

            padding: 15px 0;

            border: none;

            border-radius: 8px;

            font-weight: bold;

            color: #fff;

            font-size: 14px;

            cursor: pointer;

        }

        .btn-cruise { background: #231d4f; border: 1px solid #3c357a; }

        .btn-drift { background: #ff0055; }

        .btn-score { background: #ff0055; }

        

        /\* Цвета шансов \*/

        .chance-green { color: #00ff66 !important; }

        .chance-yellow { color: #ffcc00 !important; }

        .chance-red { color: #ff3333 !important; }

    </style>

</head>

<body>

⁢

    <div class="game-screen">

        <div class="train-container">

            <!-- Рисуем мопса при помощи эмодзи/стилей для простоты -->

            <div id="pug" class="pug">🐶🕶️</div>

            <!-- Рисуем поезд цветами флага России как на вашем фото -->

            <svg class="train" viewBox="0 0 300 60" fill="none" xmlns="http://w3.org">

                <path d="M0 30C0 13.4315 13.4315 0 30 0H270C286.569 0 300 13.4315 300 30V50H0V30Z" fill="white"/>

                <rect y="20" width="300" height="15" fill="#0039A6"/>

                <rect y="35" width="300" height="20" fill="#D52B1E" rx="5"/>

                <rect x="280" y="15" width="15" height="25" fill="#00ffff" rx="2"/>

            </svg>

        </div>

    </div>

⁢

    <div class="dashboard">

        <div class="stats-grid">

            <div class="stat-box">Скорость<span id="speed" style="color: #00ffbb;">0 км/ч</span></div>

            <div class="stat-box">Шанс Падения<span id="chance-val" class="chance-green">0%</span></div>

            <div class="stat-box">Уши мопса<span id="ears-status" style="color: #00ffbb;">Покой</span></div>

        </div>

⁢

        <div class="controls">

            <button class="btn-cruise" onclick="changeMode('cruise')">КРЕЙСЕР</button>

            <button class="btn-drift" onclick="changeMode('drift')">ДРИФТ</button>

            <button class="btn-score" onclick="addScore()">ОЧКИ</button>

        </div>

    </div>

⁢

    <!-- Фоновая музыка -->

    <audio id="bg-music" src="https://soundhelix.com" loop></audio>

⁢

    <script>

        let speed = 0;

        let score = 0;

        let musicStarted = false;

⁢

        // Включение музыки при первом тапе

        document.body.addEventListener('click', () => {

            if (!musicStarted) {

                document.getElementById('bg-music').play().catch(e => console.log("Музыка ждет клика"));

                musicStarted = true;

            }

        });

⁢

        function changeMode(mode) {

            const pug = document.getElementById('pug');

            // Сбрасываем падение, если мопс уже упал

            pug.classList.remove('falling');

            

            if (mode \=== 'drift') {

                speed = 240;

                document.getElementById('ears-status').innerText = "Развеваются!";

                calculateFallChance();

            } else {

                speed = 120;

                document.getElementById('ears-status').innerText = "Покой";

                calculateFallChance();

            }

            document.getElementById('speed').innerText = speed + " км/ч";

        }

⁢

        function calculateFallChance() {

            const chance = Math.floor(Math.random() \* 100) + 1;

            const chanceEl = document.getElementById('chance-val');

            const pug = document.getElementById('pug');

            

            chanceEl.innerText = chance + "%";

            

            // Сброс старых классов цвета

            chanceEl.className = "";

⁢

            if (chance >= 1 && chance <= 49) {

                chanceEl.classList.add('chance-green');

            } else if (chance >= 50 && chance <= 79) {

                chanceEl.classList.add('chance-yellow');

            } else if (chance >= 80 && chance <= 100) {

                chanceEl.classList.add('chance-red');

                

                // Если шанс падения от 80 до 99 — мопс падает!

                if (chance <= 99) {

                    setTimeout(() => {

                        pug.classList.add('falling');

                        document.getElementById('ears-status').innerText = "УПАЛ!";

                    }, 200);

                }

            }

        }

⁢

        function addScore() {

            score += 10;

            alert("Очки увеличены! Всего: " + score);

        }

    </script>

</body>

</html>

⁢