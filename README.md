<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Chùa Vĩnh Nghiêm - Bản đồ du lịch Bắc Ninh 3D</title>
    
    <!-- Leaflet CSS -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', 'Inter', sans-serif;
            overflow: hidden;
            background: linear-gradient(145deg, #2b2118 0%, #3d2a1a 100%);
            height: 100vh;
            width: 100vw;
        }

        /* ========== HIỆU ỨNG MỞ MÀN TRỐNG ĐỒNG ========== */
        .intro-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, #2c1a0c, #0f0904);
            z-index: 1000;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: opacity 1.8s cubic-bezier(0.19, 1, 0.22, 1);
            opacity: 1;
            pointer-events: auto;
        }

        .intro-overlay.fade-out {
            opacity: 0;
            pointer-events: none;
        }

        .drum-container {
            position: relative;
            width: 260px;
            height: 260px;
            animation: drumRotate 3s ease-in-out forwards;
            cursor: pointer;
            text-align: center;
        }

        @keyframes drumRotate {
            0% { transform: scale(0.2) rotate(-180deg); opacity: 0; filter: blur(8px);}
            40% { transform: scale(1.1) rotate(0deg); opacity: 1; filter: blur(0);}
            100% { transform: scale(20) rotate(360deg); opacity: 0; visibility: hidden;}
        }

        .bronze-drum {
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at 30% 35%, #e6b422, #8b5a2b, #4a2a1a);
            border-radius: 50%;
            box-shadow: 0 0 40px rgba(218, 165, 32, 0.7);
            display: flex;
            align-items: center;
            justify-content: center;
            border: 10px solid #d4af37;
            position: relative;
        }

        .bronze-drum::before {
            content: "☯";
            font-size: 70px;
            color: #ffd966;
            text-shadow: 0 0 12px #ffaa33;
        }

        .drum-container p {
            color: #ffdd99;
            margin-top: 16px;
            font-weight: bold;
            font-size: 14px;
        }

        /* ========== TRANG CHÍNH ========== */
        .main-website {
            width: 100vw;
            height: 100vh;
            position: relative;
            overflow: hidden;
            background: linear-gradient(135deg, #fdf8ed 0%, #f9efda 40%, #e6d5b8 100%);
            display: none;
        }

        .sky-bg {
            position: absolute;
            width: 100%;
            height: 100%;
            background: radial-gradient(ellipse at 30% 40%, #fef3da, #ecd9b4);
            z-index: 0;
        }

        /* ========== LINH VẬT BAY ========== */
        .flying-animal {
            position: absolute;
            pointer-events: none;
            z-index: 15;
            background: rgba(255,245,215,0.3);
            padding: 2px 12px;
            border-radius: 50px;
            backdrop-filter: blur(2px);
            white-space: nowrap;
        }

        .crane { font-size: 2.5rem; animation: flyPath 28s linear infinite; color: #fffaec; }
        .dragon { font-size: 2.3rem; animation: flyPath 36s linear infinite; animation-delay: -5s; color: #ffd27a; }
        .cloud { font-size: 3.5rem; animation: floatCloud 45s linear infinite; color: #fef3c7; opacity: 0.6; }
        .crane2 { animation-duration: 32s; animation-delay: -12s; top: 65%; font-size: 2rem; }
        .dragon2 { animation-duration: 44s; animation-delay: -20s; top: 45%; font-size: 2rem; }
        .cloud2 { animation-duration: 52s; animation-delay: -8s; top: 70%; font-size: 3rem; }

        @keyframes flyPath {
            0% { left: -15%; top: 20%; transform: translateX(0) scaleX(1); }
            49% { transform: scaleX(1); }
            50% { left: 110%; top: 70%; transform: scaleX(-1); }
            100% { left: -15%; top: 20%; transform: scaleX(-1); }
        }

        @keyframes floatCloud {
            0% { left: -20%; top: 5%; opacity: 0.4; transform: scale(0.9);}
            50% { left: 50%; top: 15%; opacity: 0.7; transform: scale(1.1);}
            100% { left: 120%; top: 8%; opacity: 0.4; transform: scale(0.95);}
        }

        /* ========== NỘI DUNG CHÍNH ========== */
        .content-wrapper {
            position: relative;
            z-index: 20;
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
            padding: 0.8rem 1.2rem;
            height: 100%;
            overflow-y: auto;
        }

        .info-card {
            background: rgba(255, 248, 235, 0.9);
            backdrop-filter: blur(12px);
            border-radius: 28px;
            padding: 1rem;
            width: 280px;
            border: 1px solid #e4c48a;
            height: fit-content;
        }

        .info-card h1 {
            font-size: 1.4rem;
            color: #7a4316;
            border-left: 5px solid #c97e2a;
            padding-left: 12px;
            margin-bottom: 12px;
        }

        .temple-highlight {
            background: #f7e9d3;
            border-radius: 20px;
            padding: 12px;
            margin: 12px 0;
        }

        .temple-highlight p {
            font-size: 0.85rem;
            margin: 8px 0;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        button {
            background: #b1621a;
            border: none;
            color: white;
            padding: 8px 12px;
            border-radius: 40px;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            margin-top: 10px;
            font-size: 0.85rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        button:hover {
            background: #e6a335;
            transform: scale(0.98);
        }

        /* QR Code nổi bật để quét truy cập */
        .qr-access {
            background: #2c5a2e;
            border-radius: 20px;
            padding: 12px;
            text-align: center;
            margin-top: 16px;
            border: 2px solid #ffd966;
        }
        .qr-access p {
            color: #ffd966;
            font-weight: bold;
            margin-bottom: 8px;
            font-size: 0.8rem;
        }
        .qr-access img {
            width: 120px;
            border-radius: 16px;
            background: white;
            padding: 6px;
        }

        .map-box {
            flex: 1;
            background: rgba(240, 225, 190, 0.7);
            border-radius: 28px;
            backdrop-filter: blur(4px);
            padding: 0.6rem;
            border: 1px solid #dbb872;
        }
        #map {
            height: 320px;
            width: 100%;
            border-radius: 20px;
        }

        /* Modal 3D */
        .modal-3d {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.9);
            z-index: 2000;
            justify-content: center;
            align-items: center;
        }
        .modal-3d.active { display: flex; }
        .modal-content {
            width: 85%;
            height: 85%;
            background: #1e1a14;
            border-radius: 32px;
            overflow: hidden;
            position: relative;
        }
        .modal-header {
            background: #b8860b;
            padding: 12px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: white;
        }
        .modal-header button {
            width: auto;
            background: #5a3a1a;
            margin: 0;
            padding: 5px 15px;
        }
        #canvas-3d {
            width: 100%;
            height: calc(100% - 55px);
        }

        @media (max-width: 800px) {
            .content-wrapper { flex-direction: column; }
            .info-card { width: auto; }
            .flying-animal { font-size: 1.4rem; }
            #map { height: 260px; }
        }
    </style>
</head>
<body>

<!-- MỞ MÀN TRỐNG ĐỒNG -->
<div class="intro-overlay" id="introOverlay">
    <div class="drum-container" id="drumTrigger">
        <div class="bronze-drum"></div>
        <p>CHÙA VĨNH NGHIÊM<br>CỔNG CHÙA & DI SẢN</p>
    </div>
</div>

<!-- TRANG CHÍNH -->
<div class="main-website" id="mainWebsite">
    <div class="sky-bg"></div>

    <!-- Linh vật bay -->
    <div class="flying-animal crane">🕊️ Hạc trắng linh thiêng 🕊️</div>
    <div class="flying-animal dragon">🐉 Rồng thiêng hội tụ 🐉</div>
    <div class="flying-animal cloud">☁️ Mây ngũ sắc ☁️</div>
    <div class="flying-animal crane2">🕊️ Hạc vàng chầu về 🕊️</div>
    <div class="flying-animal dragon2">🐉 Long Vân khởi sắc 🐉</div>
    <div class="flying-animal cloud2">☁️ Mây lành bay lượn ☁️</div>

    <div class="content-wrapper">
        <div class="info-card">
            <h1><i class="fas fa-temple"></i> Chùa Vĩnh Nghiêm</h1>
            <div class="temple-highlight">
                <p><i class="fas fa-map-marker-alt"></i> <strong>Yên Dũng, Bắc Ninh</strong></p>
                <p><i class="fas fa-history"></i> Thế kỷ 11 – Trung tâm Phật giáo Trúc Lâm</p>
                <p><i class="fas fa-scroll"></i> Mộc bản – Di sản tư liệu thế giới</p>
                <p><i class="fas fa-archway"></i> Cổng chùa cổ kính – Kiến trúc độc đáo</p>
            </div>
            <button id="explore3dBtn"><i class="fas fa-cube"></i> Khám phá 3D (Cổng + Chính điện)</button>
            
            <!-- QR CODE TRUY CẬP WEB (quét bằng điện thoại) -->
            <div class="qr-access" id="qrAccessContainer">
                <p><i class="fas fa-qrcode"></i> Quét mã để mở trang web này</p>
                <img id="dynamicQr" src="" alt="QR Code truy cập">
            </div>
        </div>
        <div class="map-box">
            <div id="map"></div>
            <div class="map-note" style="text-align:center; font-size:0.7rem; margin-top:6px;">
                <i class="fas fa-hand-point-right"></i> Click marker để xem chi tiết
            </div>
        </div>
    </div>
</div>

<!-- MODAL 3D -->
<div class="modal-3d" id="modal3d">
    <div class="modal-content">
        <div class="modal-header">
            <h3><i class="fas fa-cube"></i> Mô hình 3D - Cổng chùa & Chính điện</h3>
            <button id="close3dModal"><i class="fas fa-times"></i> Đóng</button>
        </div>
        <div id="canvas-3d"></div>
    </div>
</div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>
<script type="importmap">
    { "imports": { "three": "https://unpkg.com/three@0.128.0/build/three.module.js" } }
</script>

<script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'https://unpkg.com/three@0.128.0/examples/jsm/controls/OrbitControls.js';

    // ---- MỞ MÀN ----
    const overlay = document.getElementById('introOverlay');
    const mainSite = document.getElementById('mainWebsite');
    function openSite() {
        overlay.classList.add('fade-out');
        setTimeout(() => { overlay.style.display = 'none'; mainSite.style.display = 'block'; initMap(); }, 1700);
    }
    setTimeout(openSite, 2800);
    document.getElementById('drumTrigger').addEventListener('click', openSite);

    // ---- BẢN ĐỒ ----
    let map;
    function initMap() {
        const templeLat = 21.1925, templeLng = 106.0685;
        map = L.map('map').setView([templeLat, templeLng], 14);
        L.tileLayer('https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png', {
            attribution: '© OpenStreetMap', maxZoom: 19
        }).addTo(map);
        const icon = L.divIcon({ html: '<div style="background:#c1722b; border-radius:50%; padding:8px; border:2px solid gold;"><i class="fas fa-temple" style="color:white;"></i></div>', iconSize: [36,36] });
        L.marker([templeLat, templeLng], { icon }).addTo(map).bindPopup('<b>🏯 Chùa Vĩnh Nghiêm</b><br>Cổng chùa cổ kính, kiến trúc độc đáo');
    }

    // ---- QR CODE ĐỘNG: TỰ ĐỘNG TẠO LINK TRUY CẬP TRANG WEB ----
    function generateQRForCurrentPage() {
        const currentUrl = window.location.href;
        const qrContainer = document.getElementById('dynamicQr');
        if (qrContainer && currentUrl && currentUrl !== 'about:blank') {
            // Sử dụng API nhanh từ qrserver
            const qrUrl = `https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=${encodeURIComponent(currentUrl)}`;
            qrContainer.src = qrUrl;
            qrContainer.alt = "QR Code truy cập website";
        } else {
            // fallback nếu đang test local
            const demoUrl = "https://chuavinhnghiem3d.web.app"; // bạn có thể thay bằng link thật nếu có
            qrContainer.src = `https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=${encodeURIComponent(demoUrl)}`;
        }
    }

    // ---- MÔ HÌNH 3D CÓ CỔNG + ẢNH (giữ nguyên bản trước) ----
    function show3DModel() {
        const modal = document.getElementById('modal3d');
        modal.classList.add('active');
        const container = document.getElementById('canvas-3d');
        while(container.firstChild) container.removeChild(container.firstChild);

        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x0b2b1f);
        scene.fog = new THREE.FogExp2(0x0b2b1f, 0.012);

        const camera = new THREE.PerspectiveCamera(45, container.clientWidth / container.clientHeight, 0.1, 1000);
        camera.position.set(5, 3.5, 7);
        camera.lookAt(0, 1.2, 0);

        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(container.clientWidth, container.clientHeight);
        renderer.shadowMap.enabled = true;
        container.appendChild(renderer.domElement);

        const controls = new OrbitControls(camera, renderer.domElement);
        controls.enableDamping = true;
        controls.autoRotate = true;
        controls.autoRotateSpeed = 0.7;
        controls.target.set(0, 1.2, 0);

        // Ánh sáng
        const ambient = new THREE.AmbientLight(0xccaa88, 0.65);
        scene.add(ambient);
        const mainLight = new THREE.DirectionalLight(0xffe6bb, 1.2);
        mainLight.position.set(4, 8, 3);
        mainLight.castShadow = true;
        scene.add(mainLight);
        const fillLight = new THREE.PointLight(0xc99e6a, 0.5);
        fillLight.position.set(1, 2, 2);
        scene.add(fillLight);

        // Nền đất
        const groundMat = new THREE.MeshStandardMaterial({ color: 0x8b5a2b, roughness: 0.7 });
        const ground = new THREE.Mesh(new THREE.CircleGeometry(7, 32), groundMat);
        ground.rotation.x = -Math.PI/2;
        ground.position.y = -0.25;
        ground.receiveShadow = true;
        scene.add(ground);

        // Cổng chùa + ảnh dán (nếu có ảnh, đặt trong thư mục images/cong-chua.jpg)
        const gateGroup = new THREE.Group();
        const woodMat = new THREE.MeshStandardMaterial({ color: 0xbc7a3c, roughness: 0.4 });
        const pillarMat = new THREE.MeshStandardMaterial({ color: 0x9b5e2c });
        
        const leftPillar = new THREE.Mesh(new THREE.BoxGeometry(0.5, 2.2, 0.6), pillarMat);
        leftPillar.position.set(-1.4, 1.1, -1.8);
        leftPillar.castShadow = true;
        gateGroup.add(leftPillar);
        
        const rightPillar = new THREE.Mesh(new THREE.BoxGeometry(0.5, 2.2, 0.6), pillarMat);
        rightPillar.position.set(1.4, 1.1, -1.8);
        rightPillar.castShadow = true;
        gateGroup.add(rightPillar);
        
        const beam = new THREE.Mesh(new THREE.BoxGeometry(3.2, 0.25, 0.7), woodMat);
        beam.position.set(0, 2.0, -1.8);
        beam.castShadow = true;
        gateGroup.add(beam);
        
        const roofMatGate = new THREE.MeshStandardMaterial({ color: 0xc97e2a });
        const gateRoof = new THREE.Mesh(new THREE.CylinderGeometry(1.9, 2.2, 0.5, 4), roofMatGate);
        gateRoof.rotation.y = Math.PI/4;
        gateRoof.position.set(0, 2.45, -1.8);
        gateRoof.castShadow = true;
        gateGroup.add(gateRoof);
        
        // Dán ảnh cổng chùa (nếu có file)
        const textureLoader = new THREE.TextureLoader();
        textureLoader.load('./images/cong-chua.jpg', (texture) => {
            const gateTextureMat = new THREE.MeshStandardMaterial({ map: texture, side: THREE.DoubleSide });
            const gateImagePlane = new THREE.Mesh(new THREE.PlaneGeometry(2.4, 1.6), gateTextureMat);
            gateImagePlane.position.set(0, 1.35, -1.65);
            gateGroup.add(gateImagePlane);
        }, undefined, (err) => console.log("Chưa có ảnh cổng, vẫn hiển thị cổng 3D mặc định"));
        
        scene.add(gateGroup);
        
        // Chính điện
        const mainBody = new THREE.Mesh(new THREE.BoxGeometry(2.8, 1.6, 2.5), woodMat);
        mainBody.position.set(0, 0.8, 1.2);
        mainBody.castShadow = true;
        scene.add(mainBody);
        
        const roof1 = new THREE.Mesh(new THREE.CylinderGeometry(2.2, 2.6, 0.7, 4), roofMatGate);
        roof1.rotation.y = Math.PI/4;
        roof1.position.set(0, 1.65, 1.2);
        roof1.castShadow = true;
        scene.add(roof1);
        
        const roof2 = new THREE.Mesh(new THREE.CylinderGeometry(1.8, 2.2, 0.6, 4), roofMatGate);
        roof2.rotation.y = Math.PI/4;
        roof2.position.set(0, 2.15, 1.2);
        roof2.castShadow = true;
        scene.add(roof2);
        
        const roofTop = new THREE.Mesh(new THREE.ConeGeometry(0.8, 0.9, 8), roofMatGate);
        roofTop.position.set(0, 2.65, 1.2);
        roofTop.castShadow = true;
        scene.add(roofTop);
        
        // Cây xanh
        const leafMat = new THREE.MeshStandardMaterial({ color: 0x5c8c3a });
        const trunkMatTree = new THREE.MeshStandardMaterial({ color: 0x6b4226 });
        const treePos = [[-2.5, -0.2, -2.2], [2.6, -0.2, -2.3], [-2.3, -0.2, 2.8], [2.4, -0.2, 2.9]];
        treePos.forEach(pos => {
            const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.32, 0.9, 5), trunkMatTree);
            trunk.position.set(pos[0], -0.15, pos[2]);
            trunk.castShadow = true;
            scene.add(trunk);
            const leaves = new THREE.Mesh(new THREE.ConeGeometry(0.6, 0.9, 6), leafMat);
            leaves.position.set(pos[0], 0.5, pos[2]);
            leaves.castShadow = true;
            scene.add(leaves);
        });
        
        function animate() {
            requestAnimationFrame(animate);
            controls.update();
            renderer.render(scene, camera);
        }
        animate();
        
        const resizeHandler = () => {
            const w = container.clientWidth, h = container.clientHeight;
            camera.aspect = w / h;
            camera.updateProjectionMatrix();
            renderer.setSize(w, h);
        };
        window.addEventListener('resize', resizeHandler);
        
        document.getElementById('close3dModal').onclick = () => {
            modal.classList.remove('active');
            window.removeEventListener('resize', resizeHandler);
            renderer.dispose();
        };
    }
    
    document.getElementById('explore3dBtn').addEventListener('click', show3DModel);
    window.show3DModel = show3DModel;

    // ---- TẠO QR SAU KHI TRANG LOAD ----
    window.addEventListener('load', () => {
        generateQRForCurrentPage();
    });
</script>

<!-- Hoa sen rơi nhẹ -->
<script>
    function createPetal() {
        const petals = ["🌸", "🌺", "🌼", "🍃"];
        const petal = document.createElement('div');
        petal.textContent = petals[Math.floor(Math.random() * petals.length)];
        petal.style.position = 'fixed';
        petal.style.left = Math.random() * 100 + '%';
        petal.style.top = '-30px';
        petal.style.fontSize = (12 + Math.random() * 18) + 'px';
        petal.style.opacity = '0.4';
        petal.style.pointerEvents = 'none';
        petal.style.zIndex = '5';
        petal.style.animation = `fall ${6 + Math.random() * 6}s linear forwards`;
        document.body.appendChild(petal);
        setTimeout(() => petal.remove(), 10000);
    }
    const style = document.createElement('style');
    style.textContent = `@keyframes fall { 0% { transform: translateY(-50px) rotate(0deg); opacity: 0; } 10% { opacity: 0.4; } 90% { opacity: 0.4; } 100% { transform: translateY(100vh) rotate(360deg); opacity: 0; } }`;
    document.head.appendChild(style);
    setInterval(createPetal, 2000);
</script>
</body>
</html>
