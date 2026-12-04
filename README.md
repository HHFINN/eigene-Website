<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vulkan-Simulator – Interaktive Eruption</title>
   



    



</body>

 <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: radial-gradient(circle at 50% 80%, #2b1d2e 0%, #141b2d 45%, #070b14 100%);
            color: #ffffff;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            overflow: hidden;
        }

        /* ================= NAVIGATION & TITEL ================= */
        header {
            width: 100%;
            background: rgba(10, 15, 28, 0.9);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            padding: 12px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 30;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.3rem;
            font-weight: 800;
            letter-spacing: 0.5px;
            background: linear-gradient(90deg, #f97316, #ef4444);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .logo span {
            -webkit-text-fill-color: initial;
            font-size: 1.5rem;
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 25px;
            align-items: center;
        }

        nav a {
            color: #cbd5e1;
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
            transition: color 0.2s;
            cursor: pointer;
        }

        nav a:hover, nav a.active {
            color: #f97316;
        }

        /* ================= STEUERUNGS-PANEL ================= */
        .controls {
            background: rgba(15, 23, 42, 0.8);
            backdrop-filter: blur(10px);
            padding: 16px 28px;
            border-radius: 0 0 16px 16px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-top: none;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
            width: 92%;
            max-width: 960px;
            z-index: 20;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6);
        }

        .control-group {
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        label {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: #94a3b8;
            display: flex;
            justify-content: space-between;
        }

        label span {
            color: #f8fafc;
            font-weight: bold;
        }

        input[type="range"] {
            width: 100%;
            cursor: pointer;
            accent-color: #f97316;
        }

        #pressureRange {
            accent-color: #ef4444;
        }

        .button-group {
            display: flex;
            align-items: flex-end;
        }

        button#eruptBtn {
            width: 100%;
            padding: 11px 18px;
            font-size: 0.95rem;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: white;
            background: linear-gradient(45deg, #dc2626, #f97316);
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: transform 0.1s, box-shadow 0.2s;
            box-shadow: 0 4px 15px rgba(239, 68, 68, 0.4);
        }

        button#eruptBtn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 22px rgba(239, 68, 68, 0.7);
        }

        button#eruptBtn:active {
            transform: translateY(1px);
        }

        /* ================= SZENE & HINTERGRUND ================= */
        .scene {
            position: relative;
            width: 100%;
            flex-grow: 1;
            display: flex;
            justify-content: center;
            align-items: flex-end;
            overflow: hidden;
        }

        /* Sterne */
        .stars {
            position: absolute;
            inset: 0;
            background-image: 
                radial-gradient(1px 1px at 15% 20%, #fff, transparent),
                radial-gradient(1.5px 1.5px at 35% 12%, #fff, transparent),
                radial-gradient(1px 1px at 65% 25%, #fff, transparent),
                radial-gradient(2px 2px at 82% 15%, rgba(255,255,255,0.8), transparent),
                radial-gradient(1px 1px at 50% 35%, #fff, transparent),
                radial-gradient(1.5px 1.5px at 90% 40%, #fff, transparent);
            opacity: 0.6;
            z-index: 1;
        }

        /* Hintergrund-Berge (Silhouette) */
        .bg-mountains {
            position: absolute;
            bottom: 100px;
            width: 100%;
            height: 160px;
            background: #45495250;
            clip-path: polygon(0% 100%, 0% 60%, 18% 30%, 38% 75%, 62% 25%, 85% 65%, 100% 40%, 100% 100%);
            opacity: 0.7;
            z-index: 1;
        }

        /* Himmels-Aufhellung bei Explosion */
        .flash-overlay {
            position: absolute;
            inset: 0;
            background: radial-gradient(circle at 50% 60%, rgba(255, 140, 0, 0.45), transparent 70%);
            opacity: 0;
            pointer-events: none;
            z-index: 2;
            transition: opacity 0.15s ease-out;
        }

        /* Boden */
        .ground {
            position: absolute;
            bottom: 0;
            width: 100%;
            height: 35px;
            background: linear-gradient(to bottom, #3b1e1e, #2a170f);
            border-top: 2px solid #334155;
            z-index: 10;
        }

        /* ================= DER VULKAN (3D-LOOK) ================= */
        .volcano-wrapper {
            position: relative;
            bottom: 35px;
            display: flex;
            justify-content: center;
            align-items: flex-end;
            z-index: 4;
            --v-width: 440px;
            --v-height: 240px;
            --crater-ratio: 0.24;
            --glow-intensity: 0.2;
        }

        /* Bergkörper mit Licht- & Schattenseite */
        .volcano {
            width: var(--v-width);
            height: var(--v-height);
            /* Links leicht beleuchtet durch Lava/Mond, rechts tiefer Schatten */
            background: linear-gradient(105deg, #475569 0%, #27272a 48%, #18181b 100%);
            clip-path: polygon(
                calc(50% - var(--crater-ratio) * 50%) 0%, 
                calc(50% + var(--crater-ratio) * 50%) 0%, 
                100% 100%, 
                0% 100%
            );
            position: relative;
            transition: width 0.2s ease-out, height 0.2s ease-out, clip-path 0.2s ease-out;
        }

        /* Fels-Struktur / Grate am Berg */
        .volcano::before {
            content: '';
            position: absolute;
            inset: 0;
            background: linear-gradient(125deg, transparent 45%, rgba(0,0,0,0.45) 52%, transparent 60%),
                        linear-gradient(65deg, rgba(255,255,255,0.06) 20%, transparent 45%);
            pointer-events: none;
        }

        /* Glühende Lava-Adern & Hitze bei steigendem Druck */
        .volcano::after {
            content: '';
            position: absolute;
            inset: 0;
            background: 
                radial-gradient(circle at 50% 0%, rgba(255, 110, 0, var(--glow-intensity)) 0%, transparent 60%),
                linear-gradient(110deg, transparent 48%, rgba(239, 68, 68, calc(var(--glow-intensity) * 0.8)) 50%, transparent 52%),
                linear-gradient(75deg, transparent 35%, rgba(249, 115, 22, calc(var(--glow-intensity) * 0.6)) 36.5%, transparent 38%);
            pointer-events: none;
        }

        /* 3D-Kraterrand */
        .crater-rim {
            position: absolute;
            top: -12px;
            width: calc(var(--v-width) * var(--crater-ratio));
            height: 24px;
            background: #09090b;
            border: 3px solid #3f3f46;
            border-bottom-color: #18181b;
            border-radius: 50%;
            z-index: 5;
            overflow: hidden;
            box-shadow: 0 6px 15px rgba(0,0,0,0.8);
            transition: width 0.2s ease-out;
        }

        /* Brodelnde Lava im Krater */
        .crater-lava {
            position: absolute;
            inset: 2px;
            border-radius: 50%;
            background: radial-gradient(circle, #fef08a 15%, #f97316 55%, #b91c1c 95%);
            opacity: calc(0.3 + var(--glow-intensity) * 0.7);
            transform: scale(calc(0.85 + var(--glow-intensity) * 0.25));
            box-shadow: 0 0 20px #f97316;
            animation: pulseLava 2s infinite alternate;
        }

        @keyframes pulseLava {
            0% { filter: brightness(0.9); }
            100% { filter: brightness(1.3); }
        }

        /* ================= PARTIKEL & EFFEKTE ================= */
        #particles {
            position: absolute;
            inset: 0;
            pointer-events: none;
            z-index: 7;
        }

        .particle {
            position: absolute;
            border-radius: 50%;
            pointer-events: none;
            will-change: transform, opacity;
        }

        /* Druckwelle (Shockwave) */
        .shockwave {
            position: absolute;
            border: 3px solid rgba(255, 200, 150, 0.8);
            border-radius: 50%;
            transform: translate(-50%, -50%) scale(0.1);
            pointer-events: none;
            z-index: 6;
            animation: expandWave 0.6s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        @keyframes expandWave {
            0% { transform: translate(-50%, -50%) scale(0.1); opacity: 0.9; border-width: 6px; }
            100% { transform: translate(-50%, -50%) scale(1); opacity: 0; border-width: 1px; }
        }

        @keyframes shake {
            0% { transform: translate(1px, 1px) rotate(0deg); }
            25% { transform: translate(-2px, -1px) rotate(-0.4deg); }
            50% { transform: translate(2px, 1px) rotate(0.4deg); }
            75% { transform: translate(-1px, 2px) rotate(-0.3deg); }
            100% { transform: translate(1px, -1px) rotate(0deg); }
        }

        .shaking {
            animation: shake 0.1s infinite;
        }

        /* Info-Modal */
        .modal {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.75);
            backdrop-filter: blur(4px);
            z-index: 50;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .modal-content {
            background: #1e293b;
            border: 1px solid rgba(255,255,255,0.15);
            border-radius: 12px;
            max-width: 500px;
            padding: 25px;
            line-height: 1.6;
            color: #e2e8f0;
        }

        .modal-content h2 {
            color: #f97316;
            margin-bottom: 12px;
        }

        .close-btn {
            margin-top: 18px;
            padding: 8px 16px;
            background: #334155;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
        }
         /* nav-Modal */
        

        .modal-content h2 a{
            color: #f97316;
            margin-bottom: 12px;
            text-decoration: none;
        }

       

    </style>
</head>
<body>

    <!-- Navigation & Titel -->


    <header>
        <div class="logo">
            <span>🌋</span> Vulkan-Simulator
        </div>

        <nav>
            <ul>
                <li><a onclick="setPreset('strato')" title="Steiler, explosiver Vulkan">Stratovulkan</a></li>
                <li><a onclick="setPreset('shield')" title="Breiter, flacher Vulkan">Schildvulkan</a></li>
                <li><a onclick="setPreset('super')" title="Extrem großer Krater & maximaler Druck">Supervulkan</a></li>
                <li><a onclick="toggleModal(true, 'info')">Info & Physik</a></li>
                <li><a onclick="toggleModal(true, 'nav')">Navigation</a></li>
                
            </ul>
        </nav>
        
    </header>

    <!-- Steuerungs-Panel -->
    <div class="controls">
        <div class="control-group">
            <label>Höhe <span id="heightVal">240px</span></label>
            <input type="range" id="heightRange" min="110" max="500" value="240">
        </div>

        <div class="control-group">
            <label>Breite <span id="widthVal">5000px</span></label>
            <input type="range" id="widthRange" min="240" max="1000" value="440">
        </div>

        <div class="control-group">
            <label>Kraterbreite <span id="shapeVal">Normal</span></label>
            <input type="range" id="shapeRange" min="12" max="75" value="24">
        </div>

        <div class="control-group">
            <label>Kammerdruck <span id="pressureVal">40%</span></label>
            <input type="range" id="pressureRange" min="10" max="1000" value="40">
        </div>

        <div class="button-group">
            <button id="eruptBtn">🔥 Ausbruch starten</button>
        </div>
    </div>

    <!-- Hauptszene -->
    <div class="scene" id="scene">
        <div class="stars"></div>
        <div class="bg-mountains"></div>
        <div class="flash-overlay" id="flashOverlay"></div>
        <div id="particles"></div>
        
        <div class="volcano-wrapper" id="volcanoWrapper">
            <div class="crater-rim" id="craterRim">
                <div class="crater-lava"></div>
            </div>
            <div class="volcano" id="volcano"></div>
        </div>

        <div class="ground"></div>
    </div>

    <!-- Info-Modal -->
    <div class="modal" id="infoModal">
        <div class="modal-content">
            <h2>Wie funktioniert die Simulation?</h2>
            <p><strong>1. Vulkantypen:</strong> Wähle oben vordefinierte Vulkantypen oder forme deinen eigenen Berg über Höhe, Breite und Krateröffnung.</p>
            <p style="margin-top: 8px;"><strong>2. Magmakammer-Druck:</strong> Steigt der Druck, leuchten Risse im Gestein auf und der Berg beginnt zu beben. Bei der Explosion bestimmt der Druck die Stärke der Druckwelle, die Höhe der Aschewolke und die Anzahl der glühenden Lavabrocken.</p>
            <button class="close-btn" onclick="toggleModal(false, 'info')">Schließen</button>
        </div>
        </div>
       
<!-- nav-Modal -->
    
    <div class="modal" id="navModal">
        <div class="modal-content h2">      
    <h2><a href="Vulkane.html"> Vulkan-Startseite </a> <br></h2>
                    <button class="close-btn" onclick="toggleModal(false, 'nav')">Schließen</button>
           </div>
           </div> 
            
   
        
        </div>


    </div>

    <script>
        const volcanoWrapper = document.getElementById('volcanoWrapper');
        const craterRim = document.getElementById('craterRim');
        const particlesContainer = document.getElementById('particles');
        const scene = document.getElementById('scene');
        const flashOverlay = document.getElementById('flashOverlay');

        const heightRange = document.getElementById('heightRange');
        const widthRange = document.getElementById('widthRange');
        const shapeRange = document.getElementById('shapeRange');
        const pressureRange = document.getElementById('pressureRange');
        const eruptBtn = document.getElementById('eruptBtn');

        const heightVal = document.getElementById('heightVal');
        const widthVal = document.getElementById('widthVal');
        const shapeVal = document.getElementById('shapeVal');
        const pressureVal = document.getElementById('pressureVal');

        // Voreinstellungen über die Navigation
        function setPreset(type) {
            if (type === 'strato') {
                heightRange.value = 310;
                widthRange.value = 380;
                shapeRange.value = 16;
                pressureRange.value = 75;
            } else if (type === 'shield') {
                heightRange.value = 160;
                widthRange.value = 720;
                shapeRange.value = 35;
                pressureRange.value = 45;
            } else if (type === 'super') {
                heightRange.value = 250;
                widthRange.value = 500;
                shapeRange.value = 62,5;
                pressureRange.value = 333;
            }
            updateVolcano();
        }

        function toggleModal(show, id) {
            if (id == "info"){
            document.getElementById('infoModal').style.display = show ? 'flex' : 'none';
            } else {
                document.getElementById('navModal').style.display = show ? 'flex' : 'none';
            }

        }

        function updateVolcano() {
            const h = heightRange.value;
            const w = widthRange.value;
            const craterPercent = shapeRange.value;
            const pressure = pressureRange.value;

            volcanoWrapper.style.setProperty('--v-height', `${h}px`);
            volcanoWrapper.style.setProperty('--v-width', `${w}px`);
            volcanoWrapper.style.setProperty('--crater-ratio', craterPercent / 100);
            
            const glow = Math.max(0, (pressure - 15) / 85);
            volcanoWrapper.style.setProperty('--glow-intensity', glow);

            heightVal.textContent = `${h}px`;
            widthVal.textContent = `${w}px`;
            pressureVal.textContent = `${pressure}%`;

            if (craterPercent < 20) shapeVal.textContent = "Spitz";
            else if (craterPercent < 38) shapeVal.textContent = "Normal";
            else shapeVal.textContent = "Breit";

            if (pressure > 70) {
                volcanoWrapper.classList.add('shaking');
            } else {
                volcanoWrapper.classList.remove('shaking');
            }
        }

        [heightRange, widthRange, shapeRange, pressureRange].forEach(input => {
            input.addEventListener('input', updateVolcano);
        });

        // ================= KOMPLEXE EXPLOSION =================
        function triggerEruption() {
            const pressure = parseInt(pressureRange.value);
            const craterRect = craterRim.getBoundingClientRect();
            const sceneRect = scene.getBoundingClientRect();

            const centerX = craterRect.left + craterRect.width / 2 - sceneRect.left;
            const centerY = craterRect.top + craterRect.height / 2 - sceneRect.top;
            const craterWidth = craterRect.width;

            // 1. Himmelsblitz & Kamerabeben
            flashOverlay.style.opacity = Math.min(1, pressure / 90);
            setTimeout(() => { flashOverlay.style.opacity = 0; }, 180 + pressure * 2);

            scene.classList.add('shaking');
            setTimeout(() => scene.classList.remove('shaking'), 350 + pressure * 6);

            // 2. Druckwelle (Shockwave) ab 40% Druck
            if (pressure >= 100) {
                const wave = document.createElement('div');
                wave.classList.add('shockwave');
                const waveSize = 150 + pressure * 3.5;
                wave.style.width = `${waveSize}px`;
                wave.style.height = `${waveSize}px`;
                wave.style.left = `${centerX}px`;
                wave.style.top = `${centerY}px`;
                particlesContainer.appendChild(wave);
                setTimeout(() => wave.remove(), 650);
            }

            // 3. Partikelwellen (Sofort + leicht verzögerte Nachschübe für Realismuseffekt)
            spawnWave(centerX, centerY, craterWidth, pressure, 1.0);
            
            if (pressure > 50) {
                setTimeout(() => spawnWave(centerX, centerY, craterWidth, pressure * 0.75, 0.7), 150);
            }
            if (pressure > 80) {
                setTimeout(() => spawnWave(centerX, centerY, craterWidth, pressure * 0.5, 0.5), 320);
            }
        }

        function spawnWave(centerX, centerY, craterWidth, pressure, scaleFactor) {
            const totalParticles = Math.floor(pressure * 1.6 * scaleFactor);

            for (let i = 0; i < totalParticles; i++) {
                const spawnX = centerX + (Math.random() - 0.5) * (craterWidth * 0.75);
                const rand = Math.random();

                if (rand < 0.35) {
                    // Dichte Aschewolken
                    createAsh(spawnX, centerY, pressure, craterWidth);
                } else if (rand < 0.75) {
                    // Glühende Lavabrocken (zerspringen beim Aufprall)
                    createLavaBomb(spawnX, centerY, pressure, craterWidth);
                } else {
                    // Schnelle, helle Funken
                    createSpark(spawnX, centerY, pressure, craterWidth);
                }
            }
        }

        // Typ A: Aufsteigende, sich ausdehnende Aschewolke
        function createAsh(x, y, pressure, craterWidth) {
            const p = document.createElement('div');
            p.classList.add('particle');
            const size = Math.random() * 35 + 20;
            const shade = Math.floor(Math.random() * 40 + 30); // Dunkelgrau bis Schwarz
            p.style.width = `${size}px`;
            p.style.height = `${size}px`;
            p.style.background = `radial-gradient(circle, rgba(${shade},${shade},${shade},0.85) 20%, transparent 75%)`;
            p.style.zIndex = 5;
            particlesContainer.appendChild(p);

            const spread = Math.min(1.0, (craterWidth / 400) + 0.3);
            const angle = -Math.PI / 2 + (Math.random() - 0.5) * spread * 1.8;
            const speed = (Math.random() * 0.5 + 0.3) * (pressure * 0.14);

            let vx = Math.cos(angle) * speed;
            let vy = Math.sin(angle) * speed;
            let posX = x - size / 2;
            let posY = y - size / 2;
            let scale = 0.6;
            let opacity = 0.9;

            function animate() {
                vx *= 0.96;
                vy = vy * 0.96 - 0.04; // Steigt thermisch weiter auf
                posX += vx + (Math.random() - 0.5) * 0.8; // Leichtes Verwirbeln
                posY += vy;
                scale += 0.015;
                opacity -= 0.008;

                p.style.transform = `translate(${posX}px, ${posY}px) scale(${scale})`;
                p.style.opacity = opacity;

                if (opacity > 0) requestAnimationFrame(animate);
                else p.remove();
            }
            requestAnimationFrame(animate);
        }

        // Typ B: Schwere Lavabrocken mit Aufprall-Effekt
        function createLavaBomb(x, y, pressure, craterWidth) {
            const p = document.createElement('div');
            p.classList.add('particle');
            const size = Math.random() * (pressure / 10) + 6;
            const colors = ['#f97316', '#ef4444', '#dc2626', '#fb923c'];
            const color = colors[Math.floor(Math.random() * colors.length)];

            p.style.width = `${size}px`;
            p.style.height = `${size}px`;
            p.style.background = `radial-gradient(circle at 30% 30%, #fef08a, ${color})`;
            p.style.boxShadow = `0 0 ${size * 1.2}px ${color}`;
            p.style.zIndex = 8;
            particlesContainer.appendChild(p);

            const spread = Math.min(1.15, (craterWidth / 350) + 0.35);
            const angle = -Math.PI / 2 + (Math.random() - 0.5) * spread * 2;
            const speed = (Math.random() * 0.6 + 0.4) * (pressure * 0.22);

            let vx = Math.cos(angle) * speed;
            let vy = Math.sin(angle) * speed;
            let posX = x - size / 2;
            let posY = y - size / 2;
            const groundY = scene.clientHeight - 35;

            function animate() {
                vx *= 0.992;
                vy += 0.36; // Schwerkraft
                posX += vx;
                posY += vy;

                p.style.transform = `translate(${posX}px, ${posY}px)`;

                if (posY >= groundY) {
                    // Beim Aufprall auf dem Boden in kleine Funken zerspringen
                    for (let s = 0; s < 3; s++) {
                        createSplashSpark(posX, groundY);
                    }
                    p.remove();
                } else {
                    requestAnimationFrame(animate);
                }
            }
            requestAnimationFrame(animate);
        }

        // Typ C: Helle, schnelle Funken aus dem Krater
        function createSpark(x, y, pressure, craterWidth) {
            const p = document.createElement('div');
            p.classList.add('particle');
            const size = Math.random() * 4 + 2;
            p.style.width = `${size}px`;
            p.style.height = `${size}px`;
            p.style.background = '#fef08a';
            p.style.boxShadow = '0 0 8px #f59e0b';
            p.style.zIndex = 9;
            particlesContainer.appendChild(p);

            const spread = Math.min(1.3, (craterWidth / 300) + 0.45);
            const angle = -Math.PI / 2 + (Math.random() - 0.5) * spread * 2.2;
            const speed = (Math.random() * 0.7 + 0.5) * (pressure * 0.26);

            let vx = Math.cos(angle) * speed;
            let vy = Math.sin(angle) * speed;
            let posX = x;
            let posY = y;
            let opacity = 1;

            function animate() {
                vx *= 0.98;
                vy += 0.25;
                posX += vx;
                posY += vy;
                opacity -= 0.018;

                p.style.transform = `translate(${posX}px, ${posY}px)`;
                p.style.opacity = opacity;

                if (opacity > 0 && posY < scene.clientHeight - 35) requestAnimationFrame(animate);
                else p.remove();
            }
            requestAnimationFrame(animate);
        }

        // Kleine Spritzer beim Bodenaufprall
        function createSplashSpark(x, y) {
            const p = document.createElement('div');
            p.classList.add('particle');
            p.style.width = '3px';
            p.style.height = '3px';
            p.style.background = '#fde047';
            p.style.zIndex = 9;
            particlesContainer.appendChild(p);

            let vx = (Math.random() - 0.5) * 6;
            let vy = -(Math.random() * 4 + 2);
            let posX = x;
            let posY = y;
            let opacity = 1;

            function animate() {
                vy += 0.3;
                posX += vx;
                posY += vy;
                opacity -= 0.05;
                p.style.transform = `translate(${posX}px, ${posY}px)`;
                p.style.opacity = opacity;
                if (opacity > 0) requestAnimationFrame(animate);
                else p.remove();
            }
            requestAnimationFrame(animate);
        }

        eruptBtn.addEventListener('click', triggerEruption);
        updateVolcano();
    </script>
</body>
</html>