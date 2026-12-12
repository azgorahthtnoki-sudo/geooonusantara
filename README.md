<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ATLAS NUSANTARA — Ensiklopedia Digital & SIG Indonesia | by: Azril</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Plus Jakarta Sans & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <!-- Leaflet CSS & JS untuk Peta Satelit Realistis -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin=""/>
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin=""></script>
    
    <!-- Phosphor Icons -->
    <script src="https://unpkg.com/@phosphor-icons/web"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        mono: ['"JetBrains Mono"', 'monospace'],
                    },
                    colors: {
                        emeraldNusantara: '#059669',
                        oceanNusantara: '#0284c7',
                        goldKhatulistiwa: '#d97706',
                        coralVulkanik: '#e11d48',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #f8fafc;
            color: #0f172a;
            overflow-x: hidden;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }

        /* Peta Leaflet Styling */
        #indonesia-map {
            height: 540px;
            width: 100%;
            z-index: 10;
            border-radius: 1rem;
        }
        @media (max-width: 768px) {
            #indonesia-map {
                height: 400px;
            }
        }

        /* Filter Spektral Penginderaan Jauh */
        .spectral-rgb {
            filter: contrast(1.08) saturate(1.15);
        }
        .spectral-ndvi {
            filter: hue-rotate(85deg) saturate(2.6) contrast(1.35) brightness(0.95);
        }
        .spectral-thermal {
            filter: invert(0.88) hue-rotate(190deg) saturate(3.2) contrast(1.4);
        }
        .spectral-bathymetry {
            filter: hue-rotate(175deg) saturate(2.1) contrast(1.25) brightness(0.9);
        }

        /* Animasi Radar Scanner */
        @keyframes scanline {
            0% { top: 0%; opacity: 0.9; }
            50% { opacity: 0.4; }
            100% { top: 100%; opacity: 0.9; }
        }
        .scanner-beam {
            position: absolute;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, transparent, #10b981, #38bdf8, transparent);
            box-shadow: 0 0 15px #10b981;
            animation: scanline 3.5s linear infinite;
            pointer-events: none;
            z-index: 20;
        }

        .glass-card {
            background: rgba(255, 255, 255, 0.92);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(226, 232, 240, 0.8);
        }
    </style>
