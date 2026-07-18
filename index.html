<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>🪖戦車体格差シミュレーター</title>
    <style>
        :root { --panel-width: 300px; }
        body { margin: 0; font-family: 'Helvetica Neue', Arial, "Hiragino Kaku Gothic ProN", "Hiragino Sans", Meiryo, sans-serif; background: #ffffff; overflow: hidden; }
        #ui-panel {
            position: absolute; top: 10px; left: 10px; width: var(--panel-width);
            background: rgba(255, 255, 255, 0.95); padding: 15px;
            border-radius: 15px; z-index: 100; box-shadow: 0 8px 32px rgba(0,0,0,0.1);
            max-height: calc(100vh - 40px); overflow-y: auto;
            border: 1px solid rgba(255,255,255,0.3); backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px);
            touch-action: auto;
        }
        #canvas-container { width: 100vw; height: 100vh; cursor: move; touch-action: none; }

        @media screen and (max-width: 480px) { :root { --panel-width: 85vw; } }
        
        @media screen and (orientation: landscape) and (max-height: 500px) {
            :root { --panel-width: 260px; }
            #ui-panel { top: 5px; left: 5px; padding: 10px; max-height: calc(100vh - 10px); }
            .app-title { font-size: 1.1rem; }
            .input-group { padding: 8px; margin-bottom: 5px; }
        }

        .panel-header { display: flex; justify-content: space-between; align-items: center; cursor: pointer; user-select: none; }
        .toggle-text { font-size: 12px; font-weight: bold; color: #666; background: #eee; padding: 2px 8px; border-radius: 10px; }
        .collapsed #ui-content { display: none; }

        .app-title { font-size: 1.4rem; margin: 0; color: #333; text-align: center; font-weight: bold; flex-grow: 1; }
        .app-description { font-size: 11px; color: #777; margin-top: 8px; margin-bottom: 5px; line-height: 1.5; text-align: center; }
        
        .app-disclaimer { 
            font-size: 9px; 
            color: #aaa; 
            margin-bottom: 12px; 
            line-height: 1.4; 
            text-align: left;
            background: #f9f9f9;
            padding: 8px;
            border-radius: 8px;
        }

        .input-group { display: flex; flex-direction: column; gap: 8px; padding: 12px; border-radius: 12px; margin-bottom: 10px; }
        .group-a { background: #fff5f0; border: 1px solid #ffe0d0; }
        .group-b { background: #f0f7ff; border: 1px solid #d0e7ff; }
        .group-tank { background: #f0fdf4; border: 1px solid #bbf7d0; }
        .section-header { display: flex; align-items: center; gap: 8px; margin-bottom: 3px; }
        .section-header strong { font-size: 15px; color: #444; }
        .input-row { display: flex; gap: 8px; align-items: flex-end; width: 100%; }
        .input-item { display: flex; flex-direction: column; flex: 1; min-width: 0; }
        .hint { font-size: 10px; color: #999; margin-bottom: 2px; font-weight: bold; }
        input, select { padding: 8px; border: 1px solid #ccc; border-radius: 6px; font-size: 14px; background: white; color: #333; width: 100%; box-sizing: border-box; }
        
        input:disabled, select:disabled { background: #f0f0f0; color: #888; cursor: not-allowed; }

        input[type="number"]::-webkit-outer-spin-button,
        input[type="number"]::-webkit-inner-spin-button {
            -webkit-appearance: none;
            margin: 0;
        }
        input[type="number"] { -moz-appearance: textfield; }

        .color-picker { width: 100%; height: 38px; border: 2px solid #999; border-radius: 4px; cursor: pointer; padding: 0; background: none; appearance: none; -webkit-appearance: none; }
        
        .anim-controls {
            display: flex;
            gap: 5px;
            width: 100%;
            background: #eee;
            padding: 3px;
            border-radius: 8px;
            box-sizing: border-box;
            margin-bottom: 10px;
        }
        .btn-anim {
            flex: 1;
            padding: 8px 5px;
            font-size: 12px;
            font-weight: bold;
            border: none;
            background: transparent;
            color: #666;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.2s;
            outline: none;
            text-align: center;
        }
        .btn-anim.active {
            background: #ffffff;
            color: #333;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
        }

        .switch-btn { width: 100%; padding: 12px; background: #333; color: white; border: none; border-radius: 25px; font-weight: bold; cursor: pointer; transition: 0.2s; font-size: 14px; -webkit-tap-highlight-color: transparent; margin-bottom: 10px; }
        .switch-btn:active { background: #000; transform: scale(0.98); }
        .swap-btn { margin-bottom: 5px; }

        .share-btn { 
            width: 100%; padding: 12px; background: #000; color: white; border: none; border-radius: 10px; 
            font-weight: bold; cursor: pointer; transition: 0.2s; font-size: 13px; 
            display: flex; align-items: center; justify-content: center; gap: 8px;
            text-decoration: none; margin-top: 10px;
        }
        .share-btn:active { transform: scale(0.98); opacity: 0.8; }

        .other-tools-link { margin-top: 20px; padding: 10px; background: #f9f9f9; border-radius: 10px; text-align: center; }
        .other-tools-link a { text-decoration: none; color: #333; font-size: 12px; font-weight: bold; border: 2px solid #333; padding: 8px 15px; border-radius: 30px; display: inline-block; transition: 0.3s; margin: 4px; }
        .other-tools-link a:hover { background: #333; color: #fff; }

        .usage-notes { font-size: 10px; color: #999; margin-top: 12px; line-height: 1.5; text-align: center; }

        .info-box { background: #ffffff; padding: 15px; border-radius: 12px; margin-top: 12px; border: 1px solid #eee; box-shadow: inset 0 2px 4px rgba(0,0,0,0.02); }
        .info-row { display: flex; justify-content: space-between; align-items: baseline; padding: 6px 0; }
        .info-row:not(:last-child) { border-bottom: 1px dashed #eee; margin-bottom: 4px; }
        .info-label { color: #555; font-size: 12px; font-weight: bold; display: flex; align-items: center; gap: 4px; }
        .info-value { font-weight: 800; font-size: 18px; color: #2c3e50; font-variant-numeric: tabular-nums; }
        .unit { font-size: 11px; margin-left: 3px; color: #7f8c8d; font-weight: normal; }
        
        #view-label { position: absolute; top: 15px; right: 15px; background: rgba(0,0,0,0.7); color: white; padding: 8px 16px; border-radius: 20px; font-size: 12px; font-weight: bold; z-index: 100; pointer-events: none; }
        .crosshair { position: absolute; top: 50%; left: 50%; width: 20px; height: 20px; border: 2px solid rgba(0,0,0,0.15); border-radius: 50%; transform: translate(-50%, -50%); pointer-events: none; }
    </style>
</head>
<body>

<div id="ui-panel">
    <div class="panel-header" onclick="togglePanel()">
        <h1 class="app-title">🪖戦車体格差シミュレーター</h1>
        <span id="toggle-text" class="toggle-text">閉じる</span>
    </div>

    <div id="ui-content">
        <p class="app-description">戦車との体格差を比較します。</p>
        
        <div class="input-group group-a">
            <div class="section-header"><strong>A</strong></div>
            <div class="input-row">
                <div class="input-item"><span class="hint">名前</span><input type="text" id="nameA" placeholder="名前A" oninput="updateScene()"></div>
                <div class="input-item" style="flex: 0.6;"><span class="hint">性別</span><select id="genderA" onchange="updateScene()"><option value="male">男</option><option value="female" selected>女</option></select></div>
            </div>
            <div class="input-row">
                <div class="input-item"><span class="hint">身長 (cm)</span><input type="number" id="heightA" value="158.0" step="0.1" oninput="updateScene()"></div>
                <div class="input-item" style="flex: 0.35;"><span class="hint">色</span><input type="color" id="colorA" class="color-picker" value="#ffcc99" oninput="updateScene()"></div>
            </div>
        </div>

        <div class="input-group group-b">
            <div class="section-header"><strong>B</strong></div>
            <div class="input-row">
                <div class="input-item"><span class="hint">名前</span><input type="text" id="nameB" placeholder="名前B" oninput="updateScene()"></div>
                <div class="input-item" style="flex: 0.6;"><span class="hint">性別</span><select id="genderB" onchange="updateScene()"><option value="male" selected>男</option><option value="female">女</option></select></div>
            </div>
            <div class="input-row">
                <div class="input-item"><span class="hint">身長 (cm)</span><input type="number" id="heightB" value="171.5" step="0.1" oninput="updateScene()"></div>
                <div class="input-item" style="flex: 0.35;"><span class="hint">色</span><input type="color" id="colorB" class="color-picker" value="#ffad60" oninput="updateScene()"></div>
            </div>
        </div>

        <div class="input-group group-tank">
            <div class="section-header"><strong>戦車</strong></div>
            <div class="input-row">
                <div class="input-item">
                    <span class="hint">プリセット選択</span>
                    <select id="tankPreset" onchange="selectTankPreset()">
                        <option value="custom">カスタム（自由入力）</option>
                        <option value="iii">III号戦車</option>
                        <option value="iv" selected>IV号戦車</option>
                        <option value="panther">パンター</option>
                        <option value="tiger">ティーガーI</option>
                        <option value="tiger2">ティーガーII</option>
                        <option value="sherman">シャーマン</option>
                        <option value="t34">T-34/85</option>
                        <option value="is2">IS-2</option>
                        <option value="kv2">KV-2</option>
                        <option value="chiha">チハ (九七式中戦車)</option>
                        <option value="maus">マウス</option>
                        <option value="type10">10式戦車</option>
                        <option value="abrams">M1エイブラムス</option>
                        <option value="leopard2">レオパルド2</option>
                        <option value="leclerc">ルクレール</option>
                        <option value="t90">T-90</option>
                    </select>
                </div>
            </div>
            <div class="input-row">
                <div class="input-item"><span class="hint">戦車名</span><input type="text" id="nameTank" value="IV号戦車" oninput="updateScene()"></div>
                <div class="input-item" style="flex: 0.35;"><span class="hint">色</span><input type="color" id="colorTank" class="color-picker" value="#556b2f" oninput="updateScene()"></div>
            </div>
            <div class="input-row">
                <div class="input-item"><span class="hint">全高 (cm)</span><input type="number" id="heightTank" value="268.0" step="1" oninput="updateScene()"></div>
                <div class="input-item"><span class="hint">全長 (cm)</span><input type="number" id="lengthTank" value="662.0" step="1" oninput="updateScene()"></div>
                <div class="input-item"><span class="hint">全幅 (cm)</span><input type="number" id="widthTank" value="288.0" step="1" oninput="updateScene()"></div>
            </div>
            <div class="input-row">
                <div class="input-item"><span class="hint">大砲の長さ (cm)</span><input type="number" id="barrelLengthTank" value="280.0" step="1" oninput="updateScene()"></div>
                <div class="input-item"><span class="hint">大砲の太さ/口径 (mm)</span><input type="number" id="barrelCaliberTank" value="75" step="1" oninput="updateScene()"></div>
            </div>
        </div>

        <div class="input-item" style="padding: 0 5px;">
            <span class="hint">配置パターン</span>
            <div class="anim-controls">
                <button id="btn-layout-front" class="btn-anim active" onclick="setLayoutType('front')">戦車の前に横並び</button>
                <button id="btn-layout-side" class="btn-anim" onclick="setLayoutType('side')">戦車の側に横並び</button>
            </div>
        </div>

        <div style="padding: 0 5px;">
            <button class="switch-btn swap-btn" onclick="swapAB()">⇄ AとBを入れ替える</button>
            <button class="switch-btn" onclick="switchView()">🔄 視点を切り替える</button>
        </div>
        
        <div id="info-container">
            <div class="info-box" id="info"></div>
            <button class="share-btn" onclick="shareToX()">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"></path></svg>で結果をシェアする
            </button>
            <div class="other-tools-link">
                <p style="font-size: 10px; color: #888; margin-bottom: 8px;">こちらもチェック❣🤩</p>
                <a href="https://qwertyaz111.github.io/my-site-hub/">ツール・シミュレーター一覧</a>
            </div>
            <div class="usage-notes">
                スクショ投稿や加工、トレース等はご自由にお楽しみください。<br>
                ※営利目的や商用利用はご遠慮ください。
            </div>
        </div>
    </div>
</div>

<div id="view-label">三人称視点</div>
<div class="crosshair" id="crosshair" style="display:none;"></div>
<div id="canvas-container"></div>

<script type="module">
    import * as THREE from 'https://unpkg.com/three@0.158.0/build/three.module.js';

    let scene, camera, renderer, clock;
    let personA, personB, tankObj, walkGroup;
    let currentView = '3rd';
    let rotation = { x: 0, y: 0 }, camDist = 5, isDragging = false, previousTouch = null;
    let initialPinchDist = null;
    let currentLayoutType = 'front'; 

    const TANK_PRESETS = {
        iii:      { length: 641, height: 250, width: 295, hullHeight: 160, turretHeight: 90, barrelLength: 210, barrelCaliber: 50, name: "III号戦車" },
        iv:       { length: 662, height: 268, width: 288, hullHeight: 174, turretHeight: 94, barrelLength: 280, barrelCaliber: 75, name: "IV号戦車" },
        panther:  { length: 886, height: 298, width: 343, hullHeight: 198, turretHeight: 100, barrelLength: 450, barrelCaliber: 75, name: "パンター" },
        tiger:    { length: 845, height: 300, width: 370.5, hullHeight: 204, turretHeight: 96, barrelLength: 400, barrelCaliber: 88, name: "ティーガーI" },
        tiger2:   { length: 1028, height: 309, width: 375, hullHeight: 209, turretHeight: 100, barrelLength: 620, barrelCaliber: 88, name: "ティーガーII" },
        sherman:  { length: 589, height: 274, width: 262, hullHeight: 196, turretHeight: 78, barrelLength: 240, barrelCaliber: 75, name: "シャーマン" },
        t34:      { length: 815, height: 274, width: 300, hullHeight: 184, turretHeight: 90, barrelLength: 400, barrelCaliber: 85, name: "T-34/85" },
        is2:      { length: 960, height: 274, width: 309, hullHeight: 180, turretHeight: 94, barrelLength: 480, barrelCaliber: 122, name: "IS-2" },
        kv2: { length: 695, height: 324, width: 332, hullHeight: 169, turretHeight: 155, barrelLength: 220, barrelCaliber: 152, name: "KV-2" },
        chiha:    { length: 552, height: 223, width: 233, hullHeight: 145, turretHeight: 78, barrelLength: 180, barrelCaliber: 57, name: "チハ" },
        maus:     { length: 1000, height: 370, width: 370, hullHeight: 220, turretHeight: 150, barrelLength: 450, barrelCaliber: 128, name: "マウス" },
        type10:   { length: 942, height: 230, width: 324, hullHeight: 142, turretHeight: 88, barrelLength: 490, barrelCaliber: 120, name: "10式戦車" },
        abrams:   { length: 980, height: 240, width: 366, hullHeight: 148, turretHeight: 92, barrelLength: 520, barrelCaliber: 120, name: "M1エイブラムス" },
        leopard2: { length: 1097, height: 303, width: 376, hullHeight: 180, turretHeight: 123, barrelLength: 540, barrelCaliber: 120, name: "レオパルド2" },
        leclerc:  { length: 987, height: 292, width: 371, hullHeight: 177, turretHeight: 115, barrelLength: 520, barrelCaliber: 120, name: "ルクレール" },
        t90:      { length: 953, height: 223, width: 346, hullHeight: 136, turretHeight: 87, barrelLength: 510, barrelCaliber: 125, name: "T-90" }
    };

    function init() {
        scene = new THREE.Scene();
        scene.background = new THREE.Color(0xffffff);
        camera = new THREE.PerspectiveCamera(50, window.innerWidth / window.innerHeight, 0.01, 1000);
        camera.rotation.order = 'YXZ';
        
        renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setPixelRatio(window.devicePixelRatio);
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.getElementById('canvas-container').appendChild(renderer.domElement);

        scene.add(new THREE.HemisphereLight(0xffffff, 0x888888, 2.5));
        scene.add(new THREE.GridHelper(200, 400, 0xeeeeee, 0xf5f5f5));

        walkGroup = new THREE.Group();
        scene.add(walkGroup);

        clock = new THREE.Clock();
        setupControls();

        window.addEventListener('resize', onWindowResize);
        
        window.updateScene = updateScene;
        window.switchView = switchView;
        window.swapAB = swapAB;
        window.shareToX = shareToX;
        window.selectTankPreset = selectTankPreset;
        window.setLayoutType = setLayoutType;
        window.togglePanel = () => {
            const panel = document.getElementById('ui-panel');
            const text = document.getElementById('toggle-text');
            panel.classList.toggle('collapsed');
            text.innerText = panel.classList.contains('collapsed') ? '開く' : '閉じる';
        };

        updateLockState();
        updateScene();
        animate();
    }

    function onWindowResize() {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
    }

    function swapAB() {
        const fields = ['name', 'gender', 'height', 'color'];
        fields.forEach(field => {
            const elA = document.getElementById(field + 'A');
            const elB = document.getElementById(field + 'B');
            const tmp = elA.value;
            elA.value = elB.value;
            elB.value = tmp;
        });
        updateScene();
    }

    function updateLockState() {
        const presetKey = document.getElementById('tankPreset').value;
        const isCustom = (presetKey === 'custom');
        
        const idsToLock = [
            'nameTank', 'heightTank', 'lengthTank', 
            'widthTank', 'barrelLengthTank', 'barrelCaliberTank'
        ];
        
        idsToLock.forEach(id => {
            document.getElementById(id).disabled = !isCustom;
        });
    }

    function selectTankPreset() {
        const presetKey = document.getElementById('tankPreset').value;
        if (presetKey !== 'custom' && TANK_PRESETS[presetKey]) {
            const preset = TANK_PRESETS[presetKey];
            document.getElementById('nameTank').value = preset.name;
            document.getElementById('heightTank').value = preset.height.toFixed(1);
            document.getElementById('lengthTank').value = preset.length.toFixed(1);
            document.getElementById('widthTank').value = preset.width.toFixed(1);
            document.getElementById('barrelLengthTank').value = preset.barrelLength.toFixed(1);
            document.getElementById('barrelCaliberTank').value = preset.barrelCaliber.toFixed(0);
        }
        updateLockState();
        updateScene();
    }

    function setLayoutType(type) {
        currentLayoutType = type;
        const layoutTypes = ['front', 'side'];
        layoutTypes.forEach(t => {
            const btn = document.getElementById(`btn-layout-${t}`);
            if (btn) {
                if (t === type) {
                    btn.classList.add('active');
                } else {
                    btn.classList.remove('active');
                }
            }
        });
        updateScene();
    }

    function createMannequin(color, heightCm, gender, name, role) {
        const group = new THREE.Group();
        const h = heightCm * 0.01;
        const bodyMat = new THREE.MeshPhongMaterial({ color: color, transparent: true, opacity: 0.85 });
        const eyeMat = new THREE.MeshBasicMaterial({ color: 0x222222 });

        const headH = h * 0.13, neckH = h * 0.05, torsoH = h * 0.37, legH = h * 0.45;
        const eyeY = h * (gender === 'male' ? 0.904 : 0.903);
        const torsoW = (gender === 'male' ? 0.26 : 0.21) * (h/1.7);
        const torsoDepth = torsoW * 0.5;

        const headBox = new THREE.Group(); headBox.position.y = eyeY;
        const head = new THREE.Mesh(new THREE.SphereGeometry(headH * 0.8, 16, 16), bodyMat);
        head.position.y = (h - headH * 0.5) - eyeY; headBox.add(head);
        [-1, 1].forEach(side => {
            const eye = new THREE.Mesh(new THREE.SphereGeometry(headH * 0.12, 12, 12), eyeMat);
            eye.position.set(side * (headH * 0.28), 0, (headH * 0.7)); headBox.add(eye);
        });
        group.add(headBox);
        group.headParts = headBox;

        const neck = new THREE.Mesh(new THREE.CylinderGeometry(headH*0.3, headH*0.3, neckH, 16), bodyMat);
        neck.position.y = h - headH - (neckH * 0.5); group.add(neck);

        const torso = new THREE.Mesh(new THREE.BoxGeometry(torsoW, torsoH, torsoDepth), bodyMat);
        torso.position.y = legH + (torsoH * 0.5); group.add(torso);

        group.arms = [];
        [-1, 1].forEach(side => {
            const anchor = new THREE.Group();
            anchor.position.set(side * (torsoW * 0.6), legH + torsoH - (torsoW*0.15), 0);
            const armLen = h * 0.38;
            const mesh = new THREE.Mesh(new THREE.BoxGeometry(torsoW*0.3, armLen, torsoW*0.3), bodyMat);
            mesh.position.y = -armLen * 0.5; anchor.add(mesh); group.add(anchor); group.arms.push(anchor);
            anchor.rotation.z = side * (5 * Math.PI / 180);
        });

        group.legs = [];
        [-1, 1].forEach(side => {
            const anchor = new THREE.Group(); anchor.position.set(side * (torsoW * 0.25), legH, 0);
            const mesh = new THREE.Mesh(new THREE.BoxGeometry(torsoW*0.4, legH, torsoW*0.4), bodyMat);
            mesh.position.y = -legH * 0.5; anchor.add(mesh); group.add(anchor); group.legs.push(anchor);
        });

        const canvas = document.createElement('canvas'); canvas.width = 512; canvas.height = 128;
        const ctx = canvas.getContext('2d'); ctx.font = "bold 45px sans-serif"; ctx.fillStyle = "#333"; ctx.textAlign = "center";
        const displayName = name || (role === 'B' ? 'B' : 'A');
        ctx.fillText(`${displayName} (${heightCm.toFixed(1)}cm)`, 256, 64);
        const spriteMaterial = new THREE.SpriteMaterial({ map: new THREE.CanvasTexture(canvas) });
        const sprite = new THREE.Sprite(spriteMaterial);
        sprite.scale.set(1.5, 0.38, 1); 
        sprite.position.y = h + 0.3; 
        group.add(sprite);
        group.nameTag = sprite;

        group.userData = { height: h, eyeY: eyeY, role: role };
        group.position.y = 0;
        group.position.z = 0;

        return group;
    }

    function createTank(color, wCm, hCm, lCm, hullHCm, turretHCm, barrelLCm, barrelCaliberMm, name) {
        const group = new THREE.Group();
        const w = wCm * 0.01;
        const h = hCm * 0.01;
        const l = lCm * 0.01;
        const hullH = hullHCm * 0.01;
        const turretH = turretHCm * 0.01;
        
        const tankMat = new THREE.MeshPhongMaterial({ color: color, transparent: true, opacity: 0.9 });
        const treadMat = new THREE.MeshPhongMaterial({ color: 0x333333 });

        const treadW = w * 0.18;
        const treadH = hullH * 0.6; 
        const treadL = l * 0.95;

        const treadLeft = new THREE.Mesh(new THREE.BoxGeometry(treadW, treadH, treadL), treadMat);
        treadLeft.position.set(-w * 0.5 + treadW * 0.5, treadH * 0.5, 0); 

        const treadRight = new THREE.Mesh(new THREE.BoxGeometry(treadW, treadH, treadL), treadMat);
        treadRight.position.set(w * 0.5 - treadW * 0.5, treadH * 0.5, 0); 
        group.add(treadLeft, treadRight);

        const clearance = treadH * 0.5; 
        const bodyW = w; 
        const bodyH = hullH - clearance; 
        const bodyL = l * 0.92;
        
        const body = new THREE.Mesh(new THREE.BoxGeometry(bodyW, bodyH, bodyL), tankMat);
        body.position.set(0, clearance + (bodyH * 0.5), 0); 
        group.add(body);

        const turretW = w * 0.7;
        const turretL = l * 0.4;
        const turret = new THREE.Mesh(new THREE.BoxGeometry(turretW, turretH, turretL), tankMat);
        turret.position.set(0, hullH + turretH * 0.5, 0); 
        group.add(turret);

        const barrelR = (barrelCaliberMm * 0.001) * 1.2; 
        const barrelL = barrelLCm * 0.01;

        const barrel = new THREE.Mesh(new THREE.CylinderGeometry(barrelR, barrelR, barrelL, 16), tankMat);
        barrel.rotation.x = Math.PI * 0.5;
        barrel.position.set(0, hullH + turretH * 0.5, (barrelL * 0.5) + (turretL * 0.5));
        group.add(barrel);

        const canvas = document.createElement('canvas'); canvas.width = 512; canvas.height = 128;
        const ctx = canvas.getContext('2d'); ctx.font = "bold 45px sans-serif"; ctx.fillStyle = "#333"; ctx.textAlign = "center";
        ctx.fillText(`${name} (H:${hCm.toFixed(0)}cm)`, 256, 64);
        const spriteMaterial = new THREE.SpriteMaterial({ map: new THREE.CanvasTexture(canvas) });
        const sprite = new THREE.Sprite(spriteMaterial);
        sprite.scale.set(2.5, 0.63, 1); 
        sprite.position.y = h + 0.5; 
        group.add(sprite);

        group.userData = { height: h };
        return group;
    }

    function updateScene() {
        const hA = parseFloat(document.getElementById('heightA').value)||158, hB = parseFloat(document.getElementById('heightB').value)||171.5;
        const nameTank = document.getElementById('nameTank').value || '戦車';
        const colorTank = document.getElementById('colorTank').value || '#556b2f';
        const hTank = parseFloat(document.getElementById('heightTank').value) || 268;
        const wTank = parseFloat(document.getElementById('widthTank').value) || 288;
        const lTank = parseFloat(document.getElementById('lengthTank').value) || 662;
        const barrelLTank = parseFloat(document.getElementById('barrelLengthTank').value) || 280;
        const barrelCaliberTank = parseFloat(document.getElementById('barrelCaliberTank').value) || 75;
        
        let hullHTank = hTank * (2 / 3);
        let turretHTank = hTank * (1 / 3);

        const layout = currentLayoutType; 
        const dist = 0.5;

        if(personA) walkGroup.remove(personA); 
        if(personB) walkGroup.remove(personB);
        if(tankObj) walkGroup.remove(tankObj);
        
        personA = createMannequin(document.getElementById('colorA').value, hA, document.getElementById('genderA').value, document.getElementById('nameA').value, 'A');
        personB = createMannequin(document.getElementById('colorB').value, hB, document.getElementById('genderB').value, document.getElementById('nameB').value, 'B');
        tankObj = createTank(colorTank, wTank, hTank, lTank, hullHTank, turretHTank, barrelLTank, barrelCaliberTank, nameTank);
        
        if (layout === 'front') {
            tankObj.position.set(0, 0, -lTank*0.005 - 0.8);
            tankObj.rotation.y = 0; 
            personA.position.set(-dist / 2, 0, 0);
            personA.rotation.y = 0; 
            personB.position.set(dist / 2, 0, 0);
            personB.rotation.y = 0; 
        } else {
            tankObj.position.set(0, 0, 0);
            tankObj.rotation.y = 0; 
            const offsetX = -wTank * 0.005 - 0.3; 
            personA.position.set(offsetX, 0, dist / 2);
            personA.rotation.y = -Math.PI / 2; 
            personB.position.set(offsetX, 0, -dist / 2);
            personB.rotation.y = -Math.PI / 2; 
        }

        walkGroup.add(personA, personB, tankObj);

        document.getElementById('info').innerHTML = `
            <div class="info-row"><span class="info-label">📏 身長差</span><span class="info-value">${Math.abs(hA-hB).toFixed(1)}<span class="unit">cm</span></span></div>
        `;
    }

    function animate() {
        requestAnimationFrame(animate);
        
        if (currentView === '3rd') {
            const centerPos = new THREE.Vector3();
            if (tankObj) {
                centerPos.copy(tankObj.position);
                centerPos.y += tankObj.userData.height * 0.5;
            } else {
                centerPos.set(0, personA.userData.height * 0.5, 0);
            }

            camera.up.set(0, 1, 0);
            camera.position.set(
                centerPos.x + Math.sin(rotation.y) * camDist, 
                centerPos.y + Math.sin(rotation.x) * camDist, 
                centerPos.z + Math.cos(rotation.y) * camDist
            );
            camera.lookAt(centerPos);
        } else {
            const self = (currentView === 'A' ? personA : personB);
            const eyePos = new THREE.Vector3(0, self.userData.eyeY, 0);
            // カメラ位置をキャラクターの目線に設定
            camera.position.copy(self.position).add(eyePos);
            // 身体の向きと、視線操作(rotation.y)を組み合わせて正面を向くように調整（180度反転）
            camera.rotation.set(rotation.x, self.rotation.y + rotation.y + Math.PI, 0);
        }
        renderer.render(scene, camera);
    }

    function setupControls() {
        const c = document.getElementById('canvas-container');
        const move = (dx, dy) => {
            rotation.y -= dx * 0.005; rotation.x -= dy * 0.005;
            if (currentView !== '3rd') {
                rotation.x = Math.max(-Math.PI / 2.2, Math.min(Math.PI / 2.2, rotation.x));
            }
        };

        c.addEventListener('mousedown', () => isDragging = true);
        window.addEventListener('mouseup', () => isDragging = false);
        window.addEventListener('mousemove', e => { if(isDragging) move(e.movementX, e.movementY); });

        c.addEventListener('wheel', e => {
            if (currentView === '3rd') {
                camDist += e.deltaY * 0.002;
                camDist = Math.max(0.5, Math.min(10, camDist));
            }
        }, { passive: true });

        c.addEventListener('touchstart', e => {
            isDragging = true;
            if (e.touches.length === 1) {
                previousTouch = e.touches[0];
            } else if (e.touches.length === 2 && currentView === '3rd') {
                initialPinchDist = Math.hypot(
                    e.touches[0].clientX - e.touches[1].clientX,
                    e.touches[0].clientY - e.touches[1].clientY
                );
            }
        }, { passive: false });

        window.addEventListener('touchend', () => { isDragging = false; previousTouch = null; });

        window.addEventListener('touchmove', e => {
            if(!isDragging) return;
            if (e.touches.length === 1 && previousTouch) {
                if (e.cancelable) e.preventDefault(); 
                const touch = e.touches[0];
                move(touch.clientX - previousTouch.clientX, touch.clientY - previousTouch.clientY);
                previousTouch = touch;
            } else if (e.touches.length === 2 && initialPinchDist !== null && currentView === '3rd') {
                if (e.cancelable) e.preventDefault();
                const currentDist = Math.hypot(e.touches[0].clientX - e.touches[1].clientX, e.touches[0].clientY - e.touches[1].clientY);
                camDist -= (currentDist - initialPinchDist) * 0.005;
                camDist = Math.max(0.5, Math.min(10, camDist));
                initialPinchDist = currentDist;
            }
        }, { passive: false });
    }

    function switchView() {
        const order = ['3rd', 'A', 'B']; currentView = order[(order.indexOf(currentView) + 1) % 3];
        const nA = document.getElementById('nameA').value||'A', nB = document.getElementById('nameB').value||'B';
        document.getElementById('view-label').innerText = {'3rd':'三人称視点','A':nA+'の視点','B':nB+'の視点'}[currentView];
        document.getElementById('crosshair').style.display = currentView === '3rd' ? 'none' : 'block';
        
        personA.headParts.visible = (currentView !== 'A'); personA.nameTag.visible = (currentView !== 'A');
        personB.headParts.visible = (currentView !== 'B'); personB.nameTag.visible = (currentView !== 'B');
        
        rotation.x = 0; rotation.y = 0;
    }

    function shareToX() {
        const nA = document.getElementById('nameA').value || 'A';
        const hA = parseFloat(document.getElementById('heightA').value) || 158.0;
        const nameTank = document.getElementById('nameTank').value || '戦車';
        const hTank = parseFloat(document.getElementById('heightTank').value) || 268.0;
        const text = `${nA}(${hA.toFixed(1)}cm)と${nameTank}(全高:${hTank.toFixed(0)}cm)の体格差！\n#戦車体格差シミュレーター\n`;
        window.open(`https://twitter.com/intent/tweet?text=${encodeURIComponent(text)}&url=${encodeURIComponent(window.location.href)}`, '_blank');
    }

    init();
</script>
</body>
</html>
