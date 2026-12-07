```index.html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RT 02 RW 04 - Sehat, Makmur & Sejahtera</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chart.js untuk Grafik Interaktif -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Font Awesome untuk Ikon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts: Bangers (Judul Komik) & Plus Jakarta Sans (Teks Bacaan) -->
    <link href="https://fonts.googleapis.com/css2?family=Bangers&family=Plus+Jakarta+Sans:wght@500;700;800&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        comic: ['"Bangers"', 'cursive'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    },
                    colors: {
                        comicYellow: '#FFD93D',
                        comicRed: '#FF4B5C',
                        comicBlue: '#4D96FF',
                        comicGreen: '#6BCB77',
                        comicCream: '#FFFDF7',
                        inkBlack: '#1A1A1D',
                    },
                    boxShadow: {
                        'comic': '4px 4px 0px 0px #1A1A1D',
                        'comic-lg': '7px 7px 0px 0px #1A1A1D',
                        'comic-sm': '2px 2px 0px 0px #1A1A1D',
                    }
                }
            }
        }
    </script>
    <style>
        /* Gaya khusus efek komik & halftone */
        body {
            background-color: #FFFDF7;
            background-image: radial-gradient(#1A1A1D 0.75px, transparent 0.75px);
            background-size: 16px 16px;
            color: #1A1A1D;
        }
        .comic-border {
            border: 3px solid #1A1A1D;
        }
        .comic-btn {
            transition: all 0.1s ease-in-out;
        }
        .comic-btn:active {
            transform: translate(3px, 3px);
            box-shadow: 1px 1px 0px 0px #1A1A1D;
        }
        .comic-text-stroke {
            -webkit-text-stroke: 1.5px #1A1A1D;
            text-shadow: 3px 3px 0px #1A1A1D;
        }
        .speech-bubble {
            position: relative;
            background: #ffffff;
            border: 3px solid #1A1A1D;
        }
        .speech-bubble:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 24px;
            width: 0;
            height: 0;
            border: 12px solid transparent;
            border-top-color: #1A1A1D;
            border-bottom: 0;
            margin-left: -12px;
            margin-bottom: -14px;
        }
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #FFFDF7;
        }
        ::-webkit-scrollbar-thumb {
            background: #1A1A1D;
            border-radius: 4px;
        }
    </style>
</head>
<body class="font-sans antialiased pb-24 md:pb-12">

    <!-- Notifikasi Toast Pengganti Alert -->
    <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-xs w-full pointer-events-none"></div>

    <!-- HEADER KOMIK -->
    <header class="bg-comicYellow comic-border border-t-0 border-x-0 sticky top-0 z-40 shadow-comic">
        <div class="max-w-5xl mx-auto px-4 py-3 flex items-center justify-between">
            <!-- Logo & Hidden Trigger (Klik 5x untuk membuka mode Pengurus) -->
            <div id="secret-logo-trigger" class="flex items-center gap-3 cursor-pointer select-none group" title="Portal Resmi RT 02 RW 04">
                <div class="w-12 h-12 bg-comicRed comic-border rounded-xl flex items-center justify-center shadow-comic-sm group-active:scale-95 transition">
                    <span class="font-comic text-white text-2xl tracking-wider comic-text-stroke">02</span>
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <h1 class="font-comic text-2xl md:text-3xl tracking-wider text-inkBlack leading-none">RT 02 / RW 04</h1>
                        <span id="admin-badge" class="hidden bg-inkBlack text-comicYellow text-[10px] font-bold px-2 py-0.5 rounded-full uppercase tracking-wider">Mode Pengurus</span>
                    </div>
                    <p class="text-xs md:text-sm font-extrabold text-inkBlack/90 italic">"Sehat, Makmur dan Sejahtera"</p>
                </div>
            </div>

            <!-- Tombol Aksi Cepat Header -->
            <div class="flex items-center gap-2">
                <button onclick="openWhatsAppResume()" class="comic-btn bg-comicGreen hover:bg-green-400 text-inkBlack font-extrabold text-xs md:text-sm px-3 py-2 rounded-xl comic-border shadow-comic-sm flex items-center gap-1.5">
                    <i class="fa-brands fa-whatsapp text-lg"></i>
                    <span class="hidden sm:inline">Resume WA</span>
                </button>
                <button id="btn-logout-admin" onclick="logoutAdmin()" class="hidden comic-btn bg-comicRed text-white font-bold text-xs px-3 py-2 rounded-xl comic-border shadow-comic-sm">
                    <i class="fa-solid fa-right-from-bracket"></i> Keluar
                </button>
            </div>
        </div>
    </header>

    <!-- KONTEN UTAMA -->
    <main class="max-w-5xl mx-auto px-4 pt-6 space-y-8">

        <!-- HERO BANNER ALA MANGA -->
        <section class="bg-white comic-border rounded-2xl p-5 md:p-6 shadow-comic-lg relative overflow-hidden">
            <div class="absolute -right-6 -top-6 w-28 h-28 bg-comicBlue/20 rounded-full blur-xl pointer-events-none"></div>
            <div class="flex flex-col md:flex-row items-center gap-5">
                <!-- Ilustrasi Karakter Maskot Manga SVG -->
                <div class="w-24 h-24 md:w-28 md:h-28 shrink-0 bg-comicBlue comic-border rounded-2xl shadow-comic flex items-center justify-center relative overflow-hidden">
                    <svg viewBox="0 0 120 120" class="w-full h-full">
                        <!-- Latar Burst -->
                        <polygon points="60,5 72,35 105,25 85,55 115,75 80,85 90,115 60,95 30,115 40,85 5,75 35,55 15,25 48,35" fill="#FFD93D" opacity="0.4"/>
                        <!-- Kepala Karakter -->
                        <circle cx="60" cy="65" r="32" fill="#FFE0BD" stroke="#1A1A1D" stroke-width="3"/>
                        <!-- Rambut Anime -->
                        <path d="M26,60 C25,30 50,20 65,22 C85,24 96,40 94,62 C88,48 78,42 65,45 C50,42 35,48 26,60 Z" fill="#1A1A1D"/>
                        <path d="M45,25 L40,12 L55,22 L65,10 L72,23" fill="#1A1A1D"/>
                        <!-- Mata Semangat -->
                        <ellipse cx="48" cy="65" rx="4" ry="6" fill="#1A1A1D"/>
                        <circle cx="47" cy="63" r="1.5" fill="#FFF"/>
                        <ellipse cx="72" cy="65" rx="4" ry="6" fill="#1A1A1D"/>
                        <circle cx="71" cy="63" r="1.5" fill="#FFF"/>
                        <!-- Senyum -->
                        <path d="M52,78 Q60,86 68,78" fill="none" stroke="#1A1A1D" stroke-width="3" stroke-linecap="round"/>
                        <!-- Ikat Kepala Komik -->
                        <rect x="28" y="45" width="64" height="8" rx="2" fill="#FF4B5C" stroke="#1A1A1D" stroke-width="2.5"/>
                    </svg>
                </div>

                <div class="flex-1 text-center md:text-left">
                    <div class="inline-block bg-comicRed text-white font-comic tracking-wider text-sm px-3 py-0.5 rounded-full comic-border mb-2 shadow-comic-sm">
                        EPISODE TERBARU • JANUARI 2027
                    </div>
                    <h2 class="font-comic text-3xl md:text-4xl tracking-wide text-inkBlack leading-tight">
                        DASHBOARD KESEKRETARIATAN DIGITAL
                    </h2>
                    <div class="speech-bubble rounded-xl p-3 mt-2 text-sm font-semibold text-inkBlack">
                        "Selamat datang warga <span class="text-comicRed font-extrabold">RT 02 RW 04</span>! Pantau transparansi kas, jadwal ronda, kegiatan warga, hingga sampaikan aduan beserta foto langsung dari ponselmu!"
                    </div>
                </div>
            </div>
        </section>

        <!-- NAVIGASI TAB (MOBILE FRIENDLY) -->
        <nav class="grid grid-cols-4 gap-2 md:gap-4">
            <button onclick="switchTab('ringkasan')" id="tab-ringkasan" class="tab-btn comic-btn bg-comicYellow text-inkBlack font-extrabold text-xs md:text-base py-3 px-2 rounded-xl comic-border shadow-comic flex flex-col md:flex-row items-center justify-center gap-1.5">
                <i class="fa-solid fa-chart-pie text-lg"></i>
                <span>Data & Grafik</span>
            </button>
            <button onclick="switchTab('kegiatan')" id="tab-kegiatan" class="tab-btn comic-btn bg-white text-inkBlack font-extrabold text-xs md:text-base py-3 px-2 rounded-xl comic-border shadow-comic flex flex-col md:flex-row items-center justify-center gap-1.5">
                <i class="fa-solid fa-calendar-check text-lg text-comicBlue"></i>
                <span>Kegiatan</span>
            </button>
            <button onclick="switchTab('aduan')" id="tab-aduan" class="tab-btn comic-btn bg-white text-inkBlack font-extrabold text-xs md:text-base py-3 px-2 rounded-xl comic-border shadow-comic flex flex-col md:flex-row items-center justify-center gap-1.5 relative">
                <i class="fa-solid fa-bullhorn text-lg text-comicRed"></i>
                <span>Aduan Foto</span>
                <span id="badge-aduan-count" class="absolute -top-2 -right-2 bg-comicRed text-white text-[11px] font-bold w-6 h-6 rounded-full comic-border flex items-center justify-center">2</span>
            </button>
            <button onclick="switchTab('kepuasan')" id="tab-kepuasan" class="tab-btn comic-btn bg-white text-inkBlack font-extrabold text-xs md:text-base py-3 px-2 rounded-xl comic-border shadow-comic flex flex-col md:flex-row items-center justify-center gap-1.5">
                <i class="fa-solid fa-face-smile-beam text-lg text-comicGreen"></i>
                <span>Kepuasan</span>
            </button>
        </nav>

        <!-- ==================== TAB 1: RINGKASAN & GRAFIK ==================== -->
        <div id="view-ringkasan" class="tab-view space-y-6">
            <!-- Kartu Statistik Utama -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-4">
                <div class="bg-comicBlue text-white comic-border rounded-2xl p-4 shadow-comic">
                    <div class="flex justify-between items-start">
                        <span class="text-xs font-bold uppercase tracking-wider bg-inkBlack/30 px-2 py-0.5 rounded">Total KK</span>
                        <i class="fa-solid fa-house-user text-xl"></i>
                    </div>
                    <div id="stat-kk" class="font-comic text-4xl mt-2 comic-text-stroke">68</div>
                    <p class="text-xs font-bold mt-1 text-white/90">Kepala Keluarga Aktif</p>
                </div>

                <div class="bg-comicGreen text-inkBlack comic-border rounded-2xl p-4 shadow-comic">
                    <div class="flex justify-between items-start">
                        <span class="text-xs font-bold uppercase tracking-wider bg-white/60 px-2 py-0.5 rounded">Total Jiwa</span>
                        <i class="fa-solid fa-users text-xl"></i>
                    </div>
                    <div id="stat-jiwa" class="font-comic text-4xl mt-2">245</div>
                    <p class="text-xs font-bold mt-1">124 Laki-laki • 121 Perempuan</p>
                </div>

                <div class="bg-comicYellow text-inkBlack comic-border rounded-2xl p-4 shadow-comic">
                    <div class="flex justify-between items-start">
                        <span class="text-xs font-bold uppercase tracking-wider bg-white/70 px-2 py-0.5 rounded">Saldo Kas</span>
                        <i class="fa-solid fa-wallet text-xl"></i>
                    </div>
                    <div id="stat-kas" class="font-comic text-3xl md:text-4xl mt-2">Rp 8,45 Jt</div>
                    <p class="text-xs font-bold mt-1 text-green-800">+Rp 1,2 Jt bulan ini</p>
                </div>

                <div class="bg-comicRed text-white comic-border rounded-2xl p-4 shadow-comic">
                    <div class="flex justify-between items-start">
                        <span class="text-xs font-bold uppercase tracking-wider bg-inkBlack/30 px-2 py-0.5 rounded">Kepuasan</span>
                        <i class="fa-solid fa-star text-xl text-comicYellow"></i>
                    </div>
                    <div id="stat-kepuasan" class="font-comic text-4xl mt-2 comic-text-stroke">92%</div>
                    <p class="text-xs font-bold mt-1 text-white/90">Indeks Pelayanan RT</p>
                </div>
            </div>

            <!-- Panel Edit Pengurus (Hanya Muncul Jika Login Admin) -->
            <div id="admin-edit-stats-panel" class="hidden bg-inkBlack text-white comic-border rounded-2xl p-5 shadow-comic-lg border-comicYellow">
                <div class="flex items-center justify-between mb-4">
                    <h3 class="font-comic text-2xl text-comicYellow tracking-wider"><i class="fa-solid fa-pen-to-square mr-2"></i>PANEL EDIT DATA KESEKRETARIATAN</h3>
                    <span class="text-xs bg-comicRed px-2 py-1 rounded font-bold">AKSES PENGURUS AKTIF</span>
                </div>
                <form onsubmit="saveAdminStats(event)" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-3 text-inkBlack">
                    <div>
                        <label class="block text-xs font-bold text-comicYellow mb-1">Jumlah KK</label>
                        <input type="number" id="edit-kk" class="w-full p-2 rounded-lg comic-border font-bold" required>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-comicYellow mb-1">Jumlah Jiwa</label>
                        <input type="number" id="edit-jiwa" class="w-full p-2 rounded-lg comic-border font-bold" required>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-comicYellow mb-1">Saldo Kas (Teks)</label>
                        <input type="text" id="edit-kas" class="w-full p-2 rounded-lg comic-border font-bold" required>
                    </div>
                    <div class="flex items-end">
                        <button type="submit" class="w-full comic-btn bg-comicGreen text-inkBlack font-extrabold py-2 px-4 rounded-lg comic-border">
                            <i class="fa-solid fa-floppy-disk mr-1"></i> Simpan Data
                        </button>
                    </div>
                </form>
            </div>

            <!-- Grid 3 Grafik Interaktif -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- Grafik 1: Demografi Usia Warga -->
                <div class="bg-white comic-border rounded-2xl p-5 shadow-comic">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="font-comic text-2xl tracking-wide"><i class="fa-solid fa-people-group text-comicBlue mr-2"></i>DEMOGRAFI USIA WARGA</h3>
                        <span class="text-xs font-extrabold bg-comicYellow px-2 py-1 rounded comic-border">Update 2026</span>
                    </div>
                    <div class="relative h-60 w-full">
                        <canvas id="chartDemografi"></canvas>
                    </div>
                </div>

                <!-- Grafik 2: Arus Kas RT -->
                <div class="bg-white comic-border rounded-2xl p-5 shadow-comic">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="font-comic text-2xl tracking-wide"><i class="fa-solid fa-chart-line text-comicGreen mr-2"></i>GRAFIK KAS & IURAN RT</h3>
                        <span class="text-xs font-extrabold bg-comicGreen/30 px-2 py-1 rounded comic-border">6 Bulan Terakhir</span>
                    </div>
                    <div class="relative h-60 w-full">
                        <canvas id="chartKas"></canvas>
                    </div>
                </div>

                <!-- Grafik 3: Grafik Kepuasan Warga (Ringkasan) -->
                <div class="bg-white comic-border rounded-2xl p-5 shadow-comic md:col-span-2">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
                        <h3 class="font-comic text-2xl tracking-wide"><i class="fa-solid fa-chart-bar text-comicRed mr-2"></i>GRAFIK INDEKS KEPUASAN LAYANAN WARGA</h3>
                        <button onclick="switchTab('kepuasan')" class="text-xs font-extrabold bg-comicYellow px-3 py-1.5 rounded-lg comic-border shadow-comic-sm self-start">
                            Isi Survei Kepuasan <i class="fa-solid fa-arrow-right ml-1"></i>
                        </button>
                    </div>
                    <div class="relative h-64 w-full">
                        <canvas id="chartKepuasanOverview"></canvas>
                    </div>
                </div>
            </div>
        </div>

        <!-- ==================== TAB 2: KEGIATAN WARGA LENGKAP ==================== -->
        <div id="view-kegiatan" class="tab-view hidden space-y-6">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-comicBlue text-white comic-border rounded-2xl p-5 shadow-comic">
                <div>
                    <h2 class="font-comic text-3xl tracking-wider comic-text-stroke">AGENDA & KEGIATAN WARGA</h2>
                    <p class="text-xs md:text-sm font-bold">Jadwal Gotong Royong, Posyandu, Ronda Malam & PKK RT 02 RW 04</p>
                </div>
                <!-- Tombol Tambah Kegiatan (Hanya Muncul di Mode Pengurus) -->
                <button id="btn-add-kegiatan" onclick="toggleFormKegiatan()" class="hidden comic-btn bg-comicYellow text-inkBlack font-extrabold text-sm px-4 py-2.5 rounded-xl comic-border shadow-comic-sm">
                    <i class="fa-solid fa-plus mr-1"></i> Tambah Kegiatan
                </button>
            </div>

            <!-- Form Tambah Kegiatan (Admin Only) -->
            <div id="form-kegiatan-box" class="hidden bg-white comic-border rounded-2xl p-5 shadow-comic-lg">
                <h3 class="font-comic text-2xl mb-3">TAMBAH AGENDA KEGIATAN BARU</h3>
                <form onsubmit="addNewKegiatan(event)" class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-extrabold mb-1">Nama Kegiatan</label>
                        <input type="text" id="keg-judul" placeholder="Contoh: Kerja Bakti Saluran Air" class="w-full p-2.5 rounded-xl comic-border text-sm font-semibold" required>
                    </div>
                    <div>
                        <label class="block text-xs font-extrabold mb-1">Kategori</label>
                        <select id="keg-kategori" class="w-full p-2.5 rounded-xl comic-border text-sm font-semibold bg-white">
                            <option value="Gotong Royong">Gotong Royong</option>
                            <option value="Kesehatan & Posyandu">Kesehatan & Posyandu</option>
                            <option value="Keamanan & Ronda">Keamanan & Ronda</option>
                            <option value="PKK & Sosial">PKK & Sosial</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-extrabold mb-1">Waktu & Tanggal</label>
                        <input type="text" id="keg-waktu" placeholder="Minggu, 14 Des 2026 • 07.00 WIB" class="w-full p-2.5 rounded-xl comic-border text-sm font-semibold" required>
                    </div>
                    <div>
                        <label class="block text-xs font-extrabold mb-1">Lokasi</label>
                        <input type="text" id="keg-lokasi" placeholder="Balai RT 02 / Pos Kamling" class="w-full p-2.5 rounded-xl comic-border text-sm font-semibold" required>
                    </div>
                    <div class="md:col-span-2">
                        <label class="block text-xs font-extrabold mb-1">Keterangan Singkat</label>
                        <textarea id="keg-desc" rows="2" placeholder="Detail perlengkapan atau informasi untuk warga..." class="w-full p-2.5 rounded-xl comic-border text-sm font-semibold" required></textarea>
                    </div>
                    <div class="md:col-span-2 flex justify-end gap-2">
                        <button type="button" onclick="toggleFormKegiatan()" class="comic-btn bg-gray-200 px-4 py-2 rounded-xl comic-border font-bold text-sm">Batal</button>
                        <button type="submit" class="comic-btn bg-comicGreen px-5 py-2 rounded-xl comic-border font-extrabold text-sm">Simpan Agenda</button>
                    </div>
                </form>
            </div>

            <!-- Daftar Kartu Kegiatan -->
            <div id="kegiatan-list" class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <!-- Diisi melalui JavaScript -->
            </div>
        </div>

        <!-- ==================== TAB 3: ADUAN WARGA + UPLOAD FOTO ==================== -->
        <div id="view-aduan" class="tab-view hidden space-y-6">
            <div class="grid grid-cols-1 lg:grid-cols-5 gap-6">
                <!-- Form Pengaduan Warga -->
                <div class="lg:col-span-2 bg-white comic-border rounded-2xl p-5 shadow-comic h-fit">
                    <div class="inline-block bg-comicRed text-white font-comic text-lg px-3 py-0.5 rounded-lg comic-border mb-2">
                        LAPOR PAK RT!
                    </div>
                    <h3 class="font-comic text-2xl tracking-wide mb-1">KIRIM ADUAN & ASPIRASI</h3>
                    <p class="text-xs font-semibold text-gray-600 mb-4">Sertakan foto bukti lapangan agar pengurus segera menindaklanjuti.</p>

                    <form onsubmit="submitAduan(event)" class="space-y-3">
                        <div>
                            <label class="block text-xs font-extrabold mb-1">Nama Pelapor (Boleh Inisial)</label>
                            <input type="text" id="aduan-nama" placeholder="Contoh: Bpk. Hendra (Blok B2)" class="w-full p-2.5 rounded-xl comic-border text-sm font-semibold" required>
                        </div>
                        <div>
                            <label class="block text-xs font-extrabold mb-1">Kategori Aduan</label>
                            <select id="aduan-kategori" class="w-full p-2.5 rounded-xl comic-border text-sm font-semibold bg-white">
                                <option value="Infrastruktur & Lampu Jalan">Infrastruktur & Lampu Jalan</option>
                                <option value="Kebersihan & Sampah">Kebersihan & Sampah</option>
                                <option value="Keamanan Lingkungan">Keamanan Lingkungan</option>
                                <option value="Administrasi & Surat">Administrasi & Surat</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-extrabold mb-1">Detail Laporan</label>
                            <textarea id="aduan-isi" rows="3" placeholder="Jelaskan lokasi dan kondisi masalah..." class="w-full p-2.5 rounded-xl comic-border text-sm font-semibold" required></textarea>
                        </div>
                        <div>
                            <label class="block text-xs font-extrabold mb-1">Upload Foto Bukti (Opsional)</label>
                            <label class="flex flex-col items-center justify-center w-full h-28 border-2 border-dashed border-inkBlack rounded-xl cursor-pointer bg-comicYellow/20 hover:bg-comicYellow/40 transition">
                                <div id="upload-placeholder" class="flex flex-col items-center justify-center pt-2 pb-2 text-center px-2">
                                    <i class="fa-solid fa-camera text-2xl text-inkBlack mb-1"></i>
                                    <p class="text-xs font-extrabold">Ketuk untuk pilih / ambil foto</p>
                                    <p class="text-[10px] text-gray-600">JPG, PNG (Maks 5MB)</p>
                                </div>
                                <img id="aduan-preview-img" class="hidden h-24 w-auto object-contain rounded-lg" alt="Pratinjau Foto">
                                <input type="file" id="aduan-foto" accept="image/*" class="hidden" onchange="previewAduanPhoto(event)">
                            </label>
                        </div>
                        <button type="submit" class="w-full comic-btn bg-comicRed text-white font-comic text-xl tracking-wider py-2.5 rounded-xl comic-border shadow-comic">
                            <i class="fa-solid fa-paper-plane mr-1"></i> KIRIM ADUAN SEKARANG!
                        </button>
                    </form>
                </div>

                <!-- Daftar Aduan Masuk -->
                <div class="lg:col-span-3 space-y-4">
                    <div class="flex items-center justify-between bg-comicYellow comic-border rounded-2xl p-4 shadow-comic">
                        <h3 class="font-comic text-2xl tracking-wide">PAPAN MONITORING ADUAN WARGA</h3>
                        <span class="text-xs font-extrabold bg-white px-2.5 py-1 rounded-lg comic-border">Transparan</span>
                    </div>
                    <div id="aduan-list" class="space-y-4">
                        <!-- Diisi melalui JavaScript -->
                    </div>
                </div>
            </div>
        </div>

        <!-- ==================== TAB 4: DATA KEPUASAN WARGA ==================== -->
        <div id="view-kepuasan" class="tab-view hidden space-y-6">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- Form Penilaian Warga -->
                <div class="bg-white comic-border rounded-2xl p-5 shadow-comic">
                    <span class="bg-comicGreen text-inkBlack font-extrabold text-xs px-3 py-1 rounded-full comic-border">SUARA WARGA</span>
                    <h3 class="font-comic text-3xl mt-2 tracking-wide">SURVEI KEPUASAN PELAYANAN RT</h3>
                    <p class="text-xs font-semibold text-gray-600 mb-4">Bantu pengurus RT 02 RW 04 mewujudkan lingkungan yang Sehat, Makmur, dan Sejahtera.</p>

                    <form onsubmit="submitKepuasan(event)" class="space-y-4">
                        <div>
                            <label class="block text-xs font-extrabold mb-1">Aspek yang Dinilai</label>
                            <select id="survey-aspek" class="w-full p-2.5 rounded-xl comic-border text-sm font-bold bg-white">
                                <option value="0">Pelayanan Administrasi & Surat</option>
                                <option value="1">Kebersihan & Pengelolaan Sampah</option>
                                <option value="2">Keamanan & Ketertiban Lingkungan</option>
                                <option value="3">Transparansi Kas & Kegiatan Sosial</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-xs font-extrabold mb-2">Pilih Tingkat Kepuasan Anda:</label>
                            <div class="grid grid-cols-3 gap-2">
                                <label class="cursor-pointer">
                                    <input type="radio" name="rating-warga" value="sangat_puas" class="peer hidden" checked>
                                    <div class="p-3 rounded-xl comic-border text-center peer-checked:bg-comicGreen peer-checked:shadow-comic-sm transition">
                                        <div class="text-2xl">🤩</div>
                                        <div class="text-xs font-extrabold mt-1">Sangat Puas</div>
                                    </div>
                                </label>
                                <label class="cursor-pointer">
                                    <input type="radio" name="rating-warga" value="puas" class="peer hidden">
                                    <div class="p-3 rounded-xl comic-border text-center peer-checked:bg-comicYellow peer-checked:shadow-comic-sm transition">
                                        <div class="text-2xl">🙂</div>
                                        <div class="text-xs font-extrabold mt-1">Cukup Puas</div>
                                    </div>
                                </label>
                                <label class="cursor-pointer">
                                    <input type="radio" name="rating-warga" value="kurang" class="peer hidden">
                                    <div class="p-3 rounded-xl comic-border text-center peer-checked:bg-comicRed peer-checked:text-white peer-checked:shadow-comic-sm transition">
                                        <div class="text-2xl">😕</div>
                                        <div class="text-xs font-extrabold mt-1">Perlu Perbaikan</div>
                                    </div>
                                </label>
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-extrabold mb-1">Saran Singkat (Opsional)</label>
                            <input type="text" id="survey-catatan" placeholder="Tulis masukan membangun untuk pengurus..." class="w-full p-2.5 rounded-xl comic-border text-sm font-semibold">
                        </div>

                        <button type="submit" class="w-full comic-btn bg-comicBlue text-white font-comic text-xl tracking-wider py-2.5 rounded-xl comic-border shadow-comic">
                            <i class="fa-solid fa-check-to-slot mr-1"></i> KIRIM PENILAIAN WARGA
                        </button>
                    </form>
                </div>

                <!-- Grafik Detail Kepuasan -->
                <div class="bg-white comic-border rounded-2xl p-5 shadow-comic flex flex-col justify-between">
                    <div>
                        <h3 class="font-comic text-2xl tracking-wide mb-1">HASIL REAL-TIME KEPUASAN WARGA</h3>
                        <p class="text-xs font-semibold text-gray-600 mb-4">Akumulasi dari <span id="total-responden" class="font-extrabold text-inkBlack">142</span> suara warga RT 02 RW 04</p>
                        <div class="relative h-64 w-full">
                            <canvas id="chartKepuasanDetail"></canvas>
                        </div>
                    </div>
                    <div class="mt-4 bg-comicYellow/30 comic-border rounded-xl p-3 text-xs font-bold flex items-center gap-2">
                        <i class="fa-solid fa-circle-info text-comicBlue text-lg"></i>
                        <span>Data grafik otomatis diperbarui setiap kali warga mengirimkan survei atau aduan diselesaikan.</span>
                    </div>
                </div>
            </div>
        </div>

    </main>

    <!-- FOOTER DENGAN HIDDEN TRIGGER ALTERNATIF -->
    <footer class="max-w-5xl mx-auto px-4 mt-12 pt-6 border-t-2 border-dashed border-inkBlack/30 text-center text-xs font-bold text-gray-600">
        <p>© 2026 Sekretariat Digital <span class="text-inkBlack">RT 02 RW 04</span> • Slogan: <em>"Sehat, Makmur dan Sejahtera"</em></p>
        <p class="mt-1">
            Kelurahan Mangkang Wetan • 
            <span id="secret-footer-trigger" class="cursor-pointer select-none hover:text-inkBlack transition" title="Versi Sistem 2.4">v2.4-MangaEdition</span>
        </p>
    </footer>

    <!-- MODAL HIDDEN LOGIN PENGURUS -->
    <div id="modal-admin-login" class="fixed inset-0 bg-inkBlack/75 z-50 hidden items-center justify-center p-4 backdrop-blur-xs">
        <div class="bg-comicYellow comic-border rounded-2xl max-w-sm w-full p-6 shadow-comic-lg relative animate-bounce-short">
            <button onclick="closeAdminModal()" class="absolute top-3 right-3 w-8 h-8 bg-comicRed text-white rounded-lg comic-border font-bold flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div class="text-center mb-4">
                <div class="w-14 h-14 bg-inkBlack text-comicYellow rounded-2xl comic-border mx-auto flex items-center justify-center text-2xl mb-2 shadow-comic-sm">
                    <i class="fa-solid fa-user-secret"></i>
                </div>
                <h3 class="font-comic text-3xl tracking-wider text-inkBlack">AKSES RAHASIA PENGURUS</h3>
                <p class="text-xs font-bold text-inkBlack/80">Masukkan PIN Sekretaris / Ketua RT 02 RW 04</p>
            </div>
            <form onsubmit="verifyAdminLogin(event)" class="space-y-4">
                <div>
                    <input type="password" id="admin-pin-input" placeholder="Masukkan PIN (Default: 0204)" class="w-full text-center tracking-widest text-xl font-extrabold p-3 rounded-xl comic-border bg-white focus:outline-none" maxlength="6" required>
                    <p class="text-[11px] text-center font-bold mt-1.5 text-inkBlack/70">*Petunjuk Demo: Gunakan PIN <span class="bg-white px-1.5 py-0.5 rounded comic-border">0204</span></p>
                </div>
                <button type="submit" class="w-full comic-btn bg-inkBlack text-comicYellow font-comic text-xl tracking-wider py-2.5 rounded-xl comic-border shadow-comic-sm">
                    BUKA MODE EDIT <i class="fa-solid fa-unlock-keyhole ml-1"></i>
                </button>
            </form>
        </div>
    </div>

    <!-- MODAL PREVIEW RESUME WHATSAPP -->
    <div id="modal-wa-resume" class="fixed inset-0 bg-inkBlack/75 z-50 hidden items-center justify-center p-4">
        <div class="bg-white comic-border rounded-2xl max-w-md w-full p-5 shadow-comic-lg">
            <div class="flex items-center justify-between pb-3 border-b-2 border-inkBlack">
                <h3 class="font-comic text-2xl text-inkBlack flex items-center gap-2">
                    <i class="fa-brands fa-whatsapp text-comicGreen text-2xl"></i> RESUME LAPORAN WHATSAPP
                </h3>
                <button onclick="closeWaModal()" class="w-8 h-8 bg-gray-200 rounded-lg comic-border font-bold">✕</button>
            </div>
            <p class="text-xs font-bold text-gray-600 mt-2 mb-2">Ringkasan data terbaru siap dibagikan ke Grup WhatsApp Warga RT 02 RW 04:</p>
            <textarea id="wa-resume-text" rows="10" class="w-full p-3 rounded-xl comic-border bg-comicCream text-xs font-mono font-semibold leading-relaxed" readonly></textarea>
            <div class="grid grid-cols-2 gap-3 mt-4">
                <button onclick="copyWaText()" class="comic-btn bg-comicYellow text-inkBlack font-extrabold text-sm py-2.5 rounded-xl comic-border shadow-comic-sm">
                    <i class="fa-regular fa-copy mr-1"></i> Salin Teks
                </button>
                <a id="wa-direct-link" href="#" target="_blank" class="comic-btn bg-comicGreen text-inkBlack font-extrabold text-sm py-2.5 rounded-xl comic-border shadow-comic-sm text-center flex items-center justify-center gap-1.5">
                    <i class="fa-brands fa-whatsapp text-lg"></i> Kirim ke WA
                </a>
            </div>
        </div>
    </div>

    <!-- JAVASCRIPT LOGIKA APLIKASI -->
    <script>
        // ================= STATE DATA APLIKASI =================
        let isAdminMode = false;
        let secretClickCount = 0;
        let secretClickTimer = null;

        // Data Kesekretariatan (Disimpan di LocalStorage agar persisten)
        const defaultState = {
            stats: {
                kk: 68,
                jiwa: 245,
                kas: "Rp 8,45 Jt",
                kepuasan: 92
            },
            kegiatan: [
                {
                    id: 1,
                    judul: "Kerja Bakti & Fogging Nyamuk DBD",
                    kategori: "Gotong Royong",
                    waktu: "Minggu, 14 Des 2026 • 06.30 WIB",
                    lokasi: "Seluruh Gang RT 02 RW 04",
                    desc: "Pembersihan drainase jalan utama dan pengasapan antisipasi musim hujan demi lingkungan Sehat.",
                    status: "Akan Datang"
                },
                {
                    id: 2,
                    judul: "Posyandu Balita & Cek Tensi Lansia",
                    kategori: "Kesehatan & Posyandu",
                    waktu: "Rabu, 17 Des 2026 • 08.30 WIB",
                    lokasi: "Balai Warga RT 02",
                    desc: "Pemberian vitamin anak, penimbangan balita, serta pemeriksaan gula darah & tensi gratis untuk lansia.",
                    status: "Terjadwal"
                },
                {
                    id: 3,
                    judul: "Ronda Malam & Siskamling Terpadu",
                    kategori: "Keamanan & Ronda",
                    waktu: "Setiap Malam • 22.00 - 03.00 WIB",
                    lokasi: "Pos Kamling Blok A & B",
                    desc: "Jadwal jaga bergilir sesuai regu blok masing-masing. Wajib lapor situasi via grup WA.",
                    status: "Rutin"
                },
                {
                    id: 4,
                    judul: "Bazar UMKM & Arisan PKK Bulanan",
                    kategori: "PKK & Sosial",
                    waktu: "Sabtu, 20 Des 2026 • 15.30 WIB",
                    lokasi: "Halaman Rumah Ketua RT 02",
                    desc: "Pameran produk kuliner warga RT 02 untuk mendorong ekonomi warga yang Makmur & Sejahtera.",
                    status: "Terjadwal"
                }
            ],
            aduan: [
                {
                    id: 101,
                    nama: "Ibu Ratna (Blok A4)",
                    kategori: "Infrastruktur & Lampu Jalan",
                    isi: "Lampu penerangan jalan di pertigaan Gang Melati mati sejak 2 malam lalu, mohon segera diganti.",
                    waktu: "2 hari lalu",
                    status: "Selesai",
                    tanggapan: "Sudah diganti lampu LED baru 40W oleh seksi perlengkapan.",
                    foto: "https://placehold.co/400x220/FFD93D/1A1A1D?text=Foto+Lampu+Jalan+Gang+Melati"
                },
                {
                    id: 102,
                    nama: "Bpk. Dimas (Blok C1)",
                    kategori: "Kebersihan & Sampah",
                    isi: "Tumpukan ranting pohon bekas pangkasan di dekat pos kamling belum terangkut petugas.",
                    waktu: "Hari ini, 07:45",
                    status: "Diproses",
                    tanggapan: "Sedang dikoordinasikan dengan armada angkut kelurahan sore ini.",
                    foto: "https://placehold.co/400x220/4D96FF/FFFFFF?text=Foto+Tumpukan+Ranting+Pos+Kamling"
                }
            ],
            kepuasanData: {
                responden: 142,
                // Skor per aspek (Administrasi, Kebersihan, Keamanan, Transparansi)
                skorAspek: [95, 89, 92, 94],
                distribusi: [110, 24, 8] // Sangat Puas, Cukup Puas, Perlu Perbaikan
            }
        };

        let appData = JSON.parse(localStorage.getItem('rt02_rw04_comic_data')) || defaultState;

        function saveStateToStorage() {
            localStorage.setItem('rt02_rw04_comic_data', JSON.stringify(appData));
        }

        // ================= TOAST NOTIFIKASI =================
        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            const colors = {
                success: 'bg-comicGreen text-inkBlack',
                error: 'bg-comicRed text-white',
                info: 'bg-comicYellow text-inkBlack'
            };
            const toast = document.createElement('div');
            toast.className = `${colors[type] || colors.info} comic-border rounded-xl p-3 shadow-comic text-xs font-extrabold flex items-center justify-between gap-2 pointer-events-auto transition-all duration-300`;
            toast.innerHTML = `<span>${message}</span><button onclick="this.parentElement.remove()" class="font-bold">✕</button>`;
            container.appendChild(toast);
            setTimeout(() => {
                if (toast.parentElement) toast.remove();
            }, 3500);
        }

        // ================= NAVIGASI TAB =================
        function switchTab(tabName) {
            document.querySelectorAll('.tab-view').forEach(el => el.classList.add('hidden'));
            document.getElementById(`view-${tabName}`).classList.remove('hidden');

            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.classList.remove('bg-comicYellow');
                btn.classList.add('bg-white');
            });
            const activeBtn = document.getElementById(`tab-${tabName}`);
            activeBtn.classList.remove('bg-white');
            activeBtn.classList.add('bg-comicYellow');
        }

        // ================= HIDDEN LOGIN PENGURUS =================
        function handleSecretTrigger() {
            if (isAdminMode) {
                showToast("Mode Pengurus sudah aktif!", "info");
                return;
            }
            secretClickCount++;
            clearTimeout(secretClickTimer);
            secretClickTimer = setTimeout(() => { secretClickCount = 0; }, 1800);

            if (secretClickCount >= 5) {
                secretClickCount = 0;
                document.getElementById('modal-admin-login').classList.remove('hidden');
                document.getElementById('modal-admin-login').classList.add('flex');
                document.getElementById('admin-pin-input').focus();
            }
        }

        document.getElementById('secret-logo-trigger').addEventListener('click', handleSecretTrigger);
        document.getElementById('secret-footer-trigger').addEventListener('click', handleSecretTrigger);

        function closeAdminModal() {
            document.getElementById('modal-admin-login').classList.add('hidden');
            document.getElementById('modal-admin-login').classList.remove('flex');
        }

        function verifyAdminLogin(e) {
            e.preventDefault();
            const pin = document.getElementById('admin-pin-input').value;
            if (pin === '0204') {
                isAdminMode = true;
                closeAdminModal();
                document.getElementById('admin-pin-input').value = '';
                updateAdminUI();
                showToast("🔓 Login Berhasil! Mode Edit Pengurus RT 02 Aktif.", "success");
            } else {
                showToast("❌ PIN Salah! Coba lagi (Hint: 0204).", "error");
            }
        }

        function logoutAdmin() {
            isAdminMode = false;
            updateAdminUI();
            showToast("🔒 Keluar dari Mode Pengurus.", "info");
        }

        function updateAdminUI() {
            const adminElements = [
                document.getElementById('admin-badge'),
                document.getElementById('btn-logout-admin'),
                document.getElementById('admin-edit-stats-panel'),
                document.getElementById('btn-add-kegiatan')
            ];

            adminElements.forEach(el => {
                if (isAdminMode) el.classList.remove('hidden');
                else el.classList.add('hidden');
            });

            if (isAdminMode) {
                document.getElementById('edit-kk').value = appData.stats.kk;
                document.getElementById('edit-jiwa').value = appData.stats.jiwa;
                document.getElementById('edit-kas').value = appData.stats.kas;
            }

            renderKegiatan();
            renderAduan();
        }

        // ================= RENDER & UPDATE STATISTIK =================
        function renderStats() {
            document.getElementById('stat-kk').textContent = appData.stats.kk;
            document.getElementById('stat-jiwa').textContent = appData.stats.jiwa;
            document.getElementById('stat-kas').textContent = appData.stats.kas;
            
            // Hitung persentase kepuasan otomatis dari distribusi
            const total = appData.kepuasanData.distribusi.reduce((a, b) => a + b, 0);
            const puasCount = appData.kepuasanData.distribusi[0] + appData.kepuasanData.distribusi[1];
            const persen = Math.round((puasCount / total) * 100);
            appData.stats.kepuasan = persen;

            document.getElementById('stat-kepuasan').textContent = persen + '%';
            document.getElementById('total-responden').textContent = total;
            document.getElementById('badge-aduan-count').textContent = appData.aduan.length;
        }

        function saveAdminStats(e) {
            e.preventDefault();
            appData.stats.kk = parseInt(document.getElementById('edit-kk').value) || 68;
            appData.stats.jiwa = parseInt(document.getElementById('edit-jiwa').value) || 245;
            appData.stats.kas = document.getElementById('edit-kas').value;
            saveStateToStorage();
            renderStats();
            showToast("✅ Data Statistik RT 02 RW 04 berhasil diperbarui!", "success");
        }

        // ================= KEGIATAN WARGA =================
        function toggleFormKegiatan() {
            document.getElementById('form-kegiatan-box').classList.toggle('hidden');
        }

        function addNewKegiatan(e) {
            e.preventDefault();
            const newKeg = {
                id: Date.now(),
                judul: document.getElementById('keg-judul').value,
                kategori: document.getElementById('keg-kategori').value,
                waktu: document.getElementById('keg-waktu').value,
                lokasi: document.getElementById('keg-lokasi').value,
                desc: document.getElementById('keg-desc').value,
                status: "Baru"
            };
            appData.kegiatan.unshift(newKeg);
            saveStateToStorage();
            renderKegiatan();
            e.target.reset();
            toggleFormKegiatan();
            showToast("🎉 Agenda kegiatan baru berhasil ditambahkan!", "success");
        }

        function deleteKegiatan(id) {
            appData.kegiatan = appData.kegiatan.filter(k => k.id !== id);
            saveStateToStorage();
            renderKegiatan();
            showToast("🗑️ Agenda kegiatan dihapus.", "info");
        }

        function renderKegiatan() {
            const container = document.getElementById('kegiatan-list');
            container.innerHTML = appData.kegiatan.map(item => `
                <div class="bg-white comic-border rounded-2xl p-5 shadow-comic flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-2">
                            <span class="bg-comicYellow text-inkBlack text-xs font-extrabold px-2.5 py-0.5 rounded-lg comic-border">
                                ${item.kategori}
                            </span>
                            <div class="flex items-center gap-2">
                                <span class="bg-comicGreen/30 text-inkBlack text-[11px] font-bold px-2 py-0.5 rounded-full border border-inkBlack">
                                    ${item.status}
                                </span>
                                ${isAdminMode ? `<button onclick="deleteKegiatan(${item.id})" class="text-comicRed hover:scale-110 transition" title="Hapus Kegiatan"><i class="fa-solid fa-trash"></i></button>` : ''}
                            </div>
                        </div>
                        <h4 class="font-comic text-2xl tracking-wide text-inkBlack mb-2">${item.judul}</h4>
                        <p class="text-xs font-semibold text-gray-700 mb-3 leading-relaxed">${item.desc}</p>
                    </div>
                    <div class="pt-3 border-t-2 border-dashed border-gray-300 text-xs font-extrabold space-y-1">
                        <div class="flex items-center gap-2 text-comicBlue">
                            <i class="fa-regular fa-clock w-4"></i> <span>${item.waktu}</span>
                        </div>
                        <div class="flex items-center gap-2 text-comicRed">
                            <i class="fa-solid fa-location-dot w-4"></i> <span>${item.lokasi}</span>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // ================= ADUAN WARGA & UPLOAD FOTO =================
        let currentUploadedPhotoDataUrl = null;

        function previewAduanPhoto(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                // Kompres gambar ringan via canvas agar muat di localStorage
                const img = new Image();
                img.onload = function() {
                    const canvas = document.createElement('canvas');
                    const maxWidth = 500;
                    const scale = Math.min(1, maxWidth / img.width);
                    canvas.width = img.width * scale;
                    canvas.height = img.height * scale;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
                    currentUploadedPhotoDataUrl = canvas.toDataURL('image/jpeg', 0.75);

                    const previewEl = document.getElementById('aduan-preview-img');
                    previewEl.src = currentUploadedPhotoDataUrl;
                    previewEl.classList.remove('hidden');
                    document.getElementById('upload-placeholder').classList.add('hidden');
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        function submitAduan(e) {
            e.preventDefault();
            const newAduan = {
                id: Date.now(),
                nama: document.getElementById('aduan-nama').value,
                kategori: document.getElementById('aduan-kategori').value,
                isi: document.getElementById('aduan-isi').value,
                waktu: "Baru saja",
                status: "Menunggu",
                tanggapan: "Laporan diterima sistem kesekretariatan, menunggu tinjauan pengurus.",
                foto: currentUploadedPhotoDataUrl
            };

            appData.aduan.unshift(newAduan);
            try {
                saveStateToStorage();
            } catch (err) {
                // Fallback jika penyimpanan penuh
                newAduan.foto = null;
                saveStateToStorage();
            }

            e.target.reset();
            currentUploadedPhotoDataUrl = null;
            document.getElementById('aduan-preview-img').classList.add('hidden');
            document.getElementById('upload-placeholder').classList.remove('hidden');

            renderAduan();
            renderStats();
            showToast("📢 Aduan & foto Anda berhasil dipublikasikan!", "success");
        }

        function toggleStatusAduan(id) {
            const target = appData.aduan.find(a => a.id === id);
            if (!target) return;
            if (target.status === 'Menunggu') {
                target.status = 'Diproses';
                target.tanggapan = 'Pengurus RT 02 sedang menindaklanjuti di lokasi.';
            } else if (target.status === 'Diproses') {
                target.status = 'Selesai';
                target.tanggapan = 'Alhamdulillah, permasalahan telah selesai ditangani pengurus.';
            } else {
                target.status = 'Menunggu';
            }
            saveStateToStorage();
            renderAduan();
            showToast(`🔄 Status aduan diubah menjadi: ${target.status}`, "info");
        }

        function deleteAduan(id) {
            appData.aduan = appData.aduan.filter(a => a.id !== id);
            saveStateToStorage();
            renderAduan();
            renderStats();
            showToast("🗑️ Aduan dihapus oleh pengurus.", "info");
        }

        function renderAduan() {
            const container = document.getElementById('aduan-list');
            container.innerHTML = appData.aduan.map(item => {
                const badgeColor = item.status === 'Selesai' ? 'bg-comicGreen text-inkBlack' :
                                   item.status === 'Diproses' ? 'bg-comicYellow text-inkBlack' : 'bg-comicRed text-white';
                return `
                <div class="bg-white comic-border rounded-2xl p-4 shadow-comic">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
                        <div class="flex items-center gap-2">
                            <span class="font-extrabold text-sm text-inkBlack">${item.nama}</span>
                            <span class="text-[11px] font-bold text-gray-500">• ${item.waktu}</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <span class="${badgeColor} text-xs font-extrabold px-2.5 py-0.5 rounded-full comic-border">
                                ${item.status}
                            </span>
                            ${isAdminMode ? `
                                <button onclick="toggleStatusAduan(${item.id})" class="bg-comicBlue text-white text-xs font-bold px-2 py-1 rounded comic-border" title="Ubah Status">
                                    <i class="fa-solid fa-rotate"></i> Status
                                </button>
                                <button onclick="deleteAduan(${item.id})" class="bg-comicRed text-white text-xs font-bold px-2 py-1 rounded comic-border" title="Hapus">
                                    <i class="fa-solid fa-trash"></i>
                                </button>
                            ` : ''}
                        </div>
                    </div>
                    <div class="inline-block bg-gray-100 text-inkBlack text-[11px] font-bold px-2 py-0.5 rounded border border-inkBlack mb-2">
                        ${item.kategori}
                    </div>
                    <p class="text-sm font-semibold text-inkBlack mb-3">${item.isi}</p>
                    ${item.foto ? `
                        <div class="mb-3 rounded-xl overflow-hidden comic-border bg-gray-100 max-h-56 flex items-center justify-center">
                            <img src="${item.foto}" alt="Foto Bukti Aduan" class="w-full h-auto max-h-56 object-cover" onerror="this.src='https://placehold.co/400x200/FFD93D/1A1A1D?text=Foto+Terlampir'">
                        </div>
                    ` : ''}
                    <div class="bg-comicCream border-l-4 border-comicBlue p-2.5 rounded-r-lg text-xs">
                        <span class="font-extrabold text-comicBlue">Respon Pengurus:</span>
                        <span class="font-semibold text-gray-700">${item.tanggapan}</span>
                    </div>
                </div>
                `;
            }).join('');
        }

        // ================= KEPUASAN WARGA & GRAFIK (CHART.JS) =================
        let chartDemografiInstance = null;
        let chartKasInstance = null;
        let chartKepuasanOverviewInstance = null;
        let chartKepuasanDetailInstance = null;

        function submitKepuasan(e) {
            e.preventDefault();
            const aspekIdx = parseInt(document.getElementById('survey-aspek').value);
            const ratingVal = document.querySelector('input[name="rating-warga"]:checked').value;

            if (ratingVal === 'sangat_puas') {
                appData.kepuasanData.distribusi[0]++;
                appData.kepuasanData.skorAspek[aspekIdx] = Math.min(100, appData.kepuasanData.skorAspek[aspekIdx] + 1);
            } else if (ratingVal === 'puas') {
                appData.kepuasanData.distribusi[1]++;
            } else {
                appData.kepuasanData.distribusi[2]++;
                appData.kepuasanData.skorAspek[aspekIdx] = Math.max(50, appData.kepuasanData.skorAspek[aspekIdx] - 2);
            }

            saveStateToStorage();
            renderStats();
            updateCharts();
            e.target.reset();
            showToast("🌟 Terima kasih! Suara kepuasan Anda telah tercatat di grafik.", "success");
        }

        function initCharts() {
            Chart.defaults.font.family = "'Plus Jakarta Sans', sans-serif";
            Chart.defaults.font.weight = 'bold';
            Chart.defaults.color = '#1A1A1D';

            // 1. Grafik Demografi
            const ctxDemo = document.getElementById('chartDemografi').getContext('2d');
            chartDemografiInstance = new Chart(ctxDemo, {
                type: 'doughnut',
                data: {
                    labels: ['Balita & Anak', 'Remaja & Pemuda', 'Dewasa Produktif', 'Lansia'],
                    datasets: [{
                        data: [38, 52, 120, 35],
                        backgroundColor: ['#FFD93D', '#4D96FF', '#6BCB77', '#FF4B5C'],
                        borderColor: '#1A1A1D',
                        borderWidth: 2.5
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { position: 'bottom' } }
                }
            });

            // 2. Grafik Arus Kas
            const ctxKas = document.getElementById('chartKas').getContext('2d');
            chartKasInstance = new Chart(ctxKas, {
                type: 'line',
                data: {
                    labels: ['Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'],
                    datasets: [
                        {
                            label: 'Pemasukan (Juta Rp)',
                            data: [2.1, 3.4, 2.3, 2.5, 2.4, 2.8],
                            borderColor: '#1A1A1D',
                            backgroundColor: '#6BCB77',
                            borderWidth: 3,
                            pointRadius: 5,
                            tension: 0.3,
                            fill: true
                        },
                        {
                            label: 'Pengeluaran (Juta Rp)',
                            data: [1.4, 2.9, 1.2, 1.5, 1.3, 1.6],
                            borderColor: '#FF4B5C',
                            backgroundColor: 'rgba(255, 75, 92, 0.2)',
                            borderWidth: 3,
                            pointRadius: 5,
                            tension: 0.3
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { position: 'bottom' } }
                }
            });

            // 3. Grafik Kepuasan Overview (Bar Horizontal)
            const ctxKepOverview = document.getElementById('chartKepuasanOverview').getContext('2d');
            chartKepuasanOverviewInstance = new Chart(ctxKepOverview, {
                type: 'bar',
                data: {
                    labels: ['Administrasi & Surat', 'Kebersihan Lingkungan', 'Keamanan & Ronda', 'Transparansi Kas'],
                    datasets: [{
                        label: 'Tingkat Kepuasan (%)',
                        data: appData.kepuasanData.skorAspek,
                        backgroundColor: ['#4D96FF', '#6BCB77', '#FFD93D', '#FF4B5C'],
                        borderColor: '#1A1A1D',
                        borderWidth: 2.5,
                        borderRadius: 8
                    }]
                },
                options: {
                    indexAxis: 'y',
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: { x: { min: 0, max: 100 } },
                    plugins: { legend: { display: false } }
                }
            });

            // 4. Grafik Kepuasan Detail (Pie/Polar)
            const ctxKepDetail = document.getElementById('chartKepuasanDetail').getContext('2d');
            chartKepuasanDetailInstance = new Chart(ctxKepDetail, {
                type: 'pie',
                data: {
                    labels: ['Sangat Puas 🤩', 'Cukup Puas 🙂', 'Perlu Perbaikan 😕'],
                    datasets: [{
                        data: appData.kepuasanData.distribusi,
                        backgroundColor: ['#6BCB77', '#FFD93D', '#FF4B5C'],
                        borderColor: '#1A1A1D',
                        borderWidth: 2.5
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { position: 'bottom' } }
                }
            });
        }

        function updateCharts() {
            if (chartKepuasanOverviewInstance) {
                chartKepuasanOverviewInstance.data.datasets[0].data = appData.kepuasanData.skorAspek;
                chartKepuasanOverviewInstance.update();
            }
            if (chartKepuasanDetailInstance) {
                chartKepuasanDetailInstance.data.datasets[0].data = appData.kepuasanData.distribusi;
                chartKepuasanDetailInstance.update();
            }
        }

        // ================= RESUME OTOMATIS KE WHATSAPP =================
        function openWhatsAppResume() {
            const aduanSelesai = appData.aduan.filter(a => a.status === 'Selesai').length;
            const aduanProses = appData.aduan.filter(a => a.status !== 'Selesai').length;
            const agendaTerdekat = appData.kegiatan[0] ? `${appData.kegiatan[0].judul} (${appData.kegiatan[0].waktu})` : 'Belum ada agenda';

            const resumeText = 
`*LAPORAN KESEKRETARIATAN RT 02 RW 04*
_"Sehat, Makmur dan Sejahtera"_
----------------------------------------
📊 *DATA & KEUANGAN TERKINI:*
• Total Warga: ${appData.stats.kk} KK (${appData.stats.jiwa} Jiwa)
• Saldo Kas RT: *${appData.stats.kas}*
• Indeks Kepuasan Warga: *${appData.stats.kepuasan}%*

📅 *AGENDA KEGIATAN TERDEKAT:*
• ${agendaTerdekat}

📢 *STATUS ADUAN WARGA:*
• Total Aduan Masuk: ${appData.aduan.length} Laporan
• Selesai Ditangani: ${aduanSelesai} | Dalam Proses: ${aduanProses}

Mari bersama menjaga kerukunan dan kemajuan lingkungan RT 02 RW 04! 🙏✨`;

            document.getElementById('wa-resume-text').value = resumeText;
            document.getElementById('wa-direct-link').href = `https://wa.me/?text=${encodeURIComponent(resumeText)}`;
            
            document.getElementById('modal-wa-resume').classList.remove('hidden');
            document.getElementById('modal-wa-resume').classList.add('flex');
        }

        function closeWaModal() {
            document.getElementById('modal-wa-resume').classList.add('hidden');
            document.getElementById('modal-wa-resume').classList.remove('flex');
        }

        function copyWaText() {
            const textarea = document.getElementById('wa-resume-text');
            textarea.select();
            document.execCommand('copy');
            showToast("📋 Teks Resume berhasil disalin ke clipboard!", "success");
        }

        // ================= INISIALISASI AWAL =================
        window.addEventListener('DOMContentLoaded', () => {
            renderStats();
            renderKegiatan();
            renderAduan();
            initCharts();
        });
    </script>
</body>
</html>
```