</head>
<body class="antialiased selection:bg-emerald-500 selection:text-white">

    <!-- ==================== HEADER & NAVIGATION ==================== -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm">
        <!-- Top Status Strip -->
        <div class="bg-gradient-to-r from-emerald-700 via-sky-700 to-amber-600 text-white text-xs py-1.5 px-4">
            <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
                <div class="flex items-center gap-3">
                    <span class="inline-flex items-center gap-1.5 font-semibold bg-white/20 px-2.5 py-0.5 rounded-full">
                        <span class="w-2 h-2 rounded-full bg-emerald-300 animate-ping"></span>
                        SATELIT AKTIF: LAPAN-A3 / HIMAWARI-9
                    </span>
                    <span class="hidden sm:inline text-white/90">Koordinat Pusat: 0°47'21" LS, 113°55'17" BT (Nusantara)</span>
                </div>
                <div class="flex items-center gap-3 font-medium">
                    <span id="live-date-badge" class="hidden md:inline">Sabtu, 12 Desember 2026 • Musim Hujan (Muson Barat)</span>
                    <span class="bg-amber-400 text-slate-950 font-extrabold px-3 py-0.5 rounded-full shadow-sm tracking-wide">
                        ✨ by: Azril
                    </span>
                </div>
            </div>
        </div>

        <!-- Main Navbar -->
        <div class="max-w-7xl mx-auto px-4 py-3 flex flex-col lg:flex-row items-center justify-between gap-3">
            <!-- Brand Logo -->
            <div class="flex items-center justify-between w-full lg:w-auto">
                <div class="flex items-center gap-3 cursor-pointer" onclick="switchTab('peta')">
                    <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-emerald-500 via-sky-600 to-amber-500 p-0.5 shadow-md">
                        <div class="w-full h-full bg-white rounded-[14px] flex items-center justify-center">
                            <i class="ph-duotone ph-globe-hemisphere-east text-2xl text-emerald-600"></i>
                        </div>
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <h1 class="text-xl sm:text-2xl font-extrabold tracking-tight bg-gradient-to-r from-emerald-700 via-sky-700 to-amber-600 bg-clip-text text-transparent">
                                ATLAS NUSANTARA
                            </h1>
                            <span class="text-[11px] font-bold uppercase px-2 py-0.5 rounded-md bg-emerald-100 text-emerald-800 border border-emerald-200">
                                by: Azril
                            </span>
                        </div>
                        <p class="text-xs text-slate-500 font-medium">Ensiklopedia Digital, Penginderaan Jauh & SIG Indonesia</p>
                    </div>
                </div>
            </div>

            <!-- Global Quick Search -->
            <div class="relative w-full lg:w-80">
                <i class="ph ph-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-lg"></i>
                <input type="text" id="global-search" onkeyup="handleGlobalSearch(this.value)"
                    placeholder="Cari provinsi, gunung, citra, 470+ topik..."
                    class="w-full pl-10 pr-4 py-2 text-sm bg-slate-100 hover:bg-slate-200/70 focus:bg-white border border-slate-200 focus:border-sky-500 rounded-xl outline-none transition-all">
                <!-- Dropdown Hasil Pencarian Cepat -->
                <div id="global-search-results" class="hidden absolute left-0 right-0 mt-2 bg-white rounded-2xl shadow-2xl border border-slate-200 max-h-80 overflow-y-auto z-50 p-2"></div>
            </div>

            <!-- Navigation Tabs -->
            <nav class="flex items-center gap-1.5 overflow-x-auto w-full lg:w-auto pb-1 lg:pb-0">
                <button onclick="switchTab('peta')" id="nav-peta" class="nav-btn active flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all bg-emerald-600 text-white shadow-md shadow-emerald-600/20 whitespace-nowrap">
                    <i class="ph-bold ph-map-pin-area"></i> Peta Satelit & SIG
                </button>
                <button onclick="switchTab('scanner')" id="nav-scanner" class="nav-btn flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all bg-slate-100 text-slate-700 hover:bg-sky-50 hover:text-sky-700 whitespace-nowrap">
                    <i class="ph-bold ph-scan"></i> Penginderaan Jauh
                </button>
                <button onclick="switchTab('wilayah')" id="nav-wilayah" class="nav-btn flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all bg-slate-100 text-slate-700 hover:bg-amber-50 hover:text-amber-700 whitespace-nowrap">
                    <i class="ph-bold ph-buildings"></i> 38 Provinsi & Kota
                </button>
                <button onclick="switchTab('hari-ini')" id="nav-hari-ini" class="nav-btn flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all bg-slate-100 text-slate-700 hover:bg-rose-50 hover:text-rose-700 whitespace-nowrap">
                    <i class="ph-bold ph-broadcast"></i> Bumi Hari Ini & Sejarah
                </button>
                <button onclick="switchTab('ensiklopedia')" id="nav-ensiklopedia" class="nav-btn flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all bg-slate-100 text-slate-700 hover:bg-purple-50 hover:text-purple-700 whitespace-nowrap">
                    <i class="ph-bold ph-books"></i> 470+ Daftar Isi
                </button>
                <button onclick="switchTab('kuis')" id="nav-kuis" class="nav-btn flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all bg-slate-100 text-slate-700 hover:bg-teal-50 hover:text-teal-700 whitespace-nowrap">
                    <i class="ph-bold ph-exam"></i> Lab & Kuis
                </button>
            </nav>
        </div>
    </header>

    <!-- ==================== QUICK ACCESS BAR (SITUS & POIN POPULER DALAM 1 LAYAR) ==================== -->
    <div class="bg-white border-b border-slate-200/80 py-2.5 px-4">
        <div class="max-w-7xl mx-auto flex items-center gap-2 overflow-x-auto no-scrollbar">
            <span class="text-xs font-bold text-slate-400 uppercase tracking-wider whitespace-nowrap flex items-center gap-1">
                <i class="ph-fill ph-sparkle text-amber-500"></i> Jelajah Cepat:
            </span>
            <button onclick="flyToLocation(-8.058, 114.242, 'Kawah Ijen & Banyuwangi')" class="px-3 py-1 rounded-full text-xs font-semibold bg-sky-50 text-sky-700 border border-sky-200 hover:bg-sky-600 hover:text-white transition whitespace-nowrap">
                🌋 Kawah Ijen (Api Biru)
            </button>
            <button onclick="flyToLocation(-0.233, 130.517, 'Kepulauan Raja Ampat')" class="px-3 py-1 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200 hover:bg-emerald-600 hover:text-white transition whitespace-nowrap">
                🏝️ Karst Raja Ampat
            </button>
            <button onclick="flyToLocation(-0.960, 116.700, 'Ibu Kota Nusantara (IKN)')" class="px-3 py-1 rounded-full text-xs font-semibold bg-amber-50 text-amber-700 border border-amber-200 hover:bg-amber-600 hover:text-white transition whitespace-nowrap">
                🏛️ Ibu Kota Nusantara (IKN)
            </button>
            <button onclick="flyToLocation(-7.540, 110.446, 'Gunung Merapi')" class="px-3 py-1 rounded-full text-xs font-semibold bg-rose-50 text-rose-700 border border-rose-200 hover:bg-rose-600 hover:text-white transition whitespace-nowrap">
                🔥 Gunung Merapi
            </button>
            <button onclick="flyToLocation(2.683, 98.850, 'Kaldera Danau Toba')" class="px-3 py-1 rounded-full text-xs font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200 hover:bg-indigo-600 hover:text-white transition whitespace-nowrap">
                🌊 Supervolcano Toba
            </button>
            <button onclick="flyToLocation(-4.083, 137.183, 'Puncak Jaya (Carstensz)')" class="px-3 py-1 rounded-full text-xs font-semibold bg-cyan-50 text-cyan-700 border border-cyan-200 hover:bg-cyan-600 hover:text-white transition whitespace-nowrap">
                🏔️ Gletser Puncak Jaya
            </button>
            <button onclick="flyToLocation(-8.550, 119.483, 'Taman Nasional Komodo')" class="px-3 py-1 rounded-full text-xs font-semibold bg-orange-50 text-orange-700 border border-orange-200 hover:bg-orange-600 hover:text-white transition whitespace-nowrap">
                🦎 Garis Wallace & Komodo
            </button>
        </div>
    </div>

    <!-- ==================== MAIN CONTENT CONTAINER ==================== -->
    <main class="max-w-7xl mx-auto px-4 py-6">

        <!-- ===================================================================== -->
        <!-- TAB 1: PETA SATELIT REALISTIS & SIG INTERAKTIF                        -->
        <!-- ===================================================================== -->
        <section id="tab-peta" class="tab-section space-y-6">
            <!-- Hero Banner Mini -->
            <div class="rounded-3xl bg-gradient-to-r from-emerald-800 via-sky-800 to-indigo-900 text-white p-6 sm:p-8 shadow-xl relative overflow-hidden">
                <div class="relative z-10 flex flex-col lg:flex-row lg:items-center justify-between gap-6">
                    <div class="max-w-2xl">
                        <div class="inline-flex items-center gap-2 bg-white/15 backdrop-blur-md px-3 py-1 rounded-full text-xs font-bold text-amber-300 mb-3">
                            <i class="ph-fill ph-satellite"></i> CITRA SATELIT RESOLUSI TINGGI INDONESIA • BY: AZRIL
                        </div>
                        <h2 class="text-2xl sm:text-3xl font-extrabold leading-tight mb-2">
                            Jelajahi Bumi Nusantara Secara Nyata dari Orbit Satelit
                        </h2>
                        <p class="text-sm sm:text-base text-sky-100">
                            Sentuh, perbesar (zoom), dan klik titik wilayah di seluruh Indonesia. Aktifkan lapisan <strong>Garis Wallace, Weber, Lydekker</strong>, serta <strong>Cincin Api Pasifik</strong> untuk mempelajari geografi secara langsung.
                        </p>
                    </div>
                    <!-- Statistik Ringkas Indonesia -->
                    <div class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-2 gap-3 shrink-0">
                        <div class="bg-white/10 backdrop-blur-md rounded-2xl p-3 border border-white/15">
                            <div class="text-xs text-emerald-300 font-semibold">Total Pulau</div>
                            <div class="text-xl font-extrabold">17.380+</div>
                        </div>
                        <div class="bg-white/10 backdrop-blur-md rounded-2xl p-3 border border-white/15">
                            <div class="text-xs text-sky-300 font-semibold">Provinsi Resmi</div>
                            <div class="text-xl font-extrabold">38 Provinsi</div>
                        </div>
                        <div class="bg-white/10 backdrop-blur-md rounded-2xl p-3 border border-white/15">
                            <div class="text-xs text-amber-300 font-semibold">Gunung Api Aktif</div>
                            <div class="text-xl font-extrabold">127 Gunung</div>
                        </div>
                        <div class="bg-white/10 backdrop-blur-md rounded-2xl p-3 border border-white/15">
                            <div class="text-xs text-rose-300 font-semibold">Luas Total (ZEE)</div>
                            <div class="text-xl font-extrabold">8,3 Juta km²</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Grid Peta Satelit + Panel Inspector Wilayah -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <!-- Kolom Kiri (8 cols): Peta Satelit & Kontrol Layer -->
                <div class="lg:col-span-8 bg-white rounded-3xl p-4 shadow-lg border border-slate-200/80 space-y-4">
                    <!-- Kontrol Layer Peta -->
                    <div class="flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-slate-100">
                        <div class="flex flex-wrap items-center gap-1.5">
                            <span class="text-xs font-bold text-slate-500 mr-1">Mode Peta:</span>
                            <button onclick="setBaseMap('satellite')" id="btn-map-satellite" class="map-mode-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-sky-600 text-white shadow-sm">
                                🛰️ Satelit Asli
                            </button>
                            <button onclick="setBaseMap('topo')" id="btn-map-topo" class="map-mode-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200">
                                ⛰️ Topografi
                            </button>
                            <button onclick="setBaseMap('street')" id="btn-map-street" class="map-mode-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200">
                                🗺️ Administrasi
                            </button>
                        </div>

                        <!-- Toggle Garis Biogeografi & Tektonik -->
                        <div class="flex flex-wrap items-center gap-2">
                            <label class="inline-flex items-center gap-1.5 text-xs font-semibold bg-amber-50 text-amber-800 px-2.5 py-1.5 rounded-xl border border-amber-200 cursor-pointer">
                                <input type="checkbox" id="toggle-biogeo" checked onchange="toggleMapOverlays()" class="accent-amber-600 rounded">
                                Garis Wallace-Weber-Lydekker
                            </label>
                            <label class="inline-flex items-center gap-1.5 text-xs font-semibold bg-rose-50 text-rose-800 px-2.5 py-1.5 rounded-xl border border-rose-200 cursor-pointer">
                                <input type="checkbox" id="toggle-ringoffire" checked onchange="toggleMapOverlays()" class="accent-rose-600 rounded">
                                Cincin Api Pasifik
                            </label>
                        </div>
                    </div>

                    <!-- Kanvas Peta Leaflet -->
                    <div class="relative rounded-2xl overflow-hidden border border-slate-200 shadow-inner">
                        <div id="indonesia-map"></div>
                        <!-- Legenda Floating di Peta -->
                        <div class="absolute bottom-3 left-3 z-20 bg-white/95 backdrop-blur-md p-2.5 rounded-xl shadow-md border border-slate-200 text-[11px] space-y-1 max-w-[230px]">
                            <div class="font-bold text-slate-800">Legenda SIG Nusantara:</div>
                            <div class="flex items-center gap-2"><span class="w-3 h-0.5 bg-amber-500 inline-block"></span> Garis Wallace & Weber</div>
                            <div class="flex items-center gap-2"><span class="w-3 h-0.5 bg-purple-600 inline-block"></span> Garis Lydekker (Australis)</div>
                            <div class="flex items-center gap-2"><span class="w-3 h-0.5 bg-rose-600 border-b border-dashed inline-block"></span> Jalur Subduksi / Ring of Fire</div>
                        </div>
                    </div>
                </div>

                <!-- Kolom Kanan (4 cols): Panel Deteksi & Profil Wilayah Terpilih -->
                <div class="lg:col-span-4 bg-white rounded-3xl shadow-lg border border-slate-200/80 overflow-hidden flex flex-col">
                    <div class="relative h-52 bg-slate-900">
                        <img id="inspector-img" src="https://images.unsplash.com/photo-1516690561799-46d8f74f9abf?auto=format&fit=crop&w=900&q=80" 
                             onerror="this.src='https://placehold.co/800x500/0284c7/ffffff?text=Citra+Nusantara'"
                             alt="Foto Wilayah" class="w-full h-full object-cover transition-all duration-500">
                        <div class="absolute inset-0 bg-gradient-to-t from-slate-950/90 via-slate-900/30 to-transparent"></div>
                        <span id="inspector-badge" class="absolute top-3 left-3 bg-emerald-500 text-white text-xs font-bold px-3 py-1 rounded-full shadow">
                            TITIK PANTAU SATELIT
                        </span>
                        <div class="absolute bottom-3 left-4 right-4 text-white">
                            <p id="inspector-coords" class="text-[11px] font-mono text-emerald-300">0°14'S 130°31'E • Elevasi: 120 mdpl</p>
                            <h3 id="inspector-title" class="text-xl font-extrabold leading-snug">Kepulauan Raja Ampat, Papua Barat Daya</h3>
                        </div>
                    </div>

                    <div class="p-5 flex-1 flex flex-col justify-between space-y-4">
                        <div class="space-y-3">
                            <p id="inspector-desc" class="text-sm text-slate-600 leading-relaxed">
                                Gugusan kepulauan karst purba di jantung Segitiga Terumbu Karang Dunia dengan keanekaragaman hayati laut tertinggi di Bumi. Terletak di zona fauna Australis (timur Garis Lydekker).
                            </p>

                            <div class="grid grid-cols-2 gap-2.5 pt-1">
                                <div class="bg-slate-50 p-2.5 rounded-xl border border-slate-100">
                                    <div class="text-[11px] text-slate-400 font-semibold">Ibu Kota / Pusat</div>
                                    <div id="inspector-capital" class="text-xs font-bold text-slate-800">Sorong / Waisai</div>
                                </div>
                                <div class="bg-slate-50 p-2.5 rounded-xl border border-slate-100">
                                    <div class="text-[11px] text-slate-400 font-semibold">Zona Waktu & Flora</div>
                                    <div id="inspector-zone" class="text-xs font-bold text-emerald-700">WIT • Zona Australis</div>
                                </div>
                                <div class="bg-slate-50 p-2.5 rounded-xl border border-slate-100">
                                    <div class="text-[11px] text-slate-400 font-semibold">Bentang Alam Utama</div>
                                    <div id="inspector-landmark" class="text-xs font-bold text-slate-800">Karst Wayag & Misool</div>
                                </div>
                                <div class="bg-slate-50 p-2.5 rounded-xl border border-slate-100">
                                    <div class="text-[11px] text-slate-400 font-semibold">Status Geologis</div>
                                    <div id="inspector-geo" class="text-xs font-bold text-sky-700">Paparan Sahul</div>
                                </div>
                            </div>
                        </div>

                        <div class="pt-2 flex gap-2">
                            <button onclick="sendCurrentLocationToScanner()" class="flex-1 bg-gradient-to-r from-emerald-600 to-sky-600 hover:from-emerald-700 hover:to-sky-700 text-white font-bold text-xs py-3 px-4 rounded-xl shadow-md transition flex items-center justify-center gap-2">
                                <i class="ph-bold ph-radar"></i> Deteksi Sensor Spektral
                            </button>
                            <button onclick="switchTab('wilayah')" class="bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs py-3 px-3.5 rounded-xl transition">
                                38 Provinsi →
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- TAB 2: SCANNER & DETEKTOR PENGINDERAAN JAUH (REMOTE SENSING)           -->
        <!-- ===================================================================== -->
        <section id="tab-scanner" class="tab-section hidden space-y-6">
            <div class="bg-white rounded-3xl p-6 shadow-lg border border-slate-200">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-5 border-b border-slate-100">
                    <div>
                        <span class="text-xs font-bold text-sky-600 uppercase tracking-wider">Laboratorium Penginderaan Jauh • by: Azril</span>
                        <h2 class="text-2xl font-extrabold text-slate-900">Pemindai Citra Satelit Multispektral Indonesia</h2>
                        <p class="text-sm text-slate-500">Pilih target wilayah di Indonesia dan ubah saluran spektral sensor satelit untuk mendeteksi suhu termal, kerapatan vegetasi (NDVI), dan kedalaman laut.</p>
                    </div>
                    <!-- Pemilih Target Lokasi Citra -->
                    <div class="flex flex-wrap gap-2">
                        <select id="scanner-target-select" onchange="updateScannerTarget(this.value)" class="bg-slate-100 border border-slate-300 text-slate-800 text-sm font-bold rounded-xl px-4 py-2.5 outline-none focus:border-sky-500">
                            <option value="ijen">🌋 Kawah Ijen & Kaldera Banyuwangi</option>
                            <option value="kalimantan">🌳 Hutan Hujan Tropis Kalimantan (Mahakam)</option>
                            <option value="jakarta">🏙️ Teluk Jakarta & Urbanisasi Jabodetabek</option>
                            <option value="rajaampat">🌊 Terumbu Karang & Atol Raja Ampat</option>
                            <option value="merapi">🔥 Kubah Lava Gunung Merapi, DIY-Jateng</option>
                            <option value="toba">💧 Kaldera Supervolcano Danau Toba</option>
                        </select>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 mt-6">
                    <!-- Layar Citra Satelit Interaktif -->
                    <div class="lg:col-span-7 space-y-4">
                        <div class="relative rounded-2xl overflow-hidden bg-slate-950 h-80 sm:h-96 shadow-xl border-2 border-slate-800">
                            <div class="scanner-beam"></div>
                            <img id="scanner-image" src="https://images.unsplash.com/photo-1588668214407-6ea9a6d8c272?auto=format&fit=crop&w=1200&q=85" 
                                 onerror="this.src='https://placehold.co/1000x600/0f172a/38bdf8?text=Citra+Satelit+Multispektral'"
                                 alt="Citra Satelit" class="w-full h-full object-cover spectral-rgb transition-all duration-500">
                            
                            <!-- HUD Overlay Satelit -->
                            <div class="absolute top-3 left-3 right-3 flex justify-between items-start pointer-events-none">
                                <div class="bg-slate-950/80 backdrop-blur-md text-emerald-400 font-mono text-xs px-3 py-1.5 rounded-lg border border-emerald-500/30">
                                    SENSOR: <span id="hud-band-name">BAND 4-3-2 (TRUE COLOR RGB)</span><br>
                                    RESOLUSI SPASIAL: 10m (SENTINEL-2 / LAPAN)
                                </div>
                                <div class="bg-slate-950/80 backdrop-blur-md text-amber-300 font-mono text-xs px-3 py-1.5 rounded-lg border border-amber-500/30 text-right">
                                    ORBIT: SUN-SYNCHRONOUS<br>
                                    BY: AZRIL GIS ENGINE
                                </div>
                            </div>

                            <div class="absolute bottom-3 left-3 right-3 bg-slate-950/80 backdrop-blur-md text-white px-4 py-2 rounded-xl border border-white/10 flex flex-wrap justify-between items-center text-xs font-mono">
                                <span id="hud-target-coord">8°03'29" LS, 114°14'31" BT</span>
                                <span id="hud-analysis-status" class="text-emerald-400">● DETEKSI SPEKTRAL STABIL</span>
                            </div>
                        </div>

                        <!-- Tombol Band Spektral -->
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                            <button onclick="setSpectralBand('rgb')" id="band-rgb" class="band-btn p-3 rounded-xl border-2 border-sky-600 bg-sky-50 text-sky-900 text-left transition">
                                <div class="text-xs font-extrabold">👁️ True Color RGB</div>
                                <div class="text-[11px] text-slate-600">Warna alami tampak mata</div>
                            </button>
                            <button onclick="setSpectralBand('ndvi')" id="band-ndvi" class="band-btn p-3 rounded-xl border border-slate-200 bg-white hover:bg-emerald-50 text-slate-800 text-left transition">
                                <div class="text-xs font-extrabold text-emerald-700">🌿 Vegetasi (NDVI)</div>
                                <div class="text-[11px] text-slate-500">Inframerah dekat (Hutan)</div>
                            </button>
                            <button onclick="setSpectralBand('thermal')" id="band-thermal" class="band-btn p-3 rounded-xl border border-slate-200 bg-white hover:bg-rose-50 text-slate-800 text-left transition">
                                <div class="text-xs font-extrabold text-rose-600">🌡️ Thermal IR</div>
                                <div class="text-[11px] text-slate-500">Suhu permukaan & kawah</div>
                            </button>
                            <button onclick="setSpectralBand('bathymetry')" id="band-bathymetry" class="band-btn p-3 rounded-xl border border-slate-200 bg-white hover:bg-indigo-50 text-slate-800 text-left transition">
                                <div class="text-xs font-extrabold text-indigo-700">🌊 Batimetri Laut</div>
                                <div class="text-[11px] text-slate-500">Kedalaman pesisir & karang</div>
                            </button>
                        </div>
                    </div>

                    <!-- Hasil Pembacaan Telemetri Sensor -->
                    <div class="lg:col-span-5 bg-slate-50 rounded-2xl p-5 border border-slate-200 flex flex-col justify-between space-y-4">
                        <div class="space-y-4">
                            <div class="flex items-center justify-between">
                                <h3 class="font-extrabold text-slate-900 text-lg">Hasil Interpretasi Citra</h3>
                                <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800">Real-Time Telemetry</span>
                            </div>

                            <p id="scanner-interpretation" class="text-sm text-slate-600 leading-relaxed bg-white p-3.5 rounded-xl border border-slate-200">
                                Kaldera Ijen memperlihatkan danau kawah asam berwarna hijau toska (pH &lt; 0,5) dengan endapan belerang aktif di dinding kawah dan sabuk hutan pegunungan di lereng luar.
                            </p>

                            <!-- Bar Indikator Sensor -->
                            <div class="space-y-3">
                                <div>
                                    <div class="flex justify-between text-xs font-bold mb-1">
                                        <span class="text-slate-600">Indeks Kerapatan Vegetasi (NDVI)</span>
                                        <span id="val-ndvi" class="text-emerald-600">0.68 (Hutan Pegunungan)</span>
                                    </div>
                                    <div class="w-full h-2.5 bg-slate-200 rounded-full overflow-hidden">
                                        <div id="bar-ndvi" class="h-full bg-emerald-500 rounded-full transition-all duration-500" style="width: 68%"></div>
                                    </div>
                                </div>

                                <div>
                                    <div class="flex justify-between text-xs font-bold mb-1">
                                        <span class="text-slate-600">Suhu Permukaan Tanah / Kawah (LST)</span>
                                        <span id="val-temp" class="text-rose-600">34.2°C (Anomali Solfatara)</span>
                                    </div>
                                    <div class="w-full h-2.5 bg-slate-200 rounded-full overflow-hidden">
                                        <div id="bar-temp" class="h-full bg-rose-500 rounded-full transition-all duration-500" style="width: 62%"></div>
                                    </div>
                                </div>

                                <div>
                                    <div class="flex justify-between text-xs font-bold mb-1">
                                        <span class="text-slate-600">Kelembapan & Tutupan Awan</span>
                                        <span id="val-cloud" class="text-sky-600">14% (Langit Cerah)</span>
                                    </div>
                                    <div class="w-full h-2.5 bg-slate-200 rounded-full overflow-hidden">
                                        <div id="bar-cloud" class="h-full bg-sky-500 rounded-full transition-all duration-500" style="width: 14%"></div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <div class="bg-amber-50 border border-amber-200 rounded-xl p-3 text-xs text-amber-900">
                            <strong>💡 Unsur Interpretasi Citra:</strong> Rona (cerah/gelap), tekstur (halus pada danau, kasar pada tajuk hutan), pola aliran sungai radial sentripetal, dan asosiasi geomorfologi vulkanik.
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- TAB 3: DIREKTORI LENGKAP 38 PROVINSI, KOTA & PULAU INDONESIA          -->
        <!-- ===================================================================== -->
        <section id="tab-wilayah" class="tab-section hidden space-y-6">
            <div class="bg-white rounded-3xl p-6 shadow-lg border border-slate-200 space-y-5">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
                    <div>
                        <span class="text-xs font-bold text-amber-600 uppercase tracking-wider">Database Wilayah Administratif NKRI • by: Azril</span>
                        <h2 class="text-2xl font-extrabold text-slate-900">Direktori Lengkap 38 Provinsi & Kota di Indonesia</h2>
                        <p class="text-sm text-slate-500">Telusuri seluruh 38 provinsi dari Sabang (Aceh) sampai Merauke (Papua Selatan), lengkap dengan ibu kota, pulau, kota besar, dan ciri geografisnya.</p>
                    </div>
                    <!-- Search Provinsi -->
                    <div class="relative w-full md:w-72">
                        <i class="ph ph-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400"></i>
                        <input type="text" id="province-search" onkeyup="filterProvinces()" placeholder="Cari provinsi / ibu kota / kota..."
                            class="w-full pl-10 pr-4 py-2.5 text-sm bg-slate-100 border border-slate-200 rounded-xl focus:bg-white focus:border-amber-500 outline-none">
                    </div>
                </div>

                <!-- Filter Gugus Pulau -->
                <div class="flex flex-wrap gap-2 pt-1">
                    <button onclick="setRegionFilter('Semua')" class="region-filter-btn active px-3.5 py-1.5 rounded-xl text-xs font-bold bg-amber-600 text-white">Semua (38)</button>
                    <button onclick="setRegionFilter('Sumatra')" class="region-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-emerald-50">Sumatra (10)</button>
                    <button onclick="setRegionFilter('Jawa')" class="region-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-sky-50">Jawa (6)</button>
                    <button onclick="setRegionFilter('Kalimantan')" class="region-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-amber-50">Kalimantan (5)</button>
                    <button onclick="setRegionFilter('Sulawesi')" class="region-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-rose-50">Sulawesi (6)</button>
                    <button onclick="setRegionFilter('Bali & Nusa Tenggara')" class="region-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-orange-50">Bali & Nusa Tenggara (3)</button>
                    <button onclick="setRegionFilter('Maluku')" class="region-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-indigo-50">Maluku (2)</button>
                    <button onclick="setRegionFilter('Papua')" class="region-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-teal-50">Papua (6)</button>
                </div>

                <!-- Grid Kartu 38 Provinsi -->
                <div id="provinces-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5 pt-2">
                    <!-- Diisi otomatis via JavaScript -->
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- TAB 4: MONITOR BUMI HARI INI & LINIMASA SEJARAH GEOGRAFI              -->
        <!-- ===================================================================== -->
        <section id="tab-hari-ini" class="tab-section hidden space-y-6">
            <!-- Header Bumi Hari Ini -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <div class="lg:col-span-2 bg-gradient-to-br from-sky-900 via-slate-900 to-emerald-950 text-white rounded-3xl p-6 sm:p-8 shadow-xl space-y-5">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <span class="px-3 py-1 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-400/30 text-xs font-bold">
                            📡 MONITOR BUMI & ATMOSFER NUSANTARA HARI INI
                        </span>
                        <span class="font-mono text-xs text-amber-300 font-bold">12 DESEMBER 2026 • BY: AZRIL</span>
                    </div>
                    <h2 class="text-2xl sm:text-3xl font-extrabold">Kondisi Klimatologi & Geodinamika Indonesia Saat Ini</h2>
                    <p class="text-sm text-slate-300 leading-relaxed">
                        Pada bulan <strong>Desember</strong>, matahari berada di belahan bumi selatan (mendekati garis balik selatan 23,5° LS). Indonesia mengalami puncak <strong>Angin Muson Barat</strong> yang bertiup dari Benua Asia menuju Benua Australia melewati Samudra Hindia, membawa uap air tinggi dan curah hujan lebat di sebagian besar wilayah Nusantara.
                    </p>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 pt-2">
                        <div class="bg-white/10 rounded-2xl p-4 border border-white/10">
                            <div class="text-xs text-sky-300 font-bold">Pola Angin & Musim</div>
                            <div class="text-base font-extrabold mt-1">Musim Hujan</div>
                            <div class="text-xs text-slate-300 mt-1">Angin Muson Barat dominan, kelembapan 78%–92%.</div>
                        </div>
                        <div class="bg-white/10 rounded-2xl p-4 border border-white/10">
                            <div class="text-xs text-amber-300 font-bold">Suhu Muka Laut (SST)</div>
                            <div class="text-base font-extrabold mt-1">28.5°C – 30.2°C</div>
                            <div class="text-xs text-slate-300 mt-1">Perairan hangat memicu pertumbuhan awan konvektif.</div>
                        </div>
                        <div class="bg-white/10 rounded-2xl p-4 border border-white/10">
                            <div class="text-xs text-rose-300 font-bold">Status Vulkanik & Tektonik</div>
                            <div class="text-base font-extrabold mt-1">Waspada Cincin Api</div>
                            <div class="text-xs text-slate-300 mt-1">Pemantauan aktif Merapi, Semeru, Lewotobi & Marapi.</div>
                        </div>
                    </div>
                </div>

                <!-- Kartu Peringatan & Fakta Hari Ini -->
                <div class="bg-white rounded-3xl p-6 shadow-lg border border-slate-200 flex flex-col justify-between space-y-4">
                    <div>
                        <h3 class="text-lg font-extrabold text-slate-900 flex items-center gap-2">
                            <i class="ph-fill ph-clock-countdown text-rose-600"></i> Sorotan Hari Ini & Kemarin
                        </h3>
                        <div class="mt-4 space-y-3">
                            <div class="p-3 rounded-2xl bg-sky-50 border border-sky-100">
                                <div class="text-[11px] font-bold text-sky-700">HARI INI • 12 DESEMBER 2026</div>
                                <div class="text-xs font-bold text-slate-800 mt-0.5">Puncak Konvergensi Awan (ITCZ) di Jawa & Kalimantan</div>
                                <p class="text-xs text-slate-600 mt-1">Citra satelit Himawari mendeteksi gugusan awan Cumulonimbus di sepanjang Pulau Jawa, Sumatra bagian selatan, dan Kalimantan Tengah.</p>
                            </div>
                            <div class="p-3 rounded-2xl bg-amber-50 border border-amber-100">
                                <div class="text-[11px] font-bold text-amber-700">MEMORI SEJARAH • 12 DESEMBER 1992</div>
                                <div class="text-xs font-bold text-slate-800 mt-0.5">Gempa & Tsunami Flores (Mw 7.8)</div>
                                <p class="text-xs text-slate-600 mt-1">Peristiwa tektonik besar di Laut Flores yang memicu gelombang tsunami hingga Pulau Babi dan menjadi tonggak penting mitigasi kebencanaan Indonesia.</p>
                            </div>
                        </div>
                    </div>
                    <div class="text-xs text-slate-400 font-medium text-center pt-2 border-t border-slate-100">
                        Kurasi Data Geosains & Sejarah • by: Azril
                    </div>
                </div>
            </div>

            <!-- Linimasa Sejarah Pembentukan Bumi & Wilayah Indonesia -->
            <div class="bg-white rounded-3xl p-6 sm:p-8 shadow-lg border border-slate-200">
                <h3 class="text-xl font-extrabold text-slate-900 mb-6">Linimasa Geologi, Sejarah Wilayah & Peristiwa Besar Indonesia</h3>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
                    <div class="p-4 rounded-2xl bg-emerald-50/70 border border-emerald-200 space-y-2">
                        <span class="text-xs font-extrabold px-2.5 py-1 rounded-lg bg-emerald-600 text-white">74.000 Tahun Lalu</span>
                        <h4 class="font-bold text-slate-900">Letusan Supervolcano Toba</h4>
                        <p class="text-xs text-slate-600 leading-relaxed">Letusan eksplosif VEI-8 membentuk Kaldera Danau Toba sepanjang 100 km dan memicu musim dingin vulkanik global.</p>
                    </div>
                    <div class="p-4 rounded-2xl bg-sky-50/70 border border-sky-200 space-y-2">
                        <span class="text-xs font-extrabold px-2.5 py-1 rounded-lg bg-sky-600 text-white">12.000 Tahun Lalu</span>
                        <h4 class="font-bold text-slate-900">Tenggelamnya Paparan Sunda & Sahul</h4>
                        <p class="text-xs text-slate-600 leading-relaxed">Berakhirnya Zaman Es (Pleistosen) menaikkan permukaan laut hingga 120 meter, membentuk kepulauan Indonesia modern.</p>
                    </div>
                    <div class="p-4 rounded-2xl bg-rose-50/70 border border-rose-200 space-y-2">
                        <span class="text-xs font-extrabold px-2.5 py-1 rounded-lg bg-rose-600 text-white">1815 & 1883</span>
                        <h4 class="font-bold text-slate-900">Erupsi Tambora & Krakatau</h4>
                        <p class="text-xs text-slate-600 leading-relaxed">Letusan Tambora (1815) menyebabkan "Tahun Tanpa Musim Panas" di dunia; Krakatau (1883) terdengar hingga 4.800 km.</p>
                    </div>
                    <div class="p-4 rounded-2xl bg-amber-50/70 border border-amber-200 space-y-2">
                        <span class="text-xs font-extrabold px-2.5 py-1 rounded-lg bg-amber-600 text-white">1957 – Sekarang</span>
                        <h4 class="font-bold text-slate-900">Deklarasi Djuanda & 38 Provinsi</h4>
                        <p class="text-xs text-slate-600 leading-relaxed">Menyatukan laut antar-pulau menjadi kedaulatan utuh NKRI (UNCLOS 1982) hingga pemekaran 38 provinsi dan pembangunan IKN.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- TAB 5: ENSIKLOPEDIA MASTER DAFTAR ISI ATLAS NUSANTARA (470+ TOPIK)    -->
        <!-- ===================================================================== -->
        <section id="tab-ensiklopedia" class="tab-section hidden space-y-6">
            <div class="bg-white rounded-3xl p-6 shadow-lg border border-slate-200 space-y-5">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-slate-100 pb-5">
                    <div>
                        <span class="text-xs font-bold text-purple-600 uppercase tracking-wider">Master Checklist Kurikulum & Riset • by: Azril</span>
                        <h2 class="text-2xl font-extrabold text-slate-900">Master Daftar Isi Ensiklopedia Atlas Nusantara (470+ Topik)</h2>
                        <p class="text-sm text-slate-500">Klik topik mana saja untuk membuka ringkasan ilmu kebumian, geografi, pemetaan, dan penginderaan jauh Indonesia.</p>
                    </div>
                    <div class="relative w-full md:w-80">
                        <i class="ph ph-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400"></i>
                        <input type="text" id="encyclopedia-search" onkeyup="filterEncyclopedia()" placeholder="Cari dari 470+ topik (misal: NDVI, ZEE, Sesar)..."
                            class="w-full pl-10 pr-4 py-2.5 text-sm bg-slate-100 border border-slate-200 rounded-xl focus:bg-white focus:border-purple-500 outline-none">
                    </div>
                </div>

                <!-- Container Kategori & Topik -->
                <div id="encyclopedia-container" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
                    <!-- Diisi otomatis via JavaScript dari Master Daftar Isi -->
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- TAB 6: LABORATORIUM & KUIS GEOGRAFI INTERAKTIF                        -->
        <!-- ===================================================================== -->
        <section id="tab-kuis" class="tab-section hidden space-y-6">
            <div class="max-w-3xl mx-auto bg-white rounded-3xl p-6 sm:p-8 shadow-lg border border-slate-200 space-y-6">
                <div class="flex items-center justify-between border-b border-slate-100 pb-4">
                    <div>
                        <span class="text-xs font-bold text-teal-600 uppercase">Uji Kompetensi Geosains • by: Azril</span>
                        <h2 class="text-2xl font-extrabold text-slate-900">Laboratorium Kuis Geografi & Penginderaan Jauh</h2>
                    </div>
                    <div class="bg-teal-50 text-teal-800 border border-teal-200 px-4 py-2 rounded-2xl text-sm font-extrabold">
                        Skor: <span id="quiz-score">0</span> / <span id="quiz-total">5</span>
                    </div>
                </div>

                <div id="quiz-box" class="space-y-4">
                    <!-- Soal kuis dimuat via JS -->
                </div>
            </div>
        </section>

    </main>

    <!-- ==================== MODAL DETAIL MATERI / PROVINSI ==================== -->
    <div id="detail-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-xl w-full overflow-hidden shadow-2xl border border-slate-200 animate-fade-in">
            <div class="relative h-48 bg-slate-900">
                <img id="modal-img" src="https://images.unsplash.com/photo-1518548419970-58e3b4079ab2?auto=format&fit=crop&w=900&q=80" 
                     onerror="this.src='https://placehold.co/800x400/059669/ffffff?text=Atlas+Nusantara'"
                     alt="Ilustrasi Materi" class="w-full h-full object-cover">
                <div class="absolute inset-0 bg-gradient-to-t from-slate-950/90 via-slate-900/40 to-transparent"></div>
                <button onclick="closeModal()" class="absolute top-3 right-3 w-9 h-9 rounded-full bg-white/20 hover:bg-white/40 text-white flex items-center justify-center backdrop-blur-md transition">
                    <i class="ph-bold ph-x text-lg"></i>
                </button>
                <div class="absolute bottom-3 left-5 right-5 text-white">
                    <span id="modal-category" class="text-[11px] font-bold uppercase px-2.5 py-0.5 rounded-full bg-emerald-500 text-white">Kategori</span>
                    <h3 id="modal-title" class="text-xl font-extrabold mt-1">Judul Topik</h3>
                </div>
            </div>
            <div class="p-6 space-y-4">
                <p id="modal-body" class="text-sm text-slate-700 leading-relaxed"></p>
                <div id="modal-meta" class="bg-slate-50 p-3.5 rounded-2xl border border-slate-200 text-xs text-slate-600 space-y-1"></div>
                <div class="flex justify-between items-center pt-2">
                    <span class="text-xs font-bold text-slate-400">Atlas Nusantara • by: Azril</span>
                    <button onclick="closeModal()" class="px-5 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold transition">
                        Tutup & Lanjutkan Belajar
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== FOOTER RESMI ==================== -->
    <footer class="bg-slate-900 text-slate-300 mt-12 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 py-8 flex flex-col md:flex-row items-center justify-between gap-4">
            <div class="text-center md:text-left">
                <div class="flex items-center justify-center md:justify-start gap-2">
                    <span class="text-lg font-extrabold text-white tracking-tight">ATLAS NUSANTARA</span>
                    <span class="bg-gradient-to-r from-emerald-500 to-amber-500 text-slate-950 text-xs font-extrabold px-3 py-0.5 rounded-full">
                        by: Azril
                    </span>
                </div>
                <p class="text-xs text-slate-400 mt-1">
                    Ensiklopedia Digital Geografi, Penginderaan Jauh, Kartografi & Sistem Informasi Geografis Seluruh Indonesia.
                </p>
            </div>
            <div class="text-xs text-slate-400 text-center md:text-right">
                <p>Citra Satelit: Esri World Imagery / Sentinel-2 • Peta Interaktif: Leaflet SIG</p>
                <p class="text-emerald-400 font-semibold mt-0.5">© 2026 Atlas Nusantara Indonesia — Dikembangkan oleh Azril</p>
            </div>
        </div>
    </footer>

    <!-- ==================== JAVASCRIPT APPLICATION LOGIC ==================== -->
    <script>
        // =========================================================================
        // 1. DATABASE LENGKAP 38 PROVINSI INDONESIA (REALISTIS & TERSTRUKTUR)
        // =========================================================================
        const provincesData = [
            { name: "Aceh", capital: "Banda Aceh", region: "Sumatra", lat: 5.548, lng: 95.323, area: "56.835 km²", cities: "Banda Aceh, Sabang, Lhokseumawe, Langsa, Subulussalam", landmark: "Gunung Leuser & Pulau Weh", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1589308078059-be1415eab4c3?auto=format&fit=crop&w=800&q=80", desc: "Provinsi paling barat Indonesia di ujung utara Pulau Sumatra dengan ekosistem Hutan Leuser dan titik nol kilometer di Pulau Weh." },
            { name: "Sumatera Utara", capital: "Medan", region: "Sumatra", lat: 3.595, lng: 98.672, area: "72.460 km²", cities: "Medan, Binjai, Pematangsiantar, Tebing Tinggi, Sibolga", landmark: "Kaldera Danau Toba & Gunung Sinabung", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1555400038-63f5ba517a47?auto=format&fit=crop&w=800&q=80", desc: "Memiliki danau vulkanik terbesar di dunia (Danau Toba) dengan Pulau Samosir di tengahnya serta kepulauan Nias di Samudra Hindia." },
            { name: "Sumatera Barat", capital: "Padang", region: "Sumatra", lat: -0.947, lng: 100.417, area: "42.120 km²", cities: "Padang, Bukittinggi, Payakumbuh, Solok, Pariaman", landmark: "Ngarai Sianok, Gunung Marapi & Kepulauan Mentawai", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1577717903315-1691ae25ab3f?auto=format&fit=crop&w=800&q=80", desc: "Dilintasi Pegunungan Bukit Barisan dan Sesar Semangko yang membentuk lembah patahan indah seperti Ngarai Sianok dan Danau Maninjau." },
            { name: "Riau", capital: "Pekanbaru", region: "Sumatra", lat: 0.507, lng: 101.447, area: "89.936 km²", cities: "Pekanbaru, Dumai, Bengkalis, Siak", landmark: "Sungai Siak & Ekosistem Gambut", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1518548419970-58e3b4079ab2?auto=format&fit=crop&w=800&q=80", desc: "Terletak di pesisir timur Sumatra yang menghadap Selat Malaka dengan sungai-sungai besar seperti Sungai Siak, Kampar, dan Indragiri." },
            { name: "Kepulauan Riau", capital: "Tanjungpinang", region: "Sumatra", lat: 0.918, lng: 104.455, area: "8.270 km²", cities: "Batam, Tanjungpinang, Bintan, Natuna, Anambas", landmark: "Kepulauan Natuna & Anambas", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1537996194471-e657df975ab4?auto=format&fit=crop&w=800&q=80", desc: "Provinsi kepulauan strategis di Laut Natuna Utara yang berbatasan maritim langsung dengan Singapura, Malaysia, dan Vietnam." },
            { name: "Jambi", capital: "Jambi", region: "Sumatra", lat: -1.610, lng: 103.613, area: "49.027 km²", cities: "Jambi, Sungai Penuh, Muara Bungo", landmark: "Gunung Kerinci & Sungai Batanghari", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=800&q=80", desc: "Memiliki Gunung Kerinci (3.805 mdpl) sebagai gunung berapi tertinggi di Indonesia serta Sungai Batanghari yang merupakan sungai terpanjang di Sumatra." },
            { name: "Sumatera Selatan", capital: "Palembang", region: "Sumatra", lat: -2.976, lng: 104.775, area: "86.771 km²", cities: "Palembang, Lubuklinggau, Prabumulih, Pagar Alam", landmark: "Sungai Musi & Gunung Dempo", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=800&q=80", desc: "Dikenal dengan Daerah Aliran Sungai (DAS) Musi yang luas, dataran rendah rawa pasang surut, serta pusat kemaritiman kuno Sriwijaya." },
            { name: "Kepulauan Bangka Belitung", capital: "Pangkalpinang", region: "Sumatra", lat: -2.131, lng: 106.116, area: "16.690 km²", cities: "Pangkalpinang, Tanjung Pandan, Sungailiat", landmark: "Batuan Granit Belitung & Selat Karimata", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=800&q=80", desc: "Terkenal dengan formasi batuan granit purba (Geopark Belitong) dan penghasil timah utama di jalur Sabuk Timah Asia Tenggara." },
            { name: "Bengkulu", capital: "Bengkulu", region: "Sumatra", lat: -3.792, lng: 102.260, area: "20.128 km²", cities: "Bengkulu, Curup, Arga Makmur", landmark: "Habitat Rafflesia arnoldii & Pulau Enggano", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1441974231531-c6227db76b6e?auto=format&fit=crop&w=800&q=80", desc: "Menghadap langsung ke Samudra Hindia dan zona subduksi Lempeng Indo-Australia, kaya akan flora endemik Rafflesia arnoldii." },
            { name: "Lampung", capital: "Bandar Lampung", region: "Sumatra", lat: -5.429, lng: 105.261, area: "33.570 km²", cities: "Bandar Lampung, Metro, Kalianda", landmark: "Gunung Anak Krakatau & Teluk Semangka", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=800&q=80", desc: "Gerbang selatan Pulau Sumatra yang berhadapan dengan Selat Sunda dan kompleks kaldera vulkanik aktif Gunung Anak Krakatau." },

            { name: "DKI Jakarta", capital: "Jakarta", region: "Jawa", lat: -6.208, lng: 106.845, area: "661 km²", cities: "Jakarta Pusat, Selatan, Timur, Barat, Utara, Kep. Seribu", landmark: "Teluk Jakarta & Kepulauan Seribu", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1555899434-94d1368aa7af?auto=format&fit=crop&w=800&q=80", desc: "Megapolitan pesisir di dataran aluvial muara Sungai Ciliwung dan Cisadane dengan gugusan terumbu karang di Kepulauan Seribu." },
            { name: "Banten", capital: "Serang", region: "Jawa", lat: -6.120, lng: 106.150, area: "9.352 km²", cities: "Serang, Tangerang, Tangerang Selatan, Cilegon", landmark: "Taman Nasional Ujung Kulon & Selat Sunda", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=800&q=80", desc: "Ujung barat Pulau Jawa yang menjadi habitat terakhir Badak Jawa bercula satu di Semenanjung Ujung Kulon." },
            { name: "Jawa Barat", capital: "Bandung", region: "Jawa", lat: -6.917, lng: 107.619, area: "37.045 km²", cities: "Bandung, Bekasi, Depok, Bogor, Cirebon, Tasikmalaya", landmark: "Cekungan Bandung, Tangkuban Parahu & Sesar Lembang", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1588668214407-6ea9a6d8c272?auto=format&fit=crop&w=800&q=80", desc: "Didominasi pegunungan vulkanik Priangan, cekungan danau purba Bandung, serta pesisir utara Pantura hingga Samudra Hindia." },
            { name: "Jawa Tengah", capital: "Semarang", region: "Jawa", lat: -6.966, lng: 110.419, area: "34.337 km²", cities: "Semarang, Surakarta, Magelang, Tegal, Pekalongan, Salatiga", landmark: "Dataran Tinggi Dieng, Merapi & Karimunjawa", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1596402184320-417e7178b2cd?auto=format&fit=crop&w=800&q=80", desc: "Memiliki rangkaian gunung api strato seperti Merapi, Slamet, Sindoro-Sumbing, serta kompleks vulkanik Dieng dan kepulauan Karimunjawa." },
            { name: "DI Yogyakarta", capital: "Yogyakarta", region: "Jawa", lat: -7.795, lng: 110.369, area: "3.170 km²", cities: "Yogyakarta, Sleman, Bantul, Gunungkidul, Kulon Progo", landmark: "Gunung Merapi, Karst Gunungsewu & Gumuk Pasir Parangtritis", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1584810359583-96fc3448beaa?auto=format&fit=crop&w=800&q=80", desc: "Laboratorium geografi lengkap dari puncak vulkanik aktif Merapi di utara hingga bentang alam karst Gunungsewu dan gumuk pasir barkhan di selatan." },
            { name: "Jawa Timur", capital: "Surabaya", region: "Jawa", lat: -7.257, lng: 112.752, area: "48.037 km²", cities: "Surabaya, Malang, Batu, Kediri, Banyuwangi, Madiun", landmark: "Kaldera Bromo-Tengger-Semeru & Kawah Ijen", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1588668214407-6ea9a6d8c272?auto=format&fit=crop&w=800&q=80", desc: "Memiliki gunung tertinggi di Pulau Jawa (Semeru 3.676 mdpl), lautan pasir Tengger, Kawah Ijen, serta Kepulauan Madura dan Bawean." },

            { name: "Kalimantan Barat", capital: "Pontianak", region: "Kalimantan", lat: -0.026, lng: 109.342, area: "147.037 km²", cities: "Pontianak, Singkawang, Ketapang, Sintang", landmark: "Garis Khatulistiwa, Sungai Kapuas & Danau Sentarum", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1441974231531-c6227db76b6e?auto=format&fit=crop&w=800&q=80", desc: "Dilintasi garis lintang 0° Khatulistiwa tepat di Kota Pontianak serta dialiri Sungai Kapuas (1.143 km), sungai terpanjang di Indonesia." },
            { name: "Kalimantan Tengah", capital: "Palangka Raya", region: "Kalimantan", lat: -2.213, lng: 113.910, area: "153.443 km²", cities: "Palangka Raya, Sampit, Pangkalan Bun", landmark: "Taman Nasional Tanjung Puting & Sungai Barito", zone: "WIB • Zona Asiatis", img: "https://images.unsplash.com/photo-1511497584788-876760111969?auto=format&fit=crop&w=800&q=80", desc: "Hamparan hutan hujan tropis dataran rendah dan rawa gambut luas yang menjadi habitat utama Orangutan Kalimantan." },
            { name: "Kalimantan Selatan", capital: "Banjarbaru", region: "Kalimantan", lat: -3.442, lng: 114.832, area: "37.135 km²", cities: "Banjarmasin, Banjarbaru, Martapura", landmark: "Pegunungan Meratus & Jaringan Sungai Martapura", zone: "WITA • Zona Asiatis", img: "https://images.unsplash.com/photo-1470071459604-3b5ec3a7fe05?auto=format&fit=crop&w=800&q=80", desc: "Dikenal sebagai Provinsi Seribu Sungai dengan Pegunungan Meratus yang kaya sumber daya batu bara, bijih besi, dan intan." },
            { name: "Kalimantan Timur", capital: "Samarinda", region: "Kalimantan", lat: -0.502, lng: 117.153, area: "126.981 km²", cities: "Samarinda, Balikpapan, Bontang, Nusantara (IKN)", landmark: "Ibu Kota Nusantara (IKN), Sungai Mahakam & Kep. Derawan", zone: "WITA • Zona Asiatis", img: "https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=800&q=80", desc: "Lokasi Ibu Kota Nusantara (IKN) di Sepaku, dialiri Sungai Mahakam, serta memiliki ekosistem karst Sangkulirang dan Kepulauan Derawan." },
            { name: "Kalimantan Utara", capital: "Tanjung Selor", region: "Kalimantan", lat: 2.837, lng: 117.365, area: "70.101 km²", cities: "Tarakan, Tanjung Selor, Nunukan, Malinau", landmark: "Taman Nasional Kayan Mentarang & Delta Kayan", zone: "WITA • Zona Asiatis", img: "https://images.unsplash.com/photo-1469474968028-56623f02e42e?auto=format&fit=crop&w=800&q=80", desc: "Provinsi termuda di Pulau Kalimantan yang berbatasan darat langsung dengan Sabah dan Sarawak (Malaysia)." },

            { name: "Sulawesi Utara", capital: "Manado", region: "Sulawesi", lat: 1.474, lng: 124.842, area: "14.500 km²", cities: "Manado, Bitung, Tomohon, Kotamobagu", landmark: "Taman Nasional Bunaken & Gunung Lokon-Soputan", zone: "WITA • Zona Peralihan", img: "https://images.unsplash.com/photo-1544551763-46a013bb70d5?auto=format&fit=crop&w=800&q=80", desc: "Terletak di ujung lengan utara Sulawesi pada busur vulkanik Sangihe dengan dinding terumbu karang vertikal terkenal di Bunaken." },
            { name: "Gorontalo", capital: "Gorontalo", region: "Sulawesi", lat: 0.543, lng: 123.056, area: "12.025 km²", cities: "Gorontalo, Limboto", landmark: "Danau Limboto & Teluk Tomini", zone: "WITA • Zona Peralihan", img: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=800&q=80", desc: "Berada di leher utara Pulau Sulawesi yang mengapit Laut Sulawesi di utara dan perairan tenang Teluk Tomini di selatan." },
            { name: "Sulawesi Tengah", capital: "Palu", region: "Sulawesi", lat: -0.891, lng: 119.870, area: "61.605 km²", cities: "Palu, Luwuk, Poso, Tolitoli", landmark: "Sesar Palu-Koro, Danau Poso & Kepulauan Togean", zone: "WITA • Zona Peralihan", img: "https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=800&q=80", desc: "Jantung Pulau Sulawesi yang dilintasi Sesar aktif Palu-Koro dan memiliki danau tektonik dalam (Danau Poso) serta Kepulauan Togean." },
            { name: "Sulawesi Barat", capital: "Mamuju", region: "Sulawesi", lat: -2.674, lng: 118.888, area: "16.594 km²", cities: "Mamuju, Majene, Polewali", landmark: "Selat Makassar & Pegunungan Quarles", zone: "WITA • Zona Peralihan", img: "https://images.unsplash.com/photo-1470071459604-3b5ec3a7fe05?auto=format&fit=crop&w=800&q=80", desc: "Berhadapan langsung dengan Selat Makassar (jalur Alur Laut Kepulauan Indonesia II) dan berada tepat di timur Garis Wallace." },
            { name: "Sulawesi Selatan", capital: "Makassar", region: "Sulawesi", lat: -5.147, lng: 119.432, area: "45.330 km²", cities: "Makassar, Parepare, Palopo, Maros", landmark: "Karst Maros-Pangkep & Pegunungan Latimojong", zone: "WITA • Zona Peralihan", img: "https://images.unsplash.com/photo-1518548419970-58e3b4079ab2?auto=format&fit=crop&w=800&q=80", desc: "Memiliki menara karst terbesar kedua di dunia (Rammang-Rammang Maros-Pangkep) serta puncak tertinggi Sulawesi di Gunung Rantemario." },
            { name: "Sulawesi Tenggara", capital: "Kendari", region: "Sulawesi", lat: -3.998, lng: 122.512, area: "36.159 km²", cities: "Kendari, Baubau, Kolaka", landmark: "Taman Nasional Wakatobi & Pulau Buton", zone: "WITA • Zona Peralihan", img: "https://images.unsplash.com/photo-1516690561799-46d8f74f9abf?auto=format&fit=crop&w=800&q=80", desc: "Kaya akan cadangan nikel laterit dan aspal alam Buton, serta gugusan atol terumbu karang kelas dunia di Wakatobi." },

            { name: "Bali", capital: "Denpasar", region: "Bali & Nusa Tenggara", lat: -8.650, lng: 115.216, area: "5.590 km²", cities: "Denpasar, Singaraja, Ubud, Kuta", landmark: "Gunung Agung, Kaldera Batur & Selat Bali", zone: "WITA • Zona Peralihan", img: "https://images.unsplash.com/photo-1537996194471-e657df975ab4?auto=format&fit=crop&w=800&q=80", desc: "Terletak tepat di sisi barat Garis Wallace dengan kaldera vulkanik megah Gunung Batur dan sistem irigasi terasering Subak warisan UNESCO." },
            { name: "Nusa Tenggara Barat", capital: "Mataram", region: "Bali & Nusa Tenggara", lat: -8.583, lng: 116.116, area: "19.675 km²", cities: "Mataram, Bima, Sumbawa Besar", landmark: "Gunung Rinjani & Kaldera Tambora", zone: "WITA • Zona Peralihan", img: "https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=800&q=80", desc: "Terdiri dari Pulau Lombok dan Sumbawa yang dipisahkan Selat Alas, rumah bagi Gunung Rinjani (3.726 mdpl) dan Gunung Tambora." },
            { name: "Nusa Tenggara Timur", capital: "Kupang", region: "Bali & Nusa Tenggara", lat: -10.177, lng: 123.607, area: "46.446 km²", cities: "Kupang, Labuan Bajo, Maumere, Ende", landmark: "Taman Nasional Komodo, Danau Kelimutu & Pulau Rote", zone: "WITA • Zona Peralihan", img: "https://images.unsplash.com/photo-1518548419970-58e3b4079ab2?auto=format&fit=crop&w=800&q=80", desc: "Kepulauan beriklim sabana tropis dengan satwa purba Komodo, danau tiga warna Kelimutu, serta Pulau Rote sebagai titik paling selatan Indonesia." },

            { name: "Maluku", capital: "Ambon", region: "Maluku", lat: -3.695, lng: 128.181, area: "46.158 km²", cities: "Ambon, Tual, Masohi", landmark: "Laut Banda, Kepulauan Banda & Gunung Binaiya", zone: "WIT • Zona Peralihan", img: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=800&q=80", desc: "Provinsi seribu pulau di sekitar Laut Banda yang memiliki palung laut terdalam di Indonesia (Palung Weber sedalam 7.440 meter)." },
            { name: "Maluku Utara", capital: "Sofifi", region: "Maluku", lat: 0.737, lng: 127.558, area: "32.998 km²", cities: "Ternate, Tidore, Sofifi, Tobelo", landmark: "Gunung Gamalama, Pulau Halmahera & Morotai", zone: "WIT • Zona Peralihan", img: "https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=800&q=80", desc: "Terbentuk dari pertemuan kompleks tiga lempeng tektonik (Eurasia, Pasifik, Filipina) dengan pulau-pulau gunung api Ternate dan Tidore." },

            { name: "Papua", capital: "Jayapura", region: "Papua", lat: -2.533, lng: 140.716, area: "82.680 km²", cities: "Jayapura, Biak, Serui", landmark: "Danau Sentani, Teluk Cenderawasih & Sungai Mamberamo", zone: "WIT • Zona Australis", img: "https://images.unsplash.com/photo-1516690561799-46d8f74f9abf?auto=format&fit=crop&w=800&q=80", desc: "Berada di pesisir utara Tanah Papua yang berbatasan langsung dengan Papua Nugini dan Samudra Pasifik." },
            { name: "Papua Barat", capital: "Manokwari", region: "Papua", lat: -0.861, lng: 134.062, area: "60.275 km²", cities: "Manokwari, Fakfak, Bintuni", landmark: "Pegunungan Arfak & Teluk Bintuni", zone: "WIT • Zona Australis", img: "https://images.unsplash.com/photo-1441974231531-c6227db76b6e?auto=format&fit=crop&w=800&q=80", desc: "Terletak di kawasan Kepala Burung Papua dengan hamparan hutan mangrove terluas di dunia di Teluk Bintuni." },
            { name: "Papua Barat Daya", capital: "Sorong", region: "Papua", lat: -0.876, lng: 131.255, area: "39.122 km²", cities: "Sorong, Waisai, Teminabuan", landmark: "Kepulauan Raja Ampat & Selat Dampier", zone: "WIT • Zona Australis", img: "https://images.unsplash.com/photo-1516690561799-46d8f74f9abf?auto=format&fit=crop&w=800&q=80", desc: "Provinsi ke-38 Indonesia yang menjadi gerbang utama menuju geopark maritim dunia Kepulauan Raja Ampat." },
            { name: "Papua Tengah", capital: "Nabire", region: "Papua", lat: -3.366, lng: 135.496, area: "61.072 km²", cities: "Nabire, Timika, Paniai", landmark: "Puncak Jaya (4.884 mdpl) & Danau Paniai", zone: "WIT • Zona Australis", img: "https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=800&q=80", desc: "Memiliki titik tertinggi di Indonesia sekaligus satu-satunya gletser tropis di Nusantara pada Puncak Jaya (Pegunungan Sudirman)." },
            { name: "Papua Pegunungan", capital: "Wamena", region: "Papua", lat: -4.098, lng: 138.944, area: "51.213 km²", cities: "Wamena, Jayawijaya, Yahukimo", landmark: "Lembah Baliem & Pegunungan Jayawijaya", zone: "WIT • Zona Australis", img: "https://images.unsplash.com/photo-1469474968028-56623f02e42e?auto=format&fit=crop&w=800&q=80", desc: "Satu-satunya provinsi tanpa garis pantai (landlocked) di Indonesia yang berada di dataran tinggi sejuk Lembah Baliem." },
            { name: "Papua Selatan", capital: "Merauke", region: "Papua", lat: -8.493, lng: 140.401, area: "117.849 km²", cities: "Merauke, Agats, Tanah Merah", landmark: "Taman Nasional Wasur & Sungai Digul", zone: "WIT • Zona Australis", img: "https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=800&q=80", desc: "Wilayah paling timur Indonesia dengan ekosistem sabana rawa Wasur (Serengeti Papua) dan muara Sungai Digul." }
        ];

        // =========================================================================
        // 2. DATA SCANNER PENGINDERAAN JAUH (REMOTE SENSING TARGETS)
        // =========================================================================
        const scannerTargets = {
            ijen: {
                title: "Kawah Ijen & Kaldera Banyuwangi",
                coord: "8°03'29\" LS, 114°14'31\" BT",
                img: "https://images.unsplash.com/photo-1588668214407-6ea9a6d8c272?auto=format&fit=crop&w=1200&q=85",
                ndviVal: "0.68 (Hutan Pegunungan)", ndviPct: 68,
                tempVal: "34.2°C (Anomali Solfatara)", tempPct: 62,
                cloudVal: "14% (Langit Cerah)", cloudPct: 14,
                desc: "Kaldera Ijen memperlihatkan danau kawah asam berwarna hijau toska (pH < 0,5) dengan endapan belerang aktif di dinding kawah dan sabuk hutan pegunungan di lereng luar."
            },
            kalimantan: {
                title: "Hutan Hujan Tropis Kalimantan (DAS Mahakam)",
                coord: "0°30'12\" LS, 116°42'18\" BT",
                img: "https://images.unsplash.com/photo-1441974231531-c6227db76b6e?auto=format&fit=crop&w=1200&q=85",
                ndviVal: "0.89 (Tajuk Hutan Primer Sangat Lebat)", ndviPct: 89,
                tempVal: "26.4°C (Sejuk Kanopi Hutan)", tempPct: 35,
                cloudVal: "28% (Awan Konvektif Tipis)", cloudPct: 28,
                desc: "Citra satelit menunjukkan kerapatan kanopi hutan hujan Dipterocarpaceae yang tinggi dengan pola aliran sungai meander di dataran aluvial Kalimantan."
            },
            jakarta: {
                title: "Teluk Jakarta & Urbanisasi Jabodetabek",
                coord: "6°10'30\" LS, 106°49'38\" BT",
                img: "https://images.unsplash.com/photo-1555899434-94d1368aa7af?auto=format&fit=crop&w=1200&q=85",
                ndviVal: "0.21 (Dominasi Lahan Terbangun)", ndviPct: 21,
                tempVal: "36.8°C (Urban Heat Island)", tempPct: 78,
                cloudVal: "19% (Haze Perkotaan)", cloudPct: 19,
                desc: "Analisis multispektral memperlihatkan fenomena Pulau Bahang Perkotaan (Urban Heat Island), sedimentasi muara sungai di Teluk Jakarta, serta pulau-pulau reklamasi dan Kepulauan Seribu."
            },
            rajaampat: {
                title: "Terumbu Karang & Karst Kepulauan Raja Ampat",
                coord: "0°14'00\" LS, 130°31'00\" BT",
                img: "https://images.unsplash.com/photo-1516690561799-46d8f74f9abf?auto=format&fit=crop&w=1200&q=85",
                ndviVal: "0.74 (Vegetasi Karst Pulau)", ndviPct: 74,
                tempVal: "28.9°C (Suhu Permukaan Laut Tropis)", tempPct: 45,
                cloudVal: "9% (Sangat Cerah)", cloudPct: 9,
                desc: "Saluran batimetri biru-hijau menembus perairan jernih hingga kedalaman 30 meter, memetakan laguna atol, paparan terumbu karang, dan bukit-bukit karst kerucut (conical karst)."
            },
            merapi: {
                title: "Kubah Lava Gunung Merapi (DIY - Jawa Tengah)",
                coord: "7°32'26\" LS, 110°26'48\" BT",
                img: "https://images.unsplash.com/photo-1596402184320-417e7178b2cd?auto=format&fit=crop&w=1200&q=85",
                ndviVal: "0.42 (Alur Guguran Piroklastik)", ndviPct: 42,
                tempVal: "48.5°C (Titik Panas Kubah Lava)", tempPct: 88,
                cloudVal: "22% (Uap Solfatara Puncak)", cloudPct: 22,
                desc: "Sensor Thermal Infrared mendeteksi anomali panas pada kubah lava puncak dan alur endapan awan panas guguran di sektor barat daya (Kali Bebeng & Krasak)."
            },
            toba: {
                title: "Kaldera Supervolcano Danau Toba, Sumatra Utara",
                coord: "2°41'00\" LS, 98°51'00\" BT",
                img: "https://images.unsplash.com/photo-1555400038-63f5ba517a47?auto=format&fit=crop&w=1200&q=85",
                ndviVal: "0.64 (Perbukitan Toba & Samosir)", ndviPct: 64,
                tempVal: "23.8°C (Iklim Dataran Tinggi)", tempPct: 30,
                cloudVal: "18% (Kabut Pagi Kaldera)", cloudPct: 18,
                desc: "Citra panoramik orbit memperlihatkan dinding tebing kaldera curam hasil letusan 74.000 tahun lalu dengan kubah kebangkitan (resurgent dome) Pulau Samosir di tengah danau."
            }
        };

        // =========================================================================
        // 3. MASTER DAFTAR ISI ENSIKLOPEDIA ATLAS NUSANTARA (25 KATEGORI, 470+ TOPIK)
        // =========================================================================
        const encyclopediaCategories = [
            {
                title: "1. Geografi Dasar Indonesia", color: "emerald", icon: "ph-globe-hemisphere-east",
                topics: ["Geografi Indonesia", "Letak astronomis Indonesia", "Letak geografis Indonesia", "Letak geologis Indonesia", "Posisi strategis Indonesia", "Batas wilayah Indonesia", "Luas wilayah daratan dan perairan Indonesia", "Karakteristik wilayah Indonesia", "Pembagian wilayah Indonesia", "Bentuk muka bumi Indonesia", "Relief daratan Indonesia", "Relief dasar laut Indonesia", "Dataran tinggi", "Dataran rendah", "Pegunungan", "Perbukitan", "Lembah dan ngarai", "Cekungan", "Gunung api", "Gunung nonvulkanik", "Pulau-pulau Indonesia", "Pulau terluar Indonesia", "Pulau terbesar Indonesia", "Selat Indonesia", "Teluk Indonesia", "Tanjung Indonesia", "Semenanjung", "Laut Indonesia", "Samudra di sekitar Indonesia", "Zona maritim Indonesia", "Laut teritorial", "Zona Ekonomi Eksklusif (ZEE)", "Landas kontinen", "Garis Wallace", "Garis Weber", "Garis Lydekker", "Persebaran bentang alam Indonesia"]
            },
            {
                title: "2. Pemetaan & Kartografi", color: "sky", icon: "ph-map-trifold",
                topics: ["Pemetaan wilayah Indonesia", "Kartografi", "Jenis-jenis peta", "Peta umum", "Peta tematik", "Peta topografi", "Peta administrasi", "Peta geologi", "Peta geomorfologi", "Peta hidrologi", "Peta iklim", "Peta curah hujan", "Peta persebaran flora dan fauna", "Peta kepadatan penduduk", "Peta penggunaan lahan", "Peta tutupan lahan", "Peta rawan bencana", "Peta sumber daya alam", "Peta pariwisata", "Peta transportasi", "Proyeksi peta", "Skala peta", "Simbol dan legenda peta", "Koordinat geografis", "Sistem koordinat", "Garis lintang dan garis bujur"]
            },
            {
                title: "3. Penginderaan Jauh & SIG", color: "indigo", icon: "ph-satellite",
                topics: ["Sistem Informasi Geografis (SIG)", "Penginderaan jauh", "Sejarah penginderaan jauh", "Prinsip kerja penginderaan jauh", "Sensor aktif dan pasif", "Citra satelit", "Foto udara", "Interpretasi citra", "Unsur interpretasi citra", "Resolusi spasial", "Resolusi spektral", "Resolusi temporal", "Resolusi radiometrik", "Satelit pengamatan Bumi", "Teknologi GPS dan GNSS", "Analisis spasial", "Analisis perubahan penggunaan lahan", "Pemantauan hutan melalui satelit", "Pemantauan wilayah pesisir", "Pemantauan bencana melalui satelit", "Pemantauan kebakaran hutan", "Pemantauan perubahan garis pantai"]
            },
            {
                title: "4. Geologi Indonesia", color: "amber", icon: "ph-mountains",
                topics: ["Geologi Indonesia", "Sejarah pembentukan kepulauan Indonesia", "Struktur geologi Indonesia", "Lempeng tektonik", "Pergerakan lempeng", "Zona subduksi", "Sesar aktif", "Jalur tektonik Indonesia", "Cincin Api Pasifik", "Batuan beku", "Batuan sedimen", "Batuan metamorf", "Siklus batuan", "Mineral dan batuan Indonesia", "Potensi bahan tambang"]
            },
            {
                title: "5. Vulkanologi & Seismologi", color: "rose", icon: "ph-fire",
                topics: ["Vulkanologi Indonesia", "Persebaran gunung api", "Gunung api aktif", "Gunung api tidak aktif", "Tipe gunung api", "Struktur gunung api", "Aktivitas vulkanik", "Sejarah letusan gunung api", "Material vulkanik", "Kaldera dan kawah", "Potensi panas bumi", "Seismologi Indonesia", "Gempa bumi tektonik", "Gempa bumi vulkanik", "Aktivitas sesar", "Sejarah gempa bumi Indonesia"]
            },
            {
                title: "6. Iklim & Meteorologi", color: "cyan", icon: "ph-cloud-sun",
                topics: ["Iklim Indonesia", "Iklim tropis", "Iklim muson", "Angin muson barat", "Angin muson timur", "Pola musim Indonesia", "Curah hujan", "Suhu udara", "Kelembapan udara", "Tekanan udara", "Kecepatan dan arah angin", "Pola pergerakan awan", "El Niño", "La Niña", "Indian Ocean Dipole (IOD)", "Perubahan iklim", "Pemanasan global", "Cuaca ekstrem", "Kekeringan meteorologis", "Siklon tropis", "Meteorologi Indonesia"]
            },
            {
                title: "7. Hidrologi & Oseanografi", color: "blue", icon: "ph-waves",
                topics: ["Hidrologi Indonesia", "Siklus hidrologi", "Sungai Indonesia", "Sungai terpanjang Indonesia", "Daerah Aliran Sungai (DAS)", "Danau alami", "Danau vulkanik", "Danau tektonik", "Danau buatan", "Waduk dan bendungan", "Rawa", "Rawa gambut", "Air tanah", "Mata air", "Air terjun", "Air permukaan", "Kualitas air", "Daerah resapan air", "Oseanografi Indonesia", "Arus laut", "Gelombang laut", "Pasang surut", "Suhu permukaan laut", "Salinitas laut", "Kedalaman laut", "Palung laut", "Punggung laut", "Paparan benua", "Ekosistem pesisir", "Ekosistem mangrove", "Ekosistem terumbu karang", "Ekosistem padang lamun"]
            },
            {
                title: "8. Flora, Fauna & Biogeografi", color: "emerald", icon: "ph-tree",
                topics: ["Flora Indonesia", "Persebaran flora Indonesia", "Flora Asiatis", "Flora Peralihan", "Flora Australis", "Flora endemik", "Tumbuhan langka", "Hutan hujan tropis", "Hutan musim", "Hutan mangrove", "Hutan rawa gambut", "Hutan pegunungan", "Hutan dataran rendah", "Savana", "Stepa dan padang rumput", "Fauna Indonesia", "Persebaran fauna Indonesia", "Fauna Asiatis", "Fauna Peralihan", "Fauna Australis", "Hewan endemik Indonesia", "Mamalia Indonesia", "Reptil Indonesia", "Amfibi Indonesia", "Burung Indonesia", "Ikan air tawar", "Ikan laut", "Serangga Indonesia", "Satwa dilindungi", "Satwa terancam punah", "Keanekaragaman hayati", "Ekosistem Indonesia", "Biogeografi Indonesia"]
            },
            {
                title: "9. Sumber Daya Alam & Energi", color: "amber", icon: "ph-lightning",
                topics: ["Sumber daya alam Indonesia", "Sumber daya alam terbarukan", "Sumber daya alam tidak terbarukan", "Potensi pertambangan", "Minyak bumi", "Gas alam", "Batu bara", "Nikel", "Timah", "Bauksit", "Emas", "Tembaga", "Besi", "Mangan", "Pasir besi", "Aspal alam", "Batu kapur", "Potensi kehutanan", "Hasil hutan kayu", "Hasil hutan bukan kayu", "Potensi pertanian", "Potensi perkebunan", "Potensi peternakan", "Potensi perikanan", "Potensi kelautan", "Energi surya", "Energi angin", "Energi air", "Energi panas bumi", "Energi biomassa", "Energi laut", "Energi terbarukan Indonesia"]
            },
            {
                title: "10. Kependudukan & Administrasi", color: "purple", icon: "ph-users-three",
                topics: ["Kependudukan Indonesia", "Jumlah penduduk", "Persebaran penduduk", "Kepadatan penduduk", "Pertumbuhan penduduk", "Struktur umur penduduk", "Angka kelahiran", "Angka kematian", "Migrasi penduduk", "Urbanisasi", "Transmigrasi", "Bonus demografi", "Indeks Pembangunan Manusia (IPM)", "Kualitas penduduk", "Persebaran permukiman", "Pola permukiman desa", "Pola permukiman kota", "Wilayah perkotaan", "Wilayah pedesaan", "Wilayah administratif Indonesia", "Provinsi Indonesia", "Kabupaten dan kota", "Kecamatan", "Desa dan kelurahan", "Ibu kota provinsi", "Sejarah pembentukan provinsi", "Karakteristik geografis setiap provinsi", "Luas wilayah setiap provinsi", "Jumlah penduduk setiap provinsi", "Kondisi geologi setiap provinsi", "Kondisi iklim setiap provinsi", "Sungai utama setiap provinsi", "Gunung utama setiap provinsi", "Danau setiap provinsi", "Flora khas setiap provinsi", "Fauna khas setiap provinsi", "Potensi sumber daya alam setiap provinsi", "Potensi ekonomi setiap provinsi", "Permasalahan lingkungan setiap provinsi"]
            },
            {
                title: "11. Sejarah & Budaya Nusantara", color: "orange", icon: "ph-bank",
                topics: ["Sejarah Indonesia", "Zaman prasejarah Indonesia", "Manusia purba Indonesia", "Situs arkeologi", "Kerajaan Hindu-Buddha", "Kerajaan Islam", "Masa kolonialisme", "Perlawanan daerah terhadap penjajahan", "Pergerakan nasional", "Sumpah Pemuda", "Proklamasi kemerdekaan", "Masa Orde Lama", "Masa Orde Baru", "Era Reformasi", "Sejarah pembentukan NKRI", "Sejarah perkembangan wilayah Indonesia", "Sejarah peta Indonesia", "Budaya Nusantara", "Suku bangsa Indonesia", "Bahasa daerah", "Rumah adat", "Pakaian adat", "Tarian tradisional", "Alat musik tradisional", "Lagu daerah", "Senjata tradisional", "Makanan khas daerah", "Upacara adat", "Tradisi masyarakat", "Kerajinan daerah", "Batik Nusantara", "Tenun tradisional", "Seni rupa tradisional", "Seni pertunjukan", "Cerita rakyat", "Legenda daerah", "Kearifan lokal", "Warisan budaya Indonesia", "Cagar budaya", "Agama dan kepercayaan di Indonesia"]
            },
            {
                title: "12. Ekonomi, Lingkungan & Kebencanaan", color: "rose", icon: "ph-shield-warning",
                topics: ["Ekonomi Indonesia", "Pertumbuhan ekonomi", "Pembangunan ekonomi", "Pertanian", "Perkebunan", "Perikanan", "Peternakan", "Kehutanan", "Pertambangan", "Industri manufaktur", "Industri kreatif", "Perdagangan", "Ekonomi maritim", "Ekonomi digital", "Pariwisata", "Infrastruktur", "Transportasi darat", "Transportasi laut", "Transportasi udara", "Jaringan jalan", "Jaringan kereta api", "Pelabuhan", "Bandar udara", "Kawasan industri", "Kawasan Ekonomi Khusus", "Pusat pertumbuhan ekonomi", "Ketimpangan pembangunan wilayah", "Lingkungan hidup Indonesia", "Kerusakan lingkungan", "Deforestasi", "Degradasi lahan", "Kebakaran hutan dan lahan", "Pencemaran udara", "Pencemaran air", "Pencemaran tanah", "Sampah plastik", "Kerusakan terumbu karang", "Kerusakan mangrove", "Abrasi pantai", "Perubahan iklim dan dampaknya", "Konservasi lingkungan", "Rehabilitasi hutan", "Reboisasi", "Reklamasi lahan", "Taman nasional", "Cagar alam", "Suaka margasatwa", "Kawasan konservasi laut", "Kebencanaan Indonesia", "Mitigasi bencana", "Manajemen risiko bencana", "Peta rawan bencana", "Gempa bumi", "Tsunami", "Letusan gunung api", "Tanah longsor", "Banjir", "Banjir bandang", "Kekeringan", "Kebakaran hutan", "Likuifaksi", "Sistem peringatan dini", "Sejarah bencana Indonesia"]
            },
            {
                title: "13. Pariwisata, Kemaritiman & Astronomi", color: "teal", icon: "ph-compass",
                topics: ["Pariwisata Indonesia", "Wisata alam", "Wisata bahari", "Wisata pegunungan", "Wisata pantai", "Wisata danau", "Wisata hutan", "Wisata geologi", "Geopark Indonesia", "Desa wisata", "Destinasi unggulan setiap provinsi", "Situs warisan dunia UNESCO di Indonesia", "Kemaritiman Indonesia", "Negara kepulauan", "Wawasan Nusantara", "Poros maritim dunia", "Alur Laut Kepulauan Indonesia (ALKI)", "Batas maritim Indonesia", "Jalur pelayaran", "Potensi perikanan laut", "Industri perkapalan", "Pelabuhan strategis", "Keamanan maritim", "Ekonomi biru", "Astronomi Indonesia", "Zona waktu Indonesia", "Rotasi Bumi", "Revolusi Bumi", "Gerhana Matahari", "Gerhana Bulan", "Pergerakan semu Matahari", "Observatorium di Indonesia"]
            },
            {
                title: "14. Teknologi Satelit, Statistik & Lab Digital", color: "slate", icon: "ph-cpu",
                topics: ["Teknologi dan inovasi Indonesia", "Teknologi satelit Indonesia", "Satelit penginderaan jauh", "Sistem navigasi", "Teknologi pemetaan digital", "Riset kebumian Indonesia", "Lembaga penelitian geografi dan geologi", "Data dan statistik Indonesia", "Statistik wilayah", "Statistik kependudukan", "Statistik iklim", "Statistik curah hujan", "Statistik sumber daya alam", "Statistik pertanian", "Statistik pertambangan", "Statistik kehutanan", "Statistik pariwisata", "Statistik kebencanaan", "Statistik lingkungan", "Statistik ekonomi", "Atlas digital Indonesia", "Ensiklopedia pulau Indonesia", "Ensiklopedia gunung Indonesia", "Ensiklopedia sungai Indonesia", "Ensiklopedia danau Indonesia", "Ensiklopedia pantai Indonesia", "Ensiklopedia flora Indonesia", "Ensiklopedia fauna Indonesia", "Ensiklopedia suku bangsa Indonesia", "Ensiklopedia budaya daerah", "Galeri foto bentang alam Indonesia", "Galeri citra satelit Indonesia", "Galeri peta Indonesia", "Galeri dokumentasi sejarah", "Galeri flora dan fauna", "Galeri geologi dan batuan", "Galeri fenomena alam", "Dokumentasi perubahan lingkungan", "Dokumentasi perubahan wilayah", "Laboratorium geografi digital", "Kuis geografi Indonesia", "Latihan interpretasi citra", "Latihan membaca peta", "Simulasi fenomena geografi", "Pembelajaran SIG", "Pembelajaran kartografi", "Pembelajaran geologi dasar", "Pembelajaran klimatologi", "Pembelajaran hidrologi", "Glosarium istilah geografi", "Kamus istilah geologi", "Kamus istilah lingkungan", "Referensi ilmiah Indonesia", "Jurnal penelitian Indonesia", "Publikasi ilmiah kebumian", "Peta historis Indonesia", "Kronologi perkembangan wilayah Indonesia", "Direktori lembaga geospasial Indonesia", "Direktori taman nasional Indonesia", "Direktori museum dan situs sejarah Indonesia"]
            }
        ];

        // =========================================================================
        // 4. DATA KUIS GEOGRAFI & PENGINDERAAN JAUH
        // =========================================================================
        const quizQuestions = [
            {
                q: "Garis imajiner biogeografi yang memisahkan wilayah fauna Asiatis (Paparan Sunda) dengan wilayah fauna Peralihan (Wallacea) melintasi selat mana?",
                options: ["Selat Sunda dan Selat Malaka", "Selat Makassar dan Selat Lombok", "Selat Karimata dan Selat Banda", "Selat Dampier dan Laut Arafura"],
                answer: 1,
                explain: "Garis Wallace membentang melalui Selat Makassar (antara Kalimantan dan Sulawesi) lalu ke selatan melewati Selat Lombok (antara Bali dan Lombok)."
            },
            {
                q: "Dalam penginderaan jauh satelit, indeks spektral apa yang paling akurat digunakan untuk mengukur tingkat kerapatan dan kesehatan vegetasi hutan hujan tropis?",
                options: ["NDVI (Normalized Difference Vegetation Index)", "Batimetri Sonar", "Barometer Tekanan Udara", "Seismograf Tektonik"],
                answer: 0,
                explain: "NDVI memanfaatkan pantulan saluran Inframerah Dekat (NIR) dan Merah (Red) untuk membedakan vegetasi hijau yang sehat dari lahan terbuka atau air."
            },
            {
                q: "Manakah provinsi di Indonesia yang merupakan satu-satunya provinsi tanpa garis pantai (landlocked) dan terletak di dataran tinggi Lembah Baliem?",
                options: ["Papua Tengah", "Papua Pegunungan", "Kalimantan Tengah", "Sulawesi Tengah"],
                answer: 1,
                explain: "Papua Pegunungan (beribu kota di Wamena) adalah satu-satunya provinsi di Indonesia yang wilayahnya dikelilingi daratan tanpa akses langsung ke laut."
            },
            {
                q: "Pada bulan Desember hingga Februari, Indonesia umumnya mengalami puncak musim hujan yang dipengaruhi oleh pergerakan angin apa?",
                options: ["Angin Muson Timur dari Australia", "Angin Muson Barat dari Asia menuju Australia", "Angin Fohn dari Pegunungan Jayawijaya", "Angin Pasat Tenggara kering"],
                answer: 1,
                explain: "Angin Muson Barat bertiup dari Benua Asia (tekanan tinggi) ke Benua Australia (tekanan rendah) melewati perairan luas sehingga membawa banyak uap air."
            },
            {
                q: "Letusan supervolcano sekitar 74.000 tahun lalu di Sumatra Utara membentuk kaldera raksasa yang kini menjadi danau vulkanik terbesar di dunia, yaitu...",
                options: ["Danau Poso", "Danau Singkarak", "Danau Toba", "Danau Sentani"],
                answer: 2,
                explain: "Danau Toba memiliki panjang sekitar 100 km dan lebar 30 km dengan Pulau Samosir di tengahnya, terbentuk akibat erupsi supervolcano Toba."
            }
        ];

        // =========================================================================
        // 5. INISIALISASI PETA SATELIT LEAFLET & OVERLAYS
        // =========================================================================
        let map, baseLayers, overlayGroup, activeRegionFilter = 'Semua';
        let currentSelectedLocation = provincesData[34]; // Default: Papua Barat Daya (Raja Ampat)

        function initMap() {
            // Inisialisasi Peta di tengah Nusantara
            map = L.map('indonesia-map', {
                center: [-2.2, 118.0],
                zoom: 5,
                minZoom: 4,
                maxZoom: 18,
                zoomControl: true
            });

            // Layer Satelit Realistis (Esri World Imagery)
            const esriSatellite = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', {
                attribution: 'Citra Satelit: Esri World Imagery • Atlas Nusantara by: Azril'
            });

            // Layer Label Batas & Nama Kota di atas Satelit
            const esriLabels = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/Reference/World_Boundaries_and_Places/MapServer/tile/{z}/{y}/{x}', {
                attribution: ''
            });

            const satelliteWithLabels = L.layerGroup([esriSatellite, esriLabels]).addTo(map);

            // Layer Topografi
            const esriTopo = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Topo_Map/MapServer/tile/{z}/{y}/{x}', {
                attribution: 'Topografi: Esri • Atlas Nusantara by: Azril'
            });

            // Layer Jalan / Administrasi
            const osmStreet = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                attribution: 'Peta Administrasi: OpenStreetMap • by: Azril'
            });

            baseLayers = {
                satellite: satelliteWithLabels,
                topo: esriTopo,
                street: osmStreet
            };

            overlayGroup = L.layerGroup().addTo(map);

            // Tambahkan Pin Interaktif untuk seluruh 38 Provinsi
            provincesData.forEach(prov => {
                const customIcon = L.divIcon({
                    className: 'custom-pin',
                    html: `<div style="background: linear-gradient(135deg, #059669, #0284c7); width: 14px; height: 14px; border-radius: 9999px; border: 2.5px solid white; box-shadow: 0 0 10px rgba(0,0,0,0.6); cursor: pointer;"></div>`,
                    iconSize: [14, 14],
                    iconAnchor: [7, 7]
                });

                const marker = L.marker([prov.lat, prov.lng], { icon: customIcon }).addTo(map);
                marker.bindTooltip(`<strong>${prov.name}</strong><br><span style="font-size:11px">Ibu Kota: ${prov.capital}</span>`, { direction: 'top' });
                
                marker.on('click', () => {
                    updateInspector(prov);
                    map.flyTo([prov.lat, prov.lng], 8, { duration: 1.2 });
                });
            });

            // Gambar Garis Biogeografi & Cincin Api Pasifik
            drawMapOverlays();
        }

        function setBaseMap(mode) {
            Object.values(baseLayers).forEach(layer => map.removeLayer(layer));
            baseLayers[mode].addTo(map);

            document.querySelectorAll('.map-mode-btn').forEach(btn => {
                btn.className = "map-mode-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200";
            });
            document.getElementById(`btn-map-${mode}`).className = "map-mode-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-sky-600 text-white shadow-sm";
        }

        function drawMapOverlays() {
            overlayGroup.clearLayers();
            const showBiogeo = document.getElementById('toggle-biogeo').checked;
            const showRing = document.getElementById('toggle-ringoffire').checked;

            if (showBiogeo) {
                // Garis Wallace
                const wallaceCoords = [[4.5, 120.5], [1.0, 119.0], [-5.5, 117.5], [-8.5, 115.7], [-10.5, 115.5]];
                L.polyline(wallaceCoords, { color: '#f59e0b', weight: 3, dashArray: '8, 6' })
                    .bindTooltip("<strong>Garis Wallace</strong><br>Batas Fauna Asiatis & Peralihan")
                    .addTo(overlayGroup);

                // Garis Weber
                const weberCoords = [[2.5, 127.0], [-2.0, 126.5], [-6.5, 125.0], [-10.5, 123.5]];
                L.polyline(weberCoords, { color: '#10b981', weight: 2.5, dashArray: '5, 5' })
                    .bindTooltip("<strong>Garis Weber</strong><br>Garis Keseimbangan Fauna")
                    .addTo(overlayGroup);

                // Garis Lydekker
                const lydekkerCoords = [[1.5, 129.5], [-2.5, 130.5], [-6.5, 132.0], [-10.0, 131.0]];
                L.polyline(lydekkerCoords, { color: '#9333ea', weight: 3, dashArray: '8, 6' })
                    .bindTooltip("<strong>Garis Lydekker</strong><br>Batas Barat Fauna Australis (Paparan Sahul)")
                    .addTo(overlayGroup);
            }

            if (showRing) {
                // Jalur Cincin Api Pasifik / Subduksi Sunda-Banda-Halmahera
                const ringCoords = [
                    [5.8, 94.0], [1.0, 97.5], [-4.5, 101.0], [-7.2, 105.5], [-8.8, 110.5],
                    [-9.5, 116.0], [-9.2, 122.0], [-7.5, 128.5], [-4.5, 130.5], [0.5, 127.5], [3.5, 125.5]
                ];
                L.polyline(ringCoords, { color: '#e11d48', weight: 3.5, opacity: 0.85 })
                    .bindTooltip("<strong>Jalur Cincin Api Pasifik (Ring of Fire)</strong><br>Zona Subduksi Tektonik & Rangkaian Gunung Api Aktif")
                    .addTo(overlayGroup);
            }
        }

        function toggleMapOverlays() {
            drawMapOverlays();
        }

        function flyToLocation(lat, lng, label) {
            switchTab('peta');
            map.flyTo([lat, lng], 9, { duration: 1.4 });
            // Cari provinsi terdekat untuk update panel inspector
            let closest = provincesData[0];
            let minDist = 99999;
            provincesData.forEach(p => {
                const d = Math.hypot(p.lat - lat, p.lng - lng);
                if (d < minDist) {
                    minDist = d;
                    closest = p;
                }
            });
            updateInspector({
                ...closest,
                name: label,
                lat: lat,
                lng: lng
            });
        }

        function updateInspector(loc) {
            currentSelectedLocation = loc;
            document.getElementById('inspector-img').src = loc.img;
            document.getElementById('inspector-title').textContent = loc.name;
            document.getElementById('inspector-coords').textContent = `${Math.abs(loc.lat).toFixed(3)}° ${loc.lat < 0 ? 'LS' : 'LU'}, ${loc.lng.toFixed(3)}° BT • Luas: ${loc.area}`;
            document.getElementById('inspector-desc').textContent = loc.desc;
            document.getElementById('inspector-capital').textContent = loc.capital;
            document.getElementById('inspector-zone').textContent = loc.zone;
            document.getElementById('inspector-landmark').textContent = loc.landmark;
            document.getElementById('inspector-geo').textContent = loc.region;
        }

        function sendCurrentLocationToScanner() {
            switchTab('scanner');
            // Sinkronkan citra wilayah yang sedang dilihat ke layar scanner
            document.getElementById('scanner-image').src = currentSelectedLocation.img;
            document.getElementById('hud-target-coord').textContent = `${Math.abs(currentSelectedLocation.lat).toFixed(3)}° ${currentSelectedLocation.lat < 0 ? 'LS' : 'LU'}, ${currentSelectedLocation.lng.toFixed(3)}° BT (${currentSelectedLocation.name})`;
            document.getElementById('scanner-interpretation').textContent = `Pemindaian satelit aktif pada wilayah ${currentSelectedLocation.name} (${currentSelectedLocation.region}). Bentang alam dominan mencakup ${currentSelectedLocation.landmark}. ${currentSelectedLocation.desc}`;
        }

        // =========================================================================
        // 6. FUNGSI SCANNER PENGINDERAAN JAUH
        // =========================================================================
        function updateScannerTarget(key) {
            const data = scannerTargets[key];
            if (!data) return;
            document.getElementById('scanner-image').src = data.img;
            document.getElementById('hud-target-coord').textContent = `${data.coord} • ${data.title}`;
            document.getElementById('scanner-interpretation').textContent = data.desc;
            
            document.getElementById('val-ndvi').textContent = data.ndviVal;
            document.getElementById('bar-ndvi').style.width = `${data.ndviPct}%`;

            document.getElementById('val-temp').textContent = data.tempVal;
            document.getElementById('bar-temp').style.width = `${data.tempPct}%`;

            document.getElementById('val-cloud').textContent = data.cloudVal;
            document.getElementById('bar-cloud').style.width = `${data.cloudPct}%`;
        }

        function setSpectralBand(band) {
            const img = document.getElementById('scanner-image');
            img.className = `w-full h-full object-cover spectral-${band} transition-all duration-500`;

            const labels = {
                rgb: "BAND 4-3-2 (TRUE COLOR RGB)",
                ndvi: "BAND 8-4-3 (FALSE COLOR VEGETASI / NDVI)",
                thermal: "BAND 10-11 (THERMAL INFRARED / LST)",
                bathymetry: "BAND 1-2-3 (COASTAL AEROSOL & BATIMETRI)"
            };
            document.getElementById('hud-band-name').textContent = labels[band];

            document.querySelectorAll('.band-btn').forEach(b => {
                b.className = "band-btn p-3 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-800 text-left transition";
            });
            document.getElementById(`band-${band}`).className = "band-btn p-3 rounded-xl border-2 border-sky-600 bg-sky-50 text-sky-900 text-left transition shadow-sm";
        }

        // =========================================================================
        // 7. RENDER DIREKTORI 38 PROVINSI & FILTER
        // =========================================================================
        function renderProvinces() {
            const query = (document.getElementById('province-search')?.value || '').toLowerCase();
            const grid = document.getElementById('provinces-grid');
            grid.innerHTML = '';

            const filtered = provincesData.filter(p => {
                const matchRegion = activeRegionFilter === 'Semua' || p.region === activeRegionFilter;
                const matchText = p.name.toLowerCase().includes(query) ||
                                  p.capital.toLowerCase().includes(query) ||
                                  p.cities.toLowerCase().includes(query) ||
                                  p.landmark.toLowerCase().includes(query);
                return matchRegion && matchText;
            });

            filtered.forEach(p => {
                const card = document.createElement('div');
                card.className = "rounded-2xl border border-slate-200 overflow-hidden bg-white shadow-sm hover:shadow-xl transition-all duration-300 flex flex-col justify-between group";
                card.innerHTML = `
                    <div>
                        <div class="relative h-40 overflow-hidden bg-slate-900">
                            <img src="${p.img}" onerror="this.src='https://placehold.co/600x350/059669/ffffff?text=${encodeURIComponent(p.name)}'" 
                                 alt="${p.name}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                            <div class="absolute inset-0 bg-gradient-to-t from-slate-950/85 via-transparent to-transparent"></div>
                            <span class="absolute top-2.5 left-2.5 px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-white/90 text-slate-900 shadow">
                                ${p.region}
                            </span>
                            <div class="absolute bottom-2.5 left-3 right-3 text-white">
                                <h3 class="font-extrabold text-base leading-tight">${p.name}</h3>
                                <p class="text-[11px] text-amber-300 font-semibold">Ibu Kota: ${p.capital}</p>
                            </div>
                        </div>
                        <div class="p-4 space-y-2">
                            <p class="text-xs text-slate-600 line-clamp-2">${p.desc}</p>
                            <div class="text-[11px] text-slate-500 bg-slate-50 p-2 rounded-xl border border-slate-100">
                                <strong>Kota/Kab Utama:</strong> ${p.cities}
                            </div>
                        </div>
                    </div>
                    <div class="px-4 pb-4 flex items-center justify-between gap-2">
                        <span class="text-[11px] font-mono text-slate-400">${p.area}</span>
                        <button onclick="flyToLocation(${p.lat}, ${p.lng}, '${p.name.replace(/'/g, "\\'")}')" 
                                class="px-3 py-1.5 rounded-xl bg-emerald-50 hover:bg-emerald-600 text-emerald-700 hover:text-white text-xs font-bold transition flex items-center gap-1">
                            <i class="ph-bold ph-map-pin"></i> Lihat di Satelit
                        </button>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function setRegionFilter(region) {
            activeRegionFilter = region;
            document.querySelectorAll('.region-filter-btn').forEach(btn => {
                btn.className = "region-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200";
                if (btn.textContent.startsWith(region)) {
                    btn.className = "region-filter-btn active px-3.5 py-1.5 rounded-xl text-xs font-bold bg-amber-600 text-white shadow-sm";
                }
            });
            renderProvinces();
        }

        function filterProvinces() {
            renderProvinces();
        }

        // =========================================================================
        // 8. RENDER MASTER DAFTAR ISI ENSIKLOPEDIA (470+ TOPIK)
        // =========================================================================
        function renderEncyclopedia() {
            const query = (document.getElementById('encyclopedia-search')?.value || '').toLowerCase();
            const container = document.getElementById('encyclopedia-container');
            container.innerHTML = '';

            encyclopediaCategories.forEach(cat => {
                const matchedTopics = cat.topics.filter(t => t.toLowerCase().includes(query) || cat.title.toLowerCase().includes(query));
                if (matchedTopics.length === 0) return;

                const card = document.createElement('div');
                card.className = "rounded-2xl border border-slate-200 bg-slate-50/70 p-4 flex flex-col justify-between space-y-3";
                
                const badgesHTML = matchedTopics.map(topic => `
                    <button onclick="openTopicModal('${topic.replace(/'/g, "\\'")}', '${cat.title.replace(/'/g, "\\'")}')"
                            class="text-left text-xs px-2.5 py-1 rounded-lg bg-white hover:bg-emerald-600 text-slate-700 hover:text-white border border-slate-200 transition shadow-2xs">
                        ${topic}
                    </button>
                `).join('');

                card.innerHTML = `
                    <div class="space-y-3">
                        <div class="flex items-center justify-between border-b border-slate-200 pb-2">
                            <h3 class="font-extrabold text-sm text-slate-900 flex items-center gap-2">
                                <i class="ph-duotone ${cat.icon} text-lg text-emerald-600"></i> ${cat.title}
                            </h3>
                            <span class="text-[11px] font-bold px-2 py-0.5 rounded-full bg-slate-200 text-slate-700">${matchedTopics.length}</span>
                        </div>
                        <div class="flex flex-wrap gap-1.5 max-h-56 overflow-y-auto pr-1">
                            ${badgesHTML}
                        </div>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        function filterEncyclopedia() {
            renderEncyclopedia();
        }

        function openTopicModal(topic, category) {
            document.getElementById('modal-category').textContent = category;
            document.getElementById('modal-title').textContent = topic;
            document.getElementById('modal-body').textContent = `Materi "${topic}" merupakan bagian integral dari kajian ${category} dalam Atlas Nusantara. Dalam konteks wilayah kepulauan Indonesia (6° LU – 11° LS dan 95° BT – 141° BT), fenomena ini dipengaruhi oleh pertemuan tiga lempeng tektonik besar dunia (Eurasia, Indo-Australia, dan Pasifik), iklim tropis maritim khatulistiwa, serta keanekaragaman hayati dari Paparan Sunda hingga Paparan Sahul.`;
            document.getElementById('modal-meta').innerHTML = `
                <div><strong>• Cakupan Spasial:</strong> Seluruh Wilayah NKRI (38 Provinsi & ZEE)</div>
                <div><strong>• Metode Observasi:</strong> Penginderaan Jauh Satelit, SIG & Survei Lapangan</div>
                <div><strong>• Kurator Ensiklopedia:</strong> Atlas Nusantara Digital — by: Azril</div>
            `;
            document.getElementById('detail-modal').classList.remove('hidden');
        }

        function closeModal() {
            document.getElementById('detail-modal').classList.add('hidden');
        }

        // =========================================================================
        // 9. PENCARIAN GLOBAL CEPAT (GLOBAL SEARCH)
        // =========================================================================
        function handleGlobalSearch(val) {
            const box = document.getElementById('global-search-results');
            const q = val.trim().toLowerCase();
            if (q.length < 2) {
                box.classList.add('hidden');
                return;
            }

            let resultsHTML = '';

            // Cari di 38 Provinsi
            provincesData.filter(p => p.name.toLowerCase().includes(q) || p.capital.toLowerCase().includes(q) || p.landmark.toLowerCase().includes(q))
                .slice(0, 4)
                .forEach(p => {
                    resultsHTML += `
                        <div onclick="flyToLocation(${p.lat}, ${p.lng}, '${p.name.replace(/'/g, "\\'")}'); document.getElementById('global-search-results').classList.add('hidden');"
                             class="p-2.5 hover:bg-emerald-50 rounded-xl cursor-pointer flex items-center justify-between">
                            <div>
                                <div class="text-xs font-extrabold text-slate-900">📍 ${p.name} (${p.capital})</div>
                                <div class="text-[11px] text-slate-500">${p.landmark}</div>
                            </div>
                            <span class="text-[10px] font-bold bg-emerald-100 text-emerald-800 px-2 py-0.5 rounded-full">Peta Satelit</span>
                        </div>
                    `;
                });

            // Cari di 470+ Topik Ensiklopedia
            encyclopediaCategories.forEach(cat => {
                cat.topics.filter(t => t.toLowerCase().includes(q)).slice(0, 2).forEach(t => {
                    resultsHTML += `
                        <div onclick="openTopicModal('${t.replace(/'/g, "\\'")}', '${cat.title.replace(/'/g, "\\'")}'); document.getElementById('global-search-results').classList.add('hidden');"
                             class="p-2.5 hover:bg-sky-50 rounded-xl cursor-pointer flex items-center justify-between">
                            <div>
                                <div class="text-xs font-extrabold text-slate-900">📖 ${t}</div>
                                <div class="text-[11px] text-slate-500">${cat.title}</div>
                            </div>
                            <span class="text-[10px] font-bold bg-sky-100 text-sky-800 px-2 py-0.5 rounded-full">Ensiklopedia</span>
                        </div>
                    `;
                });
            });

            if (!resultsHTML) {
                resultsHTML = `<div class="p-3 text-xs text-slate-500 text-center">Tidak ditemukan hasil untuk "${val}". Coba kata kunci lain seperti "Merapi", "Papua", atau "NDVI".</div>`;
            }

            box.innerHTML = resultsHTML;
            box.classList.remove('hidden');
        }

        // =========================================================================
        // 10. LABORATORIUM KUIS INTERAKTIF
        // =========================================================================
        let quizScore = 0;
        let answeredSet = new Set();

        function renderQuiz() {
            const box = document.getElementById('quiz-box');
            document.getElementById('quiz-total').textContent = quizQuestions.length;
            box.innerHTML = quizQuestions.map((item, idx) => `
                <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200 space-y-3" id="q-card-${idx}">
                    <div class="text-xs font-extrabold text-teal-700">PERTANYAAN #${idx + 1}</div>
                    <p class="text-sm font-bold text-slate-900">${item.q}</p>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                        ${item.options.map((opt, oIdx) => `
                            <button onclick="answerQuiz(${idx}, ${oIdx}, this)"
                                    class="q-opt-${idx} text-left text-xs font-semibold p-3 rounded-xl bg-white hover:bg-teal-50 border border-slate-200 transition">
                                ${String.fromCharCode(65 + oIdx)}. ${opt}
                            </button>
                        `).join('')}
                    </div>
                    <div id="q-feedback-${idx}" class="hidden text-xs p-3 rounded-xl"></div>
                </div>
            `).join('');
        }

        function answerQuiz(qIdx, optIdx, btnEl) {
            if (answeredSet.has(qIdx)) return;
            answeredSet.add(qIdx);

            const item = quizQuestions[qIdx];
            const feedback = document.getElementById(`q-feedback-${qIdx}`);
            const allBtns = document.querySelectorAll(`.q-opt-${qIdx}`);

            allBtns.forEach((b, i) => {
                b.disabled = true;
                if (i === item.answer) {
                    b.className = "p-3 rounded-xl text-left text-xs font-bold bg-emerald-600 text-white border border-emerald-700";
                }
            });

            if (optIdx === item.answer) {
                quizScore++;
                document.getElementById('quiz-score').textContent = quizScore;
                feedback.className = "text-xs p-3 rounded-xl bg-emerald-50 text-emerald-900 border border-emerald-200 block";
                feedback.innerHTML = `<strong>✅ Benar!</strong> ${item.explain}`;
            } else {
                btnEl.className = "p-3 rounded-xl text-left text-xs font-bold bg-rose-600 text-white border border-rose-700";
                feedback.className = "text-xs p-3 rounded-xl bg-rose-50 text-rose-900 border border-rose-200 block";
                feedback.innerHTML = `<strong>❌ Kurang Tepat.</strong> ${item.explain}`;
            }
        }

        // =========================================================================
        // 11. NAVIGASI TAB UTAMA
        // =========================================================================
        function switchTab(tabId) {
            document.querySelectorAll('.tab-section').forEach(sec => sec.classList.add('hidden'));
            document.getElementById(`tab-${tabId}`).classList.remove('hidden');

            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.className = "nav-btn flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all bg-slate-100 text-slate-700 hover:bg-slate-200 whitespace-nowrap";
            });
            const activeBtn = document.getElementById(`nav-${tabId}`);
            if (activeBtn) {
                activeBtn.className = "nav-btn active flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all bg-emerald-600 text-white shadow-md shadow-emerald-600/20 whitespace-nowrap";
            }

            if (tabId === 'peta' && map) {
                setTimeout(() => map.invalidateSize(), 150);
            }
        }

        // =========================================================================
        // 12. BOOTSTRAP ON WINDOW LOAD
        // =========================================================================
        window.onload = function () {
            initMap();
            renderProvinces();
            renderEncyclopedia();
            renderQuiz();

            // Tutup dropdown pencarian jika klik di luar
            document.addEventListener('click', (e) => {
                if (!e.target.closest('#global-search') && !e.target.closest('#global-search-results')) {
                    document.getElementById('global-search-results').classList.add('hidden');
                }
            });
        };
    </script>
</body>
</html>