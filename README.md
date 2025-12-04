<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>TraceMaster - AR Drawing Tool</title>
    
    <!-- Tailwind CSS for Styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <style>
        /* Custom Utilities */
        body {
            overscroll-behavior: none; /* Prevent pull-to-refresh on mobile */
        }
        .range-slider {
            -webkit-appearance: none;
            width: 100%;
            height: 4px;
            background: #4b5563;
            border-radius: 4px;
            outline: none;
        }
        .range-slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 16px;
            height: 16px;
            background: #ffffff;
            border-radius: 50%;
            cursor: pointer;
        }
        /* Toggle Switch */
        .toggle-checkbox:checked {
            right: 0;
            border-color: #3b82f6;
        }
        .toggle-checkbox:checked + .toggle-label {
            background-color: #3b82f6;
        }
        .hidden-screen {
            display: none !important;
        }
    </style>
</head>
<body class="bg-gray-900 text-white font-sans h-screen w-screen overflow-hidden select-none flex flex-col">

    <!-- ==================== SPLASH SCREEN ==================== -->
    <div id="screen-splash" class="fixed inset-0 bg-black flex flex-col items-center justify-center z-50">
        <div class="relative mb-6">
            <div class="absolute inset-0 bg-blue-500 blur-xl opacity-50 animate-pulse rounded-full"></div>
            <i data-lucide="layers" class="w-20 h-20 relative z-10 text-blue-400"></i>
        </div>
        <h1 class="text-4xl font-bold tracking-tighter bg-clip-text text-transparent bg-gradient-to-r from-blue-400 to-purple-500">
            TraceMaster
        </h1>
        <p class="mt-2 text-gray-400 text-sm tracking-widest uppercase">AR Drawing Assistant</p>
    </div>

    <!-- ==================== HEADER ==================== -->
    <header id="app-header" class="hidden-screen p-4 flex items-center justify-between bg-gray-900/90 backdrop-blur-md border-b border-gray-800 z-10">
        <div class="flex items-center gap-2">
            <button id="btn-back-home" class="hidden-screen p-2 hover:bg-gray-800 rounded-full">
                <i data-lucide="chevron-left"></i>
            </button>
            <h1 class="text-xl font-bold bg-clip-text text-transparent bg-gradient-to-r from-blue-400 to-purple-500">
                TraceMaster
            </h1>
        </div>
        <button class="p-2 hover:bg-gray-800 rounded-full">
            <i data-lucide="settings" class="w-5 h-5"></i>
        </button>
    </header>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main class="relative flex-1 h-full w-full overflow-hidden">

        <!-- 1. HOME SCREEN -->
        <div id="screen-home" class="hidden-screen h-full p-6 pt-10 overflow-y-auto">
            <div class="text-center space-y-2 mb-8">
                <h2 class="text-3xl font-bold">Start Creating</h2>
                <p class="text-gray-400">Choose an image to trace in AR</p>
            </div>

            <div class="grid grid-cols-2 gap-4 max-w-md mx-auto">
                <label class="cursor-pointer group relative overflow-hidden bg-blue-600 rounded-2xl p-6 flex flex-col items-center justify-center gap-3 h-40 shadow-lg shadow-blue-900/20 active:scale-95 transition-transform">
                    <div class="bg-white/20 p-3 rounded-full">
                        <i data-lucide="camera" class="w-8 h-8"></i>
                    </div>
                    <span class="font-semibold">Camera/Upload</span>
                    <input type="file" id="file-upload" accept="image/*" class="hidden">
                </label>

                <button id="btn-go-gallery" class="bg-gray-800 rounded-2xl p-6 flex flex-col items-center justify-center gap-3 h-40 hover:bg-gray-700 transition-colors">
                    <div class="bg-gray-700 p-3 rounded-full">
                        <i data-lucide="layers" class="w-8 h-8"></i>
                    </div>
                    <span class="font-semibold">My Drawings</span>
                </button>
            </div>

            <div class="bg-gray-800/50 rounded-xl p-4 border border-gray-700 mt-8 max-w-md mx-auto">
                <h3 class="text-sm font-semibold text-gray-400 mb-3 uppercase tracking-wider">How it works</h3>
                <div class="space-y-3 text-sm text-gray-300">
                    <div class="flex gap-3">
                        <span class="bg-blue-500/20 text-blue-400 w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold">1</span>
                        Select an image from your gallery
                    </div>
                    <div class="flex gap-3">
                        <span class="bg-blue-500/20 text-blue-400 w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold">2</span>
                        Adjust brightness & outline filter
                    </div>
                    <div class="flex gap-3">
                        <span class="bg-blue-500/20 text-blue-400 w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold">3</span>
                        Mount phone & trace on paper!
                    </div>
                </div>
            </div>
        </div>

        <!-- 2. GALLERY SCREEN -->
        <div id="screen-gallery" class="hidden-screen h-full p-6 overflow-y-auto">
            <div id="gallery-grid" class="grid grid-cols-2 gap-4 max-w-md mx-auto">
                <!-- Content injected by JS -->
            </div>
            <div id="gallery-empty" class="hidden text-center text-gray-500 mt-20">
                <i data-lucide="layers" class="w-12 h-12 mx-auto mb-4 opacity-50"></i>
                <p>No drawings saved yet.</p>
            </div>
        </div>

        <!-- 3. EDITOR SCREEN -->
        <div id="screen-editor" class="hidden-screen h-full flex flex-col">
            <!-- Image Preview Area -->
            <div class="flex-1 bg-black/50 relative flex items-center justify-center overflow-hidden p-4">
                <canvas id="processing-canvas" class="hidden"></canvas>
                <img id="editor-preview-img" src="" alt="Editing" class="max-w-full max-h-full object-contain shadow-2xl">
            </div>

            <!-- Editor Controls -->
            <div class="bg-gray-800 p-6 rounded-t-3xl shadow-2xl space-y-6 z-20">
                
                <!-- AI Outline Toggle -->
                <div class="flex items-center justify-between">
                    <h3 class="font-semibold flex items-center gap-2">
                        <i data-lucide="zap" class="w-4 h-4 text-yellow-400"></i>
                        AI Outline Mode
                    </h3>
                    <div class="relative inline-block w-12 mr-2 align-middle select-none transition duration-200 ease-in">
                        <input type="checkbox" name="toggle" id="toggle-edge-mode" class="toggle-checkbox absolute block w-6 h-6 rounded-full bg-white border-4 border-gray-600 appearance-none cursor-pointer transition-all duration-300"/>
                        <label for="toggle-edge-mode" class="toggle-label block overflow-hidden h-6 rounded-full bg-gray-600 cursor-pointer transition-colors duration-300"></label>
                    </div>
                </div>

                <!-- Thickness Slider (Edge Mode Only) -->
                <div id="control-thickness" class="space-y-2 hidden-screen">
                    <div class="flex justify-between text-xs text-gray-400">
                        <span>Thickness</span>
                        <span id="val-thickness">50</span>
                    </div>
                    <input type="range" id="input-threshold" min="10" max="100" value="50" class="range-slider">
                </div>

                <!-- Brightness Slider -->
                <div class="space-y-2">
                    <div class="flex justify-between text-xs text-gray-400">
                        <span class="flex items-center gap-1"><i data-lucide="sun" class="w-3 h-3"></i> Brightness</span>
                        <span id="val-brightness">100%</span>
                    </div>
                    <input type="range" id="input-brightness" min="0" max="200" value="100" class="range-slider">
                </div>

                <!-- Contrast Slider -->
                <div class="space-y-2">
                    <div class="flex justify-between text-xs text-gray-400">
                        <span class="flex items-center gap-1"><div class="w-3 h-3 rounded-full border border-gray-400"></div> Contrast</span>
                        <span id="val-contrast">100%</span>
                    </div>
                    <input type="range" id="input-contrast" min="0" max="200" value="100" class="range-slider">
                </div>

                <div class="pt-2">
                    <button id="btn-start-ar" class="w-full bg-blue-600 hover:bg-blue-500 text-white px-6 py-3 rounded-xl font-semibold shadow-lg shadow-blue-900/20 flex items-center justify-center gap-2 active:scale-95 transition-all">
                        Start Tracing <i data-lucide="chevron-left" class="rotate-180"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- 4. AR VIEW SCREEN -->
        <div id="screen-ar" class="hidden-screen fixed inset-0 z-50 bg-black flex flex-col">
            <!-- Camera Feed -->
            <video id="camera-video" autoplay playsinline class="absolute inset-0 w-full h-full object-cover"></video>

            <!-- Touch / Overlay Layer -->
            <div id="ar-touch-layer" class="absolute inset-0 overflow-hidden touch-none">
                <!-- The Tracing Image Container -->
                <div id="ar-image-container" class="absolute top-0 left-0 w-[300px] origin-top-left pointer-events-none">
                    <img id="ar-target-image" src="" class="w-full pointer-events-none select-none">
                    <div id="ar-border" class="absolute -inset-2 border-2 border-blue-500 border-dashed rounded-lg opacity-50"></div>
                </div>
            </div>

            <!-- AR Header -->
            <div class="absolute top-0 left-0 right-0 p-4 flex justify-between items-start bg-gradient-to-b from-black/80 to-transparent pb-12 pointer-events-none">
                <button id="btn-exit-ar" class="pointer-events-auto p-3 bg-black/40 backdrop-blur-md rounded-full text-white border border-white/10">
                    <i data-lucide="chevron-left"></i>
                </button>

                <div class="flex flex-col gap-2 items-center pointer-events-auto">
                    <button id="btn-toggle-lock" class="p-3 rounded-full backdrop-blur-md border border-white/10 transition-colors bg-black/40 text-gray-300">
                        <i data-lucide="unlock" id="icon-lock-state"></i>
                    </button>
                    <span id="text-lock-state" class="text-[10px] font-bold uppercase tracking-wider bg-black/50 px-2 py-0.5 rounded text-white/80">Adjust</span>
                </div>
            </div>

            <!-- AR Controls Bottom -->
            <div class="absolute bottom-0 left-0 right-0 p-6 bg-gradient-to-t from-black/90 via-black/60 to-transparent space-y-4 pointer-events-auto">
                
                <!-- Opacity Control -->
                <div class="flex items-center gap-4">
                    <span class="text-xs font-bold uppercase w-12 text-gray-400">Opacity</span>
                    <input type="range" id="input-opacity" min="10" max="100" value="50" class="range-slider flex-1">
                    <span id="val-opacity" class="text-xs font-mono w-8 text-right">50%</span>
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <button id="btn-recenter" class="bg-gray-800/80 backdrop-blur text-white px-4 py-2 rounded-xl text-sm font-semibold flex items-center justify-center gap-2">
                        <i data-lucide="maximize" class="w-4 h-4"></i> Recenter
                    </button>
                    <button id="btn-finish" class="bg-blue-600/90 backdrop-blur text-white px-4 py-2 rounded-xl text-sm font-semibold flex items-center justify-center gap-2">
                        <i data-lucide="check" class="w-4 h-4"></i> Finish
                    </button>
                </div>
                
                <!-- Helper Text -->
                <div id="ar-helper-text" class="absolute -top-10 left-0 right-0 flex items-center justify-center pointer-events-none opacity-100 transition-opacity">
                    <div class="bg-black/60 backdrop-blur px-4 py-2 rounded-full text-sm text-white/90 border border-white/10 flex items-center gap-2">
                        <i data-lucide="move" class="w-3 h-3"></i> Drag to move • Pinch to scale
                    </div>
                </div>
            </div>
        </div>

    </main>

    <!-- ==================== JAVASCRIPT ==================== -->
    <script>
        // --- State Management ---
        const state = {
            screen: 'SPLASH',
            originalImage: null,
            processedImage: null,
            projects: [],
            settings: {
                brightness: 100,
                contrast: 100,
                opacity: 50,
                isEdgeMode: false,
                threshold: 50
            },
            transform: {
                x: 0,
                y: 0,
                scale: 1,
                rotation: 0
            },
            isLocked: false
        };

        // --- DOM Elements ---
        const screens = {
            SPLASH: document.getElementById('screen-splash'),
            HOME: document.getElementById('screen-home'),
            GALLERY: document.getElementById('screen-gallery'),
            EDITOR: document.getElementById('screen-editor'),
            AR_VIEW: document.getElementById('screen-ar')
        };
        
        const els = {
            header: document.getElementById('app-header'),
            btnBackHome: document.getElementById('btn-back-home'),
            fileUpload: document.getElementById('file-upload'),
            processingCanvas: document.getElementById('processing-canvas'),
            editorPreview: document.getElementById('editor-preview-img'),
            cameraVideo: document.getElementById('camera-video'),
            arImageContainer: document.getElementById('ar-image-container'),
            arTargetImage: document.getElementById('ar-target-image'),
            arBorder: document.getElementById('ar-border'),
            arTouchLayer: document.getElementById('ar-touch-layer'),
            lockIcon: document.getElementById('icon-lock-state'),
            lockText: document.getElementById('text-lock-state'),
            lockBtn: document.getElementById('btn-toggle-lock'),
            controlThickness: document.getElementById('control-thickness'),
            helperText: document.getElementById('ar-helper-text'),
            galleryGrid: document.getElementById('gallery-grid'),
            galleryEmpty: document.getElementById('gallery-empty')
        };

        // --- Init ---
        window.addEventListener('DOMContentLoaded', () => {
            lucide.createIcons();
            loadProjects();
            
            // Splash Timer
            setTimeout(() => {
                navigate('HOME');
            }, 2500);

            setupEventListeners();
        });

        // --- Navigation ---
        function navigate(screenName) {
            // Hide all screens
            Object.values(screens).forEach(el => el.classList.add('hidden-screen'));
            
            // Show target screen
            screens[screenName].classList.remove('hidden-screen');
            state.screen = screenName;

            // Header Logic
            if (screenName === 'SPLASH' || screenName === 'AR_VIEW') {
                els.header.classList.add('hidden-screen');
            } else {
                els.header.classList.remove('hidden-screen');
                // Show back button if not home
                if (screenName === 'HOME') {
                    els.btnBackHome.classList.add('hidden-screen');
                } else {
                    els.btnBackHome.classList.remove('hidden-screen');
                }
            }

            // Screen specific logic
            if (screenName === 'AR_VIEW') {
                startCamera();
                updateARTransform();
            } else {
                stopCamera();
            }

            if (screenName === 'GALLERY') {
                renderGallery();
            }

            // Re-render icons for new visible elements
            lucide.createIcons();
        }

        // --- Event Listeners ---
        function setupEventListeners() {
            // Navigation
            document.getElementById('btn-back-home').onclick = () => navigate('HOME');
            document.getElementById('btn-go-gallery').onclick = () => navigate('GALLERY');
            document.getElementById('btn-exit-ar').onclick = () => navigate('EDITOR');

            // File Upload
            els.fileUpload.onchange = handleImageUpload;

            // Editor Controls
            document.getElementById('toggle-edge-mode').onchange = (e) => {
                state.settings.isEdgeMode = e.target.checked;
                updateEditorUI();
                processImage();
            };
            
            const bindSlider = (id, key, labelId, suffix = '') => {
                document.getElementById(id).oninput = (e) => {
                    state.settings[key] = parseInt(e.target.value);
                    document.getElementById(labelId).innerText = state.settings[key] + suffix;
                    if(state.screen === 'EDITOR') processImage(); // Debounce recommended in prod
                    if(state.screen === 'AR_VIEW' && key === 'opacity') updateAROpacity();
                };
            };

            bindSlider('input-brightness', 'brightness', 'val-brightness', '%');
            bindSlider('input-contrast', 'contrast', 'val-contrast', '%');
            bindSlider('input-threshold', 'threshold', 'val-thickness');
            bindSlider('input-opacity', 'opacity', 'val-opacity', '%');

            document.getElementById('btn-start-ar').onclick = () => navigate('AR_VIEW');

            // AR Controls
            els.lockBtn.onclick = toggleARLock;
            
            document.getElementById('btn-recenter').onclick = () => {
                state.transform = { 
                    x: window.innerWidth/2 - 150, 
                    y: window.innerHeight/2 - 150, 
                    scale: 1, 
                    rotation: 0 
                };
                updateARTransform();
            };

            document.getElementById('btn-finish').onclick = () => {
                saveProject();
                alert("Drawing saved!");
                navigate('HOME');
            };

            // Touch Gestures
            setupGestures();
        }

        function updateEditorUI() {
            if (state.settings.isEdgeMode) {
                els.controlThickness.classList.remove('hidden-screen');
            } else {
                els.controlThickness.classList.add('hidden-screen');
            }
        }

        // --- Image Processing ---
        function handleImageUpload(e) {
            const file = e.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = (event) => {
                state.originalImage = event.target.result;
                state.processedImage = event.target.result;
                // Reset settings
                state.settings = { ...state.settings, brightness: 100, contrast: 100, isEdgeMode: false };
                // Update UI toggles
                document.getElementById('toggle-edge-mode').checked = false;
                document.getElementById('input-brightness').value = 100;
                document.getElementById('input-contrast').value = 100;
                updateEditorUI();

                navigate('EDITOR');
                // Wait for DOM
                setTimeout(processImage, 100);
            };
            reader.readAsDataURL(file);
        }

        function processImage() {
            if (!state.originalImage) return;

            const ctx = els.processingCanvas.getContext('2d');
            const img = new Image();
            img.src = state.originalImage;
            
            img.onload = () => {
                // Resize for performance
                const maxWidth = 800;
                const scaleFactor = Math.min(1, maxWidth / img.width);
                els.processingCanvas.width = img.width * scaleFactor;
                els.processingCanvas.height = img.height * scaleFactor;

                // Apply CSS Filters logic via Context
                ctx.filter = `brightness(${state.settings.brightness}%) contrast(${state.settings.contrast}%)`;
                ctx.drawImage(img, 0, 0, els.processingCanvas.width, els.processingCanvas.height);
                ctx.filter = 'none';

                if (state.settings.isEdgeMode) {
                    applyEdgeDetection(ctx, els.processingCanvas.width, els.processingCanvas.height, state.settings.threshold);
                }

                state.processedImage = els.processingCanvas.toDataURL();
                els.editorPreview.src = state.processedImage;
                els.arTargetImage.src = state.processedImage;
            };
        }

        function applyEdgeDetection(ctx, width, height, threshold) {
            const imageData = ctx.getImageData(0, 0, width, height);
            const data = imageData.data;
            const gray = new Uint8Array(width * height);

            // 1. Grayscale
            for (let i = 0; i < data.length; i += 4) {
                gray[i / 4] = 0.299 * data[i] + 0.587 * data[i + 1] + 0.114 * data[i + 2];
            }

            const output = ctx.createImageData(width, height);
            const outData = output.data;

            // 2. Sobel
            for (let y = 1; y < height - 1; y++) {
                for (let x = 1; x < width - 1; x++) {
                    const idx = y * width + x;
                    
                    const gx = 
                        -1 * gray[idx - width - 1] + 1 * gray[idx - width + 1] +
                        -2 * gray[idx - 1]         + 2 * gray[idx + 1] +
                        -1 * gray[idx + width - 1] + 1 * gray[idx + width + 1];

                    const gy = 
                        -1 * gray[idx - width - 1] + -2 * gray[idx - width] + -1 * gray[idx - width + 1] +
                         1 * gray[idx + width - 1] +  2 * gray[idx + width] +  1 * gray[idx + width + 1];

                    const magnitude = Math.sqrt(gx * gx + gy * gy);
                    
                    const val = magnitude > threshold ? 0 : 255; 
                    
                    const pixelIdx = idx * 4;
                    outData[pixelIdx] = val;     
                    outData[pixelIdx + 1] = val; 
                    outData[pixelIdx + 2] = val; 
                    outData[pixelIdx + 3] = val === 255 ? 0 : 255; // Transparent if white
                }
            }
            ctx.putImageData(output, 0, 0);
        }

        // --- AR & Camera ---
        let stream = null;

        async function startCamera() {
            try {
                stream = await navigator.mediaDevices.getUserMedia({ 
                    video: { facingMode: 'environment' } 
                });
                els.cameraVideo.srcObject = stream;
                // Init transform center
                state.transform = {
                    x: window.innerWidth/2 - 150, // Center based on 300px width
                    y: window.innerHeight/2 - 150,
                    scale: 1,
                    rotation: 0
                };
                updateARTransform();
            } catch (err) {
                console.error(err);
                alert("Camera access failed.");
            }
        }

        function stopCamera() {
            if (stream) {
                stream.getTracks().forEach(track => track.stop());
                stream = null;
            }
        }

        function toggleARLock() {
            state.isLocked = !state.isLocked;
            
            if (state.isLocked) {
                els.lockBtn.classList.remove('bg-black/40', 'text-gray-300');
                els.lockBtn.classList.add('bg-red-500/80', 'text-white');
                els.lockIcon.setAttribute('data-lucide', 'lock');
                els.lockText.innerText = 'LOCKED';
                els.arBorder.classList.add('hidden');
                els.helperText.classList.add('opacity-0');
            } else {
                els.lockBtn.classList.add('bg-black/40', 'text-gray-300');
                els.lockBtn.classList.remove('bg-red-500/80', 'text-white');
                els.lockIcon.setAttribute('data-lucide', 'unlock');
                els.lockText.innerText = 'ADJUST';
                els.arBorder.classList.remove('hidden');
                els.helperText.classList.remove('opacity-0');
            }
            lucide.createIcons();
        }

        function updateAROpacity() {
            els.arImageContainer.style.opacity = state.settings.opacity / 100;
        }

        function updateARTransform() {
            const { x, y, scale, rotation } = state.transform;
            els.arImageContainer.style.transform = `translate(${x}px, ${y}px) rotate(${rotation}deg) scale(${scale})`;
        }

        // --- Gestures ---
        let touchStart = { x: 0, y: 0, dist: 0, angle: 0 };
        let transformStart = { x: 0, y: 0, scale: 1, rotation: 0 };

        function getDistance(t1, t2) {
            return Math.sqrt(Math.pow(t2.clientX - t1.clientX, 2) + Math.pow(t2.clientY - t1.clientY, 2));
        }

        function getAngle(t1, t2) {
            return Math.atan2(t2.clientY - t1.clientY, t2.clientX - t1.clientX) * 180 / Math.PI;
        }

        function setupGestures() {
            const layer = els.arTouchLayer;

            layer.addEventListener('touchstart', (e) => {
                if (state.isLocked) return;
                
                transformStart = { ...state.transform };

                if (e.touches.length === 1) {
                    touchStart.x = e.touches[0].clientX;
                    touchStart.y = e.touches[0].clientY;
                } else if (e.touches.length === 2) {
                    touchStart.dist = getDistance(e.touches[0], e.touches[1]);
                    touchStart.angle = getAngle(e.touches[0], e.touches[1]);
                }
            });

            layer.addEventListener('touchmove', (e) => {
                e.preventDefault();
                if (state.isLocked) return;

                if (e.touches.length === 1) {
                    const dx = e.touches[0].clientX - touchStart.x;
                    const dy = e.touches[0].clientY - touchStart.y;
                    state.transform.x = transformStart.x + dx;
                    state.transform.y = transformStart.y + dy;
                } else if (e.touches.length === 2) {
                    const newDist = getDistance(e.touches[0], e.touches[1]);
                    const newAngle = getAngle(e.touches[0], e.touches[1]);
                    
                    const scaleFactor = newDist / touchStart.dist;
                    const rotateDelta = newAngle - touchStart.angle;

                    state.transform.scale = Math.max(0.1, Math.min(5, transformStart.scale * scaleFactor));
                    state.transform.rotation = transformStart.rotation + rotateDelta;
                }
                updateARTransform();
            });
        }

        // --- Persistence / Gallery ---
        function loadProjects() {
            const saved = localStorage.getItem('tracemaster_projects');
            if (saved) {
                state.projects = JSON.parse(saved);
            }
        }

        function saveProject() {
            const newProject = {
                id: Date.now().toString(),
                image: state.processedImage,
                date: new Date().toLocaleDateString(),
                name: `Sketch ${state.projects.length + 1}`
            };
            state.projects.unshift(newProject);
            localStorage.setItem('tracemaster_projects', JSON.stringify(state.projects));
        }

        function renderGallery() {
            els.galleryGrid.innerHTML = '';
            
            if (state.projects.length === 0) {
                els.galleryEmpty.classList.remove('hidden');
            } else {
                els.galleryEmpty.classList.add('hidden');
                
                state.projects.forEach(p => {
                    const div = document.createElement('div');
                    div.className = 'bg-gray-800 rounded-xl overflow-hidden group relative';
                    div.innerHTML = `
                        <img src="${p.image}" class="w-full h-32 object-cover opacity-60">
                        <div class="p-3">
                            <p class="font-semibold text-sm truncate">${p.name}</p>
                            <p class="text-xs text-gray-500">${p.date}</p>
                        </div>
                        <button onclick="deleteProject('${p.id}')" class="absolute top-2 right-2 p-1.5 bg-red-500/80 rounded-full text-white">
                            <i data-lucide="trash-2" class="w-4 h-4"></i>
                        </button>
                    `;
                    els.galleryGrid.appendChild(div);
                });
                lucide.createIcons();
            }
        }

        // Global function for gallery delete button
        window.deleteProject = (id) => {
            if(!confirm("Delete this drawing?")) return;
            state.projects = state.projects.filter(p => p.id !== id);
            localStorage.setItem('tracemaster_projects', JSON.stringify(state.projects));
            renderGallery();
        };

    </script>
</body>
</html>
