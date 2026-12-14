# Peta-dana-kesehatan
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Peta Dana Usaha Kesehatan — Perencana Keuangan & Pendanaan UMKM Kesehatan</title>
  
  <!-- Google Fonts: Poppins & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Poppins:wght@500;600;700;800&display=swap" rel="stylesheet">
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Poppins', 'sans-serif'],
          },
          colors: {
            brand: {
              dark: '#6B3FA0',
              light: '#9B72D6',
              soft: '#F3E8FF',
              bg: '#F1F0F4',
              pink: '#F9A8D4',
              pinkSoft: '#FCE7F3',
              yellow: '#FDE68A',
              yellowSoft: '#FEF3C7',
            }
          },
          borderRadius: {
            'bento': '22px',
          },
          boxShadow: {
            'bento': '0 4px 24px -4px rgba(107, 63, 160, 0.07), 0 1px 4px -1px rgba(0, 0, 0, 0.03)',
            'bento-hover': '0 10px 30px -6px rgba(107, 63, 160, 0.14), 0 2px 8px -2px rgba(0, 0, 0, 0.05)',
          }
        }
      }
    }
  </script>

  <style>
    /* ==========================================================================
       VARIABEL TEMA & KUSTOMISASI DASAR
       ========================================================================== */
    :root {
      --ungu-utama: #6B3FA0;
      --ungu-cerah: #9B72D6;
      --latar-utama: #F1F0F4;
      --kartu-putih: #FFFFFF;
      --aksen-pink: #F9A8D4;
      --aksen-pink-muda: #FCE7F3;
      --aksen-kuning: #FDE68A;
      --aksen-kuning-muda: #FEF3C7;
      --teks-utama: #1F1B2E;
      --teks-sekunder: #524B68;
    }

    html {
      font-size: 16px; /* Minimal teks isi 16px sesuai ketentuan */
      scroll-behavior: smooth;
    }

    body {
      background-color: var(--latar-utama);
      color: var(--teks-utama);
      font-family: 'Inter', sans-serif;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    h1, h2, h3, h4, .font-display {
      font-family: 'Poppins', sans-serif;
    }

    /* Gradient lembut khas aplikasi */
    .bg-gradient-brand {
      background: linear-gradient(135deg, #6B3FA0 0%, #9B72D6 100%);
    }

    .bg-gradient-soft {
      background: linear-gradient(135deg, #F8F4FF 0%, #FCE7F3 55%, #FEF3C7 100%);
    }

    /* Kartu Bento */
    .bento-card {
      background-color: var(--kartu-putih);
      border-radius: 22px;
      box-shadow: 0 4px 24px -4px rgba(107, 63, 160, 0.07), 0 1px 4px -1px rgba(0, 0, 0, 0.03);
      border: 1px solid rgba(155, 114, 214, 0.12);
      transition: transform 0.22s ease, box-shadow 0.22s ease;
    }

    .bento-card-interactive:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 30px -6px rgba(107, 63, 160, 0.13), 0 4px 10px -2px rgba(0, 0, 0, 0.04);
    }

    /* Fokus keyboard yang jelas & aksesibel */
    button:focus-visible,
    input:focus-visible,
    select:focus-visible,
    textarea:focus-visible,
    a:focus-visible {
      outline: 3px solid #9B72D6;
      outline-offset: 2px;
    }

    /* Custom Scrollbar halus */
    ::-webkit-scrollbar {
      width: 7px;
      height: 7px;
    }
    ::-webkit-scrollbar-track {
      background: #F1F0F4;
    }
    ::-webkit-scrollbar-thumb {
      background: #C9B6E4;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #9B72D6;
    }

    /* Dukungan prefers-reduced-motion */
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
      }
      .bento-card-interactive:hover {
        transform: none !important;
      }
    }

    /* ==========================================================================
       PRINT STYLESHEET (@media print) UNTUK EKSPOR RINGKASAN / SIMPAN PDF
       ========================================================================== */
    @media print {
      body {
        background: #FFFFFF !important;
        color: #111827 !important;
        font-size: 12pt !important;
      }
      .no-print,
      aside,
      nav,
      #mobile-bottom-nav,
      #toast-container,
      #custom-modal,
      .btn-action {
        display: none !important;
      }
      #app-shell {
        display: block !important;
        padding: 0 !important;
        margin: 0 !important;
      }
      main {
        padding: 0 !important;
        margin: 0 !important;
        max-width: 100% !important;
      }
      #print-report-sheet {
        display: block !important;
      }
      .tab-section {
        display: none !important;
      }
      .print-box {
        border: 1px solid #D1D5DB !important;
        border-radius: 12px !important;
        padding: 14px !important;
        margin-bottom: 14px !important;
        break-inside: avoid;
      }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-purple-200 selection:text-purple-900">

  <!-- Banner Peringatan Penyimpanan (hanya muncul jika localStorage diblokir browser) -->
  <div id="storage-warning-banner" class="hidden no-print bg-amber-100 border-b border-amber-300 text-amber-950 px-4 py-2.5 text-sm flex items-center justify-center gap-2" role="alert">
    <span class="font-semibold">Info Penyimpanan:</span>
    <span>Browser membatasi penyimpanan lokal (mode privat). Perubahan tetap berjalan selama halaman ini terbuka, namun akan kembali ke awal jika halaman dimuat ulang.</span>
  </div>

  <!-- Toast Notification Container -->
  <div id="toast-container" aria-live="polite" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-[calc(100%-2rem)] pointer-events-none no-print"></div>

  <!-- Custom In-Page Confirmation & Detail Modal (Menggantikan window.alert & window.confirm) -->
  <div id="custom-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/50 backdrop-blur-xs no-print" role="dialog" aria-modal="true" aria-labelledby="modal-title">
    <div class="bg-white rounded-[24px] max-w-lg w-full p-6 sm:p-7 shadow-2xl border border-purple-100 transform transition-all">
      <div class="flex items-start justify-between gap-4 mb-3">
        <h3 id="modal-title" class="text-xl font-bold text-slate-900 font-display">Konfirmasi</h3>
        <button type="button" onclick="closeModal()" class="p-2 rounded-full text-slate-500 hover:bg-purple-50 hover:text-purple-800" aria-label="Tutup jendela">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div id="modal-body" class="text-base text-slate-700 leading-relaxed mb-6"></div>
      <div id="modal-actions" class="flex flex-wrap justify-end gap-3"></div>
    </div>
  </div>

  <!-- ========================================================================
       SHELL UTAMA APLIKASI (SIDEBAR DESKTOP + KONTEN UTAMA + BOTTOM NAV HP)
       ======================================================================== -->
  <div id="app-shell" class="flex-1 flex flex-col lg:flex-row max-w-[1440px] w-full mx-auto">

    <!-- SIDEBAR NAVIGASI (Tampil di Laptop/Desktop lg:flex) -->
    <aside class="hidden lg:flex lg:flex-col lg:w-72 lg:shrink-0 p-5 no-print">
      <div class="bento-card p-5 flex flex-col h-full sticky top-5">
        <!-- Logo & Identitas Aplikasi -->
        <div class="flex items-center gap-3.5 pb-5 mb-5 border-b border-purple-100">
          <div class="w-12 h-12 rounded-2xl bg-gradient-brand flex items-center justify-center shrink-0 shadow-md">
            <!-- SVG Logo Peta Dana Kesehatan -->
            <svg class="w-7 h-7 text-white" viewBox="0 0 32 32" fill="none">
              <rect x="4" y="6" width="24" height="20" rx="6" fill="#FCE7F3" fill-opacity="0.25"/>
              <path d="M16 10V22M10 16H22" stroke="#FDE68A" stroke-width="3.2" stroke-linecap="round"/>
              <circle cx="24" cy="9" r="3" fill="#F9A8D4"/>
            </svg>
          </div>
          <div>
            <span class="text-xs font-semibold uppercase tracking-wider text-purple-700 bg-purple-100 px-2.5 py-0.5 rounded-full">UMKM Kesehatan</span>
            <h1 class="text-lg font-bold text-slate-900 leading-tight mt-1">Peta Dana Usaha Kesehatan</h1>
          </div>
        </div>

        <!-- Menu Navigasi 8 Tab -->
        <nav aria-label="Menu Utama" class="flex-1 space-y-1.5" id="desktop-nav">
          <!-- Diisi via JavaScript agar sinkron dengan mobile nav -->
        </nav>

        <!-- Kartu Mini Ringkasan Profil di Sidebar -->
        <div class="mt-6 p-4 rounded-2xl bg-gradient-soft border border-purple-100">
          <p class="text-xs font-semibold text-purple-900 uppercase tracking-wide">Profil Aktif</p>
          <p id="sidebar-biz-name" class="text-base font-bold text-slate-900 truncate mt-0.5">Toko Sehat Sentosa</p>
          <p id="sidebar-biz-meta" class="text-sm text-slate-600 mt-0.5">Apotek & Alat Kesehatan</p>
        </div>
      </div>
    </aside>

    <!-- AREA KONTEN UTAMA -->
    <div class="flex-1 flex flex-col min-w-0 pb-24 lg:pb-8">
      
      <!-- TOPBAR / HEADER -->
      <header class="px-4 sm:px-6 lg:px-8 pt-4 sm:pt-6 pb-2 no-print">
        <div class="bento-card px-5 py-4 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
          <div class="flex items-center gap-3">
            <!-- Logo mobile -->
            <div class="lg:hidden w-11 h-11 rounded-2xl bg-gradient-brand flex items-center justify-center shrink-0">
              <svg class="w-6 h-6 text-white" viewBox="0 0 32 32" fill="none">
                <path d="M16 9V23M9 16H23" stroke="#FDE68A" stroke-width="3.2" stroke-linecap="round"/>
                <circle cx="24" cy="8" r="3" fill="#F9A8D4"/>
              </svg>
            </div>
            <div>
              <h2 id="topbar-title" class="text-xl sm:text-2xl font-bold text-slate-900">Dashboard Ringkasan</h2>
              <p id="topbar-subtitle" class="text-sm sm:text-base text-slate-600">Pantau kesiapan dana dan strategi pendanaan usaha kesehatan Anda</p>
            </div>
          </div>

          <!-- Tombol Aksi Global -->
          <div class="flex flex-wrap items-center gap-2.5">
            <button type="button" onclick="exportSummaryPrint()" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-gradient-brand text-white font-semibold text-sm sm:text-base shadow-sm hover:opacity-95 transition cursor-pointer">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"/></svg>
              <span>Ekspor Ringkasan</span>
            </button>
            <button type="button" onclick="confirmClearDemo()" class="inline-flex items-center gap-1.5 px-3.5 py-2.5 rounded-xl bg-pink-50 text-pink-900 border border-pink-200 font-medium text-sm sm:text-base hover:bg-pink-100 transition cursor-pointer">
              <span>Hapus Data Contoh</span>
            </button>
            <button type="button" onclick="confirmResetDemo()" class="inline-flex items-center gap-1.5 px-3.5 py-2.5 rounded-xl bg-amber-50 text-amber-900 border border-amber-200 font-medium text-sm sm:text-base hover:bg-amber-100 transition cursor-pointer">
              <span>Reset Data</span>
            </button>
          </div>
        </div>
      </header>

      <!-- MAIN WORKSPACE -->
      <main class="flex-1 px-4 sm:px-6 lg:px-8 py-4 space-y-6">

        <!-- ==================================================================
             TAB 1: DASHBOARD (TATA LETAK BENTO GRID)
             ================================================================== -->
        <section id="tab-dashboard" class="tab-section space-y-6" aria-label="Dashboard Ringkasan">
          
          <!-- Baris 1 Bento: Hero Banner + Metrik Utama -->
          <div class="grid grid-cols-1 md:grid-cols-12 gap-5">
            
            <!-- Kotak Hero Profil & Status (7 kolom) -->
            <div class="md:col-span-7 bento-card bg-gradient-soft p-6 sm:p-7 flex flex-col justify-between relative overflow-hidden">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 relative z-10">
                <div class="space-y-2 max-w-lg">
                  <span id="dash-stage-badge" class="inline-block px-3 py-1 rounded-full text-sm font-semibold bg-white/90 text-purple-800 shadow-xs">Tahap: Baru Mulai</span>
                  <h3 id="dash-biz-name" class="text-2xl sm:text-3xl font-bold text-slate-900">Toko Sehat Sentosa</h3>
                  <p id="dash-biz-desc" class="text-base text-slate-700">Jenis usaha: Apotek & Alat Kesehatan • Omzet saat ini: Rp 18.000.000/bulan</p>
                </div>
                <!-- Ilustrasi SVG Roket Pastel -->
                <div class="shrink-0 self-end sm:self-center">
                  <svg class="w-24 h-24 sm:w-28 sm:h-28" viewBox="0 0 120 120" fill="none" aria-hidden="true">
                    <circle cx="60" cy="60" r="52" fill="#FFFFFF" fill-opacity="0.75"/>
                    <path d="M44 82L34 94L48 90" fill="#F9A8D4"/>
                    <path d="M76 82L86 94L72 90" fill="#F9A8D4"/>
                    <path d="M60 22C75 36 80 56 76 78H44C40 56 45 36 60 22Z" fill="#9B72D6"/>
                    <path d="M60 22C67 29 71 38 73 48H47C49 38 53 29 60 22Z" fill="#6B3FA0"/>
                    <circle cx="60" cy="56" r="10" fill="#FEF3C7" stroke="#FDE68A" stroke-width="3"/>
                    <path d="M52 82C52 82 55 96 60 100C65 96 68 82 68 82H52Z" fill="#FDE68A"/>
                  </svg>
                </div>
              </div>

              <div class="mt-6 pt-4 border-t border-purple-200/60 flex flex-wrap gap-3 relative z-10">
                <button type="button" onclick="switchTab('profil')" class="px-4 py-2 rounded-xl bg-white text-purple-900 font-semibold text-sm sm:text-base shadow-xs hover:bg-purple-50 transition cursor-pointer">Ubah Profil Usaha</button>
                <button type="button" onclick="switchTab('kalkulator')" class="px-4 py-2 rounded-xl bg-purple-900 text-white font-semibold text-sm sm:text-base shadow-xs hover:bg-purple-800 transition cursor-pointer">Hitung Ulang Biaya</button>
              </div>
            </div>

            <!-- Kotak Total Kebutuhan Dana (5 kolom) -->
            <div class="md:col-span-5 bento-card bento-card-interactive p-6 sm:p-7 flex flex-col justify-between">
              <div class="flex items-start justify-between gap-3">
                <div>
                  <p class="text-sm font-semibold text-purple-800 uppercase tracking-wide">Total Kebutuhan Dana</p>
                  <p class="text-sm text-slate-500 mt-0.5">Biaya awal + cadangan 6 bulan</p>
                </div>
                <!-- Ilustrasi SVG Celengan Pastel -->
                <svg class="w-14 h-14 shrink-0" viewBox="0 0 64 64" fill="none" aria-hidden="true">
                  <rect width="64" height="64" rx="18" fill="#FCE7F3"/>
                  <ellipse cx="33" cy="35" rx="18" ry="13" fill="#F9A8D4"/>
                  <circle cx="46" cy="33" r="4" fill="#F472B6"/>
                  <rect x="28" y="19" width="10" height="3.5" rx="1.75" fill="#6B3FA0"/>
                  <circle cx="33" cy="14" r="4" fill="#FDE68A"/>
                  <rect x="23" y="45" width="4" height="6" rx="2" fill="#F472B6"/>
                  <rect x="38" y="45" width="4" height="6" rx="2" fill="#F472B6"/>
                  <circle cx="41" cy="30" r="1.5" fill="#4C1D95"/>
                </svg>
              </div>
              <div class="my-4">
                <p id="dash-total-need" class="text-2xl sm:text-3xl font-extrabold text-slate-900 font-display">Rp 0</p>
                <p id="dash-need-gap" class="text-sm sm:text-base text-slate-600 mt-1">Kekurangan dana setelah uang sendiri: <span class="font-semibold text-purple-800">Rp 0</span></p>
              </div>
              <div class="bg-purple-50 rounded-xl px-3.5 py-2.5 text-sm text-purple-950 flex justify-between items-center">
                <span>Opsi cadangan 3 bulan:</span>
                <span id="dash-need-3mo" class="font-bold">Rp 0</span>
              </div>
            </div>
          </div>

          <!-- Baris 2 Bento: Burn Rate, Runway, dan Progress Dana Cair -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
            
            <!-- Burn Rate Bulanan -->
            <div class="bento-card bento-card-interactive p-6 flex flex-col justify-between">
              <div class="flex items-center justify-between gap-3">
                <div>
                  <p class="text-sm font-semibold text-slate-500 uppercase tracking-wide">Burn Rate Bulanan</p>
                  <p class="text-sm text-slate-500">Biaya rutin setiap bulan</p>
                </div>
                <!-- SVG Grafik Naik / Pengeluaran -->
                <svg class="w-12 h-12 shrink-0" viewBox="0 0 48 48" fill="none" aria-hidden="true">
                  <rect width="48" height="48" rx="14" fill="#FEF3C7"/>
                  <rect x="11" y="25" width="6" height="12" rx="3" fill="#9B72D6"/>
                  <rect x="21" y="19" width="6" height="18" rx="3" fill="#6B3FA0"/>
                  <rect x="31" y="13" width="6" height="24" rx="3" fill="#F472B6"/>
                </svg>
              </div>
              <p id="dash-burn-rate" class="text-2xl font-bold text-slate-900 mt-4 font-display">Rp 0</p>
              <p class="text-sm text-slate-600 mt-1">Pastikan pendapatan bulanan melampaui angka ini agar arus kas sehat.</p>
            </div>

            <!-- Runway -->
            <div class="bento-card bento-card-interactive p-6 flex flex-col justify-between">
              <div class="flex items-center justify-between gap-3">
                <div>
                  <p class="text-sm font-semibold text-slate-500 uppercase tracking-wide">Ketahanan Kas (Runway)</p>
                  <p class="text-sm text-slate-500">Jika belum ada pemasukan</p>
                </div>
                <!-- SVG Timbangan Pastel -->
                <svg class="w-12 h-12 shrink-0" viewBox="0 0 48 48" fill="none" aria-hidden="true">
                  <rect width="48" height="48" rx="14" fill="#F3E8FF"/>
                  <path d="M24 11V37M16 37H32" stroke="#6B3FA0" stroke-width="2.8" stroke-linecap="round"/>
                  <path d="M13 18H35" stroke="#9B72D6" stroke-width="2.8" stroke-linecap="round"/>
                  <path d="M13 18L9 27H17L13 18Z" fill="#F9A8D4"/>
                  <path d="M35 18L31 27H39L35 18Z" fill="#FDE68A"/>
                </svg>
              </div>
              <div class="mt-4 flex items-baseline gap-2">
                <p id="dash-runway" class="text-2xl sm:text-3xl font-bold text-purple-800 font-display">0 Bulan</p>
                <span id="dash-runway-status" class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-900">Perlu perhatian</span>
              </div>
              <p id="dash-cash-on-hand" class="text-sm text-slate-600 mt-1">Dari uang dimiliki saat ini: Rp 0</p>
            </div>

            <!-- Progress Dana Cair vs Target -->
            <div class="bento-card bento-card-interactive p-6 flex flex-col justify-between">
              <div class="flex items-center justify-between gap-3">
                <div>
                  <p class="text-sm font-semibold text-slate-500 uppercase tracking-wide">Dana Cair vs Target</p>
                  <p class="text-sm text-slate-500">Dari Pelacak Dana</p>
                </div>
                <!-- SVG Piala Pastel -->
                <svg class="w-12 h-12 shrink-0" viewBox="0 0 48 48" fill="none" aria-hidden="true">
                  <rect width="48" height="48" rx="14" fill="#FCE7F3"/>
                  <path d="M16 13H32V21C32 25.4183 28.4183 29 24 29C19.5817 29 16 25.4183 16 21V13Z" fill="#FDE68A" stroke="#F59E0B" stroke-width="2"/>
                  <path d="M24 29V35M18 35H30" stroke="#6B3FA0" stroke-width="2.8" stroke-linecap="round"/>
                </svg>
              </div>
              <div class="mt-4">
                <div class="flex justify-between text-sm font-semibold mb-1.5">
                  <span id="dash-raised-amount" class="text-slate-900">Rp 0</span>
                  <span id="dash-raised-pct" class="text-purple-800">0%</span>
                </div>
                <div class="w-full h-3.5 bg-purple-100 rounded-full overflow-hidden">
                  <div id="dash-raised-bar" class="h-full bg-gradient-brand rounded-full transition-all duration-300" style="width: 0%"></div>
                </div>
              </div>
              <button type="button" onclick="switchTab('pelacak')" class="text-sm font-semibold text-purple-800 hover:text-purple-950 mt-2 text-left cursor-pointer">Buka papan Pelacak Dana &rarr;</button>
            </div>
          </div>

          <!-- Baris 3 Bento: Rekomendasi Utama #1 & Tugas Persiapan -->
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
            
            <!-- Rekomendasi Sumber Dana Utama (#1) -->
            <div class="lg:col-span-6 bento-card p-6 sm:p-7 flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between gap-3 mb-4">
                  <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-sm font-semibold bg-amber-100 text-amber-950">
                    Peringkat #1 Paling Cocok
                  </span>
                  <!-- SVG Gedung Bank Pastel -->
                  <svg class="w-12 h-12 shrink-0" viewBox="0 0 48 48" fill="none" aria-hidden="true">
                    <rect width="48" height="48" rx="14" fill="#F3E8FF"/>
                    <path d="M24 10L38 18H10L24 10Z" fill="#9B72D6"/>
                    <rect x="14" y="20" width="4" height="13" rx="1.5" fill="#6B3FA0"/>
                    <rect x="22" y="20" width="4" height="13" rx="1.5" fill="#6B3FA0"/>
                    <rect x="30" y="20" width="4" height="13" rx="1.5" fill="#6B3FA0"/>
                    <rect x="10" y="34" width="28" height="4" rx="2" fill="#F9A8D4"/>
                  </svg>
                </div>
                <h3 id="dash-top-rec-title" class="text-xl sm:text-2xl font-bold text-slate-900">Dana Pribadi & Tabungan</h3>
                <p id="dash-top-rec-reason" class="text-base text-slate-700 mt-2 leading-relaxed">Cocok untuk memulai usaha tanpa beban cicilan bunga dan tetap memegang kendali penuh atas usaha Anda.</p>
              </div>
              <div class="mt-6 pt-4 border-t border-slate-100 flex flex-wrap items-center justify-between gap-3">
                <span id="dash-top-rec-score" class="text-sm font-semibold text-purple-800">Skor Kecocokan: 92/100</span>
                <button type="button" onclick="switchTab('rekomendasi')" class="px-4 py-2 rounded-xl bg-purple-100 text-purple-900 font-semibold text-sm sm:text-base hover:bg-purple-200 transition cursor-pointer">Lihat Semua 15 Sumber Dana</button>
              </div>
            </div>

            <!-- Tugas Persiapan yang Belum Selesai -->
            <div class="lg:col-span-6 bento-card p-6 sm:p-7 flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between gap-3 mb-4">
                  <div>
                    <h3 class="text-xl font-bold text-slate-900">Checklist Persiapan Pendanaan</h3>
                    <p id="dash-checklist-summary" class="text-sm text-slate-600">0 dari 7 tugas selesai</p>
                  </div>
                  <!-- SVG Lampu Ide Pastel -->
                  <svg class="w-12 h-12 shrink-0" viewBox="0 0 48 48" fill="none" aria-hidden="true">
                    <rect width="48" height="48" rx="14" fill="#FEF3C7"/>
                    <path d="M24 11C18.477 11 14 15.477 14 21C14 24.65 15.96 27.84 18.89 29.59C19.56 29.99 20 30.7 20 31.48V33H28V31.48C28 30.7 28.44 29.99 29.11 29.59C32.04 27.84 34 24.65 34 21C34 15.477 29.523 11 24 11Z" fill="#FDE68A" stroke="#F59E0B" stroke-width="2"/>
                    <rect x="20" y="35" width="8" height="3" rx="1.5" fill="#6B3FA0"/>
                  </svg>
                </div>
                <ul id="dash-pending-tasks" class="space-y-2.5 text-base">
                  <!-- Diisi via JS -->
                </ul>
              </div>
              <div class="mt-5 pt-4 border-t border-slate-100 flex justify-end">
                <button type="button" onclick="switchTab('persiapan')" class="px-4 py-2 rounded-xl bg-pink-100 text-pink-950 font-semibold text-sm sm:text-base hover:bg-pink-200 transition cursor-pointer">Lengkapi Dokumen & Elevator Pitch &rarr;</button>
              </div>
            </div>

          </div>
        </section>

        <!-- ==================================================================
             TAB 2: PROFIL USAHA
             ================================================================== -->
        <section id="tab-profil" class="tab-section hidden space-y-6" aria-label="Profil Usaha Kesehatan">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            
            <!-- Form Profil Usaha (8 kolom) -->
            <div class="lg:col-span-8 bento-card p-6 sm:p-8">
              <div class="flex items-center gap-4 pb-5 mb-6 border-b border-purple-100">
                <!-- Ilustrasi SVG Balok Mainan / Fondasi Usaha -->
                <svg class="w-14 h-14 shrink-0" viewBox="0 0 64 64" fill="none" aria-hidden="true">
                  <rect width="64" height="64" rx="18" fill="#F3E8FF"/>
                  <rect x="14" y="34" width="16" height="16" rx="4" fill="#9B72D6"/>
                  <rect x="34" y="34" width="16" height="16" rx="4" fill="#F9A8D4"/>
                  <rect x="24" y="15" width="16" height="16" rx="4" fill="#FDE68A"/>
                </svg>
                <div>
                  <h3 class="text-xl sm:text-2xl font-bold text-slate-900">Data Profil Usaha Kesehatan</h3>
                  <p class="text-base text-slate-600">Data ini otomatis digunakan untuk menyusun skor rekomendasi sumber dana yang paling sesuai.</p>
                </div>
              </div>

              <form id="profile-form" class="grid grid-cols-1 sm:grid-cols-2 gap-5" onsubmit="event.preventDefault();">
                
                <!-- Nama Usaha -->
                <div class="sm:col-span-2">
                  <label for="prof-name" class="block text-base font-semibold text-slate-800 mb-1.5">Nama Usaha</label>
                  <input type="text" id="prof-name" placeholder="Contoh: Apotek Sehat Keluarga / Klinik Pratama Harapan" class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-base focus:border-purple-600" oninput="updateProfileField('name', this.value)" />
                </div>

                <!-- Jenis Usaha -->
                <div>
                  <label for="prof-type" class="block text-base font-semibold text-slate-800 mb-1.5">Jenis Usaha Kesehatan</label>
                  <select id="prof-type" class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-base focus:border-purple-600" onchange="updateProfileField('type', this.value)">
                    <option value="Apotek & Alat Kesehatan">Apotek & Alat Kesehatan</option>
                    <option value="Apotek">Apotek</option>
                    <option value="Toko Herbal & Jamu Modern">Toko Herbal & Jamu Modern</option>
                    <option value="Toko Alat Kesehatan">Toko Alat Kesehatan</option>
                    <option value="Klinik Kecil / Praktik Bersama">Klinik Kecil / Praktik Bersama</option>
                    <option value="Lainnya (Bidang Kesehatan)">Lainnya (Bidang Kesehatan)</option>
                  </select>
                </div>

                <!-- Tahap Usaha -->
                <div>
                  <label for="prof-stage" class="block text-base font-semibold text-slate-800 mb-1.5">Tahap Usaha Saat Ini</label>
                  <select id="prof-stage" class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-base focus:border-purple-600" onchange="updateProfileField('stage', this.value)">
                    <option value="baru">Baru mulai (persiapan / < 6 bulan)</option>
                    <option value="berjalan">Sudah berjalan (> 6 bulan beroperasi)</option>
                  </select>
                </div>

                <!-- Omzet per bulan -->
                <div>
                  <label for="prof-revenue" class="block text-base font-semibold text-slate-800 mb-1.5">Rata-rata Omzet per Bulan (Rp)</label>
                  <input type="number" min="0" step="100000" id="prof-revenue" placeholder="Contoh: 18000000" class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-base focus:border-purple-600" oninput="updateProfileNumber('monthlyRevenue', this.value)" />
                  <p id="prof-revenue-formatted" class="text-sm text-purple-800 font-medium mt-1">Rp 0</p>
                </div>

                <!-- Kondisi Arus Kas -->
                <div>
                  <label for="prof-cashflow" class="block text-base font-semibold text-slate-800 mb-1.5">Kondisi Arus Kas (Uang Masuk vs Keluar)</label>
                  <select id="prof-cashflow" class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-base focus:border-purple-600" onchange="updateProfileField('cashFlow', this.value)">
                    <option value="kuat">Kuat (rutin untung & stabil tiap bulan)</option>
                    <option value="cukup">Cukup (impas atau untung tipis)</option>
                    <option value="lemah">Lemah (belum ada pemasukan / masih defisit)</option>
                  </select>
                </div>

                <!-- Bersedia melepas sebagian kepemilikan -->
                <div>
                  <label for="prof-equity" class="block text-base font-semibold text-slate-800 mb-1.5">Bersedia Melepas Sebagian Kepemilikan?</label>
                  <select id="prof-equity" class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-base focus:border-purple-600" onchange="updateProfileField('willingEquity', this.value)">
                    <option value="tidak">Tidak (ingin 100% milik sendiri)</option>
                    <option value="ya">Ya (siap berbagi saham dengan investor)</option>
                  </select>
                </div>

                <!-- Punya aset untuk jaminan -->
                <div>
                  <label for="prof-collateral" class="block text-base font-semibold text-slate-800 mb-1.5">Punya Aset untuk Jaminan (Agunan)?</label>
                  <select id="prof-collateral" class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-base focus:border-purple-600" onchange="updateProfileField('hasCollateral', this.value)">
                    <option value="tidak">Tidak ada aset jaminan</option>
                    <option value="ada">Ada (sertifikat tanah/bangunan, BPKB, dll)</option>
                  </select>
                </div>

                <!-- Seberapa cepat dana dibutuhkan -->
                <div class="sm:col-span-2">
                  <label for="prof-urgency" class="block text-base font-semibold text-slate-800 mb-1.5">Seberapa Cepat Dana Dibutuhkan?</label>
                  <select id="prof-urgency" class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-base focus:border-purple-600" onchange="updateProfileField('urgency', this.value)">
                    <option value="cepat">Sangat mendesak (kurang dari 1 bulan)</option>
                    <option value="sedang">Sedang (1 – 3 bulan ke depan)</option>
                    <option value="santai">Terencana / santai (lebih dari 3 bulan)</option>
                  </select>
                </div>
              </form>
            </div>

            <!-- Kartu Panduan Singkat (4 kolom) -->
            <div class="lg:col-span-4 space-y-5">
              <div class="bento-card bg-gradient-soft p-6">
                <h4 class="text-lg font-bold text-slate-900 mb-2">Mengapa Profil Ini Penting?</h4>
                <ul class="space-y-3 text-base text-slate-700">
                  <li class="flex items-start gap-2.5">
                    <span class="w-6 h-6 rounded-full bg-purple-700 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">1</span>
                    <span><strong>Tahap & Arus Kas:</strong> Bank umumnya meminta bukti arus kas positif, sedangkan usaha baru lebih cocok memakai dana sendiri atau bootstrapping.</span>
                  </li>
                  <li class="flex items-start gap-2.5">
                    <span class="w-6 h-6 rounded-full bg-pink-600 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">2</span>
                    <span><strong>Kepemilikan:</strong> Jika tidak mau berbagi kendali keputusan apotek/klinik, sistem akan menurunkan prioritas investor ekuitas.</span>
                  </li>
                  <li class="flex items-start gap-2.5">
                    <span class="w-6 h-6 rounded-full bg-amber-600 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">3</span>
                    <span><strong>Jaminan:</strong> Tanpa agunan besar, skema seperti KUR Mikro, kredit vendor alat kesehatan, atau leasing menjadi opsi realistis.</span>
                  </li>
                </ul>
                <button type="button" onclick="switchTab('rekomendasi')" class="mt-6 w-full py-3 px-4 rounded-xl bg-gradient-brand text-white font-semibold text-base shadow-sm hover:opacity-95 transition cursor-pointer">
                  Lihat Hasil Rekomendasi Dana &rarr;
                </button>
              </div>
            </div>
          </div>
        </section>

        <!-- ==================================================================
             TAB 3: KALKULATOR KEBUTUHAN DANA
             ================================================================== -->
        <section id="tab-kalkulator" class="tab-section hidden space-y-6" aria-label="Kalkulator Kebutuhan Dana">
          
          <!-- Ringkasan Hasil Perhitungan (Bento Cards) -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <div class="bento-card p-5">
              <p class="text-sm font-semibold text-slate-500">Total Biaya Awal (Sekali Bayar)</p>
              <p id="calc-total-startup" class="text-xl sm:text-2xl font-bold text-slate-900 mt-1 font-display">Rp 0</p>
            </div>
            <div class="bento-card p-5">
              <p class="text-sm font-semibold text-slate-500">Biaya Bulanan (Burn Rate)</p>
              <p id="calc-total-monthly" class="text-xl sm:text-2xl font-bold text-purple-800 mt-1 font-display">Rp 0</p>
            </div>
            <div class="bento-card p-5 bg-amber-50/70 border-amber-200">
              <p class="text-sm font-semibold text-amber-900">Cadangan 3 Bln / 6 Bln</p>
              <p id="calc-reserves" class="text-lg sm:text-xl font-bold text-slate-900 mt-1 font-display">Rp 0 / Rp 0</p>
            </div>
            <div class="bento-card p-5 bg-gradient-brand text-white">
              <p class="text-sm font-semibold text-purple-100">Total Kebutuhan Disarankan</p>
              <p id="calc-grand-total" class="text-xl sm:text-2xl font-extrabold mt-1 font-display">Rp 0</p>
              <p class="text-xs text-purple-100 mt-0.5">Biaya awal + cadangan 6 bulan</p>
            </div>
          </div>

          <!-- Uang yang Sudah Dimiliki & Perhitungan Runway -->
          <div class="bento-card p-6 grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
            <div class="lg:col-span-6">
              <label for="calc-cash-owned" class="block text-base font-bold text-slate-900 mb-1">Uang / Modal Tunai yang Sudah Dimiliki Saat Ini (Rp)</label>
              <p class="text-sm text-slate-600 mb-3">Masukkan saldo tabungan usaha atau modal pribadi yang sudah siap dipakai.</p>
              <input type="number" min="0" step="500000" id="calc-cash-owned" placeholder="Contoh: 25000000" class="w-full px-4 py-3 rounded-xl border border-slate-300 text-base font-semibold text-slate-900" oninput="updateCashOwned(this.value)" />
              <p id="calc-cash-owned-fmt" class="text-sm font-semibold text-purple-800 mt-1">Rp 0</p>
            </div>
            <div class="lg:col-span-6 bg-purple-50/80 rounded-2xl p-5 border border-purple-100 space-y-2">
              <div class="flex items-center justify-between">
                <span class="text-base font-semibold text-slate-800">Ketahanan Kas (Runway):</span>
                <span id="calc-runway-months" class="text-xl font-extrabold text-purple-900 font-display">0 Bulan</span>
              </div>
              <p id="calc-runway-explain" class="text-sm text-slate-700">Jika belum ada pemasukan sama sekali, uang yang dimiliki saat ini cukup menutup biaya operasional bulanan selama 0 bulan.</p>
              <div class="pt-2 border-t border-purple-200/70 flex items-center justify-between">
                <span class="text-base font-semibold text-slate-800">Kekurangan Dana (Target 6 Bln):</span>
                <span id="calc-shortfall" class="text-lg font-bold text-pink-700">Rp 0</span>
              </div>
            </div>
          </div>

          <!-- Dua Tabel Dinamis Biaya -->
          <div class="grid grid-cols-1 xl:grid-cols-2 gap-6">
            
            <!-- Tabel A: Biaya Awal Sekali Bayar -->
            <div class="bento-card p-6 flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between gap-3 mb-4">
                  <div>
                    <h3 class="text-lg sm:text-xl font-bold text-slate-900">A. Biaya Awal Sekali Bayar</h3>
                    <p class="text-sm text-slate-600">Pengeluaran persiapan sebelum buka atau ekspansi</p>
                  </div>
                  <button type="button" onclick="addCostRow('startup')" class="px-3.5 py-2 rounded-xl bg-purple-100 text-purple-900 font-semibold text-sm hover:bg-purple-200 transition cursor-pointer shrink-0">+ Tambah Baris</button>
                </div>
                <div class="overflow-x-auto">
                  <table class="w-full text-left border-collapse">
                    <thead>
                      <tr class="border-b border-slate-200 text-sm text-slate-600">
                        <th class="py-2.5 pr-2 font-semibold">Pos Biaya</th>
                        <th class="py-2.5 px-2 font-semibold w-44">Nominal (Rp)</th>
                        <th class="py-2.5 pl-2 font-semibold w-12 text-center">Hapus</th>
                      </tr>
                    </thead>
                    <tbody id="startup-cost-tbody" class="divide-y divide-slate-100 text-base">
                      <!-- Diisi via JS -->
                    </tbody>
                  </table>
                </div>
              </div>
              <div class="mt-4 pt-3 border-t border-slate-200 flex justify-between items-center font-bold text-base">
                <span>Subtotal Biaya Awal</span>
                <span id="table-startup-subtotal" class="text-purple-900">Rp 0</span>
              </div>
            </div>

            <!-- Tabel B: Biaya Bulanan (Burn Rate) -->
            <div class="bento-card p-6 flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between gap-3 mb-4">
                  <div>
                    <h3 class="text-lg sm:text-xl font-bold text-slate-900">B. Biaya Operasional Bulanan</h3>
                    <p class="text-sm text-slate-600">Pengeluaran rutin tiap bulan (burn rate)</p>
                  </div>
                  <button type="button" onclick="addCostRow('monthly')" class="px-3.5 py-2 rounded-xl bg-pink-100 text-pink-950 font-semibold text-sm hover:bg-pink-200 transition cursor-pointer shrink-0">+ Tambah Baris</button>
                </div>
                <div class="overflow-x-auto">
                  <table class="w-full text-left border-collapse">
                    <thead>
                      <tr class="border-b border-slate-200 text-sm text-slate-600">
                        <th class="py-2.5 pr-2 font-semibold">Pos Biaya Rutin</th>
                        <th class="py-2.5 px-2 font-semibold w-44">Nominal / Bln (Rp)</th>
                        <th class="py-2.5 pl-2 font-semibold w-12 text-center">Hapus</th>
                      </tr>
                    </thead>
                    <tbody id="monthly-cost-tbody" class="divide-y divide-slate-100 text-base">
                      <!-- Diisi via JS -->
                    </tbody>
                  </table>
                </div>
              </div>
              <div class="mt-4 pt-3 border-t border-slate-200 flex justify-between items-center font-bold text-base">
                <span>Subtotal Biaya Bulanan</span>
                <span id="table-monthly-subtotal" class="text-pink-800">Rp 0</span>
              </div>
            </div>

          </div>
        </section>

        <!-- ==================================================================
             TAB 4: REKOMENDASI SUMBER DANA (15 SUMBER OTOMATIS)
             ================================================================== -->
        <section id="tab-rekomendasi" class="tab-section hidden space-y-6" aria-label="Rekomendasi Sumber Dana">
          
          <!-- Header Penjelasan -->
          <div class="bento-card bg-gradient-soft p-6 flex flex-col md:flex-row md:items-center justify-between gap-4">
            <div>
              <h3 class="text-xl sm:text-2xl font-bold text-slate-900">Peringkat Rekomendasi Sumber Dana</h3>
              <p class="text-base text-slate-700 mt-1">Dihitung otomatis dari profil usaha dan kebutuhan dana Anda (tanpa perlu mengisi kuis ulang). Klik <strong>Tambahkan ke Pelacak</strong> untuk mulai menindaklanjuti.</p>
            </div>
            <div class="shrink-0 bg-white/90 px-4 py-3 rounded-2xl border border-purple-100 text-sm">
              <p class="text-slate-500">Target Kekurangan Dana:</p>
              <p id="rec-target-gap" class="text-lg font-bold text-purple-900">Rp 0</p>
            </div>
          </div>

          <!-- Top 3 Highlight Bento Cards -->
          <div>
            <h4 class="text-lg font-bold text-slate-800 mb-3">3 Pilihan Paling Disarankan Untuk Anda</h4>
            <div id="top-3-recommendations" class="grid grid-cols-1 lg:grid-cols-3 gap-5">
              <!-- Diisi via JS -->
            </div>
          </div>

          <!-- Semua 15 Sumber Dana -->
          <div>
            <h4 class="text-lg font-bold text-slate-800 mb-3">Daftar Lengkap 15 Sumber Dana (Urut Skor Tertinggi)</h4>
            <div id="all-15-recommendations" class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <!-- Diisi via JS -->
            </div>
          </div>
        </section>

        <!-- ==================================================================
             TAB 5: SIMULASI PENDANAAN & PENGHEMATAN
             ================================================================== -->
        <section id="tab-simulasi" class="tab-section hidden space-y-6" aria-label="Simulasi Pendanaan">
          
          <!-- A. Simulasi Pinjaman -->
          <div class="bento-card p-6 sm:p-7">
            <div class="flex items-center gap-3 mb-5">
              <span class="w-10 h-10 rounded-2xl bg-purple-100 text-purple-900 font-bold flex items-center justify-center text-lg">A</span>
              <div>
                <h3 class="text-xl font-bold text-slate-900">Simulasi Pinjaman (Bank / KUR / P2P)</h3>
                <p class="text-sm text-slate-600">Hitung beban cicilan bulanan dan bandingkan dengan omzet usaha Anda</p>
              </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
              <!-- Input Pinjaman -->
              <div class="lg:col-span-5 space-y-4">
                <div>
                  <label for="sim-loan-amount" class="block text-base font-semibold text-slate-800 mb-1">Jumlah Pinjaman (Rp)</label>
                  <input type="number" min="0" step="1000000" id="sim-loan-amount" placeholder="Contoh: 50000000" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-base" oninput="updateSimLoan('amount', this.value)" />
                  <p id="sim-loan-amount-fmt" class="text-sm text-purple-800 font-medium mt-0.5">Rp 0</p>
                </div>
                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label for="sim-loan-rate" class="block text-base font-semibold text-slate-800 mb-1">Bunga / Tahun (%)</label>
                    <input type="number" min="0" max="100" step="0.5" id="sim-loan-rate" placeholder="Contoh: 6" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-base" oninput="updateSimLoan('rate', this.value)" />
                    <p class="text-xs text-slate-500 mt-0.5">KUR sekitar 6%–9%/thn</p>
                  </div>
                  <div>
                    <label for="sim-loan-months" class="block text-base font-semibold text-slate-800 mb-1">Lama Cicilan (Bln)</label>
                    <input type="number" min="1" max="120" step="1" id="sim-loan-months" placeholder="Contoh: 24" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-base" oninput="updateSimLoan('months', this.value)" />
                    <p class="text-xs text-slate-500 mt-0.5">12, 24, atau 36 bulan</p>
                  </div>
                </div>
              </div>

              <!-- Output & Grafik Pinjaman -->
              <div class="lg:col-span-7 bg-slate-50 rounded-2xl p-5 border border-slate-200/80 space-y-4">
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                  <div class="bg-white p-3.5 rounded-xl border border-purple-100">
                    <p class="text-xs font-semibold text-slate-500">Cicilan per Bulan</p>
                    <p id="sim-loan-monthly" class="text-lg font-extrabold text-purple-900 mt-0.5">Rp 0</p>
                  </div>
                  <div class="bg-white p-3.5 rounded-xl border border-slate-200">
                    <p class="text-xs font-semibold text-slate-500">Total Bunga</p>
                    <p id="sim-loan-interest" class="text-lg font-bold text-pink-700 mt-0.5">Rp 0</p>
                  </div>
                  <div class="bg-white p-3.5 rounded-xl border border-slate-200">
                    <p class="text-xs font-semibold text-slate-500">Total Dibayar</p>
                    <p id="sim-loan-total" class="text-lg font-bold text-slate-900 mt-0.5">Rp 0</p>
                  </div>
                </div>

                <!-- Grafik Batang Sederhana Pokok vs Bunga -->
                <div>
                  <div class="flex justify-between text-xs font-semibold text-slate-600 mb-1">
                    <span id="sim-loan-principal-label">Pokok Pinjaman (0%)</span>
                    <span id="sim-loan-interest-label">Total Bunga (0%)</span>
                  </div>
                  <div class="w-full h-5 rounded-full bg-pink-200 overflow-hidden flex">
                    <div id="sim-loan-bar-principal" class="h-full bg-purple-700 transition-all duration-300" style="width: 80%"></div>
                  </div>
                </div>

                <!-- Peringatan Rasio Cicilan vs 30% Omzet -->
                <div id="sim-loan-warning" class="p-4 rounded-xl text-sm font-medium">
                  <!-- Diisi via JS -->
                </div>
              </div>
            </div>
          </div>

          <!-- B. Simulasi Pendanaan Investor (Ekuitas) -->
          <div class="bento-card p-6 sm:p-7">
            <div class="flex items-center gap-3 mb-5">
              <span class="w-10 h-10 rounded-2xl bg-pink-100 text-pink-900 font-bold flex items-center justify-center text-lg">B</span>
              <div>
                <h3 class="text-xl font-bold text-slate-900">Simulasi Pendanaan Investor (Bagi Saham / Ekuitas)</h3>
                <p class="text-sm text-slate-600">Hitung berapa persen kepemilikan usaha yang dilepas saat menerima dana investor</p>
              </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
              <div class="lg:col-span-5 space-y-4">
                <div>
                  <label for="sim-inv-amount" class="block text-base font-semibold text-slate-800 mb-1">Jumlah Dana dari Investor (Rp)</label>
                  <input type="number" min="0" step="1000000" id="sim-inv-amount" placeholder="Contoh: 100000000" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-base" oninput="updateSimInvestor('amount', this.value)" />
                  <p id="sim-inv-amount-fmt" class="text-sm text-purple-800 font-medium mt-0.5">Rp 0</p>
                </div>
                <div>
                  <label for="sim-inv-valuation" class="block text-base font-semibold text-slate-800 mb-1">Nilai Usaha Sebelum Investasi / Pre-Money (Rp)</label>
                  <input type="number" min="0" step="5000000" id="sim-inv-valuation" placeholder="Contoh: 400000000" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-base" oninput="updateSimInvestor('valuation', this.value)" />
                  <p id="sim-inv-valuation-fmt" class="text-sm text-purple-800 font-medium mt-0.5">Rp 0</p>
                </div>
              </div>

              <div class="lg:col-span-7 bg-slate-50 rounded-2xl p-5 border border-slate-200/80 flex flex-col sm:flex-row items-center gap-6">
                <!-- Grafik Donat SVG Kepemilikan -->
                <div class="shrink-0 relative w-36 h-36 flex items-center justify-center">
                  <svg class="w-36 h-36 -rotate-90" viewBox="0 0 120 120">
                    <circle cx="60" cy="60" r="46" fill="none" stroke="#F9A8D4" stroke-width="18"/>
                    <circle id="sim-inv-donut" cx="60" cy="60" r="46" fill="none" stroke="#6B3FA0" stroke-width="18" stroke-dasharray="289" stroke-dashoffset="58" stroke-linecap="round"/>
                  </svg>
                  <div class="absolute text-center">
                    <p id="sim-inv-founder-center" class="text-lg font-extrabold text-slate-900">80%</p>
                    <p class="text-xs text-slate-500">Pendiri</p>
                  </div>
                </div>

                <div class="flex-1 space-y-3 w-full">
                  <div class="flex items-center justify-between p-3 rounded-xl bg-white border border-purple-100">
                    <div class="flex items-center gap-2">
                      <span class="w-3.5 h-3.5 rounded-full bg-purple-700"></span>
                      <span class="text-sm font-semibold text-slate-700">Sisa Kepemilikan Pendiri</span>
                    </div>
                    <span id="sim-inv-founder-pct" class="text-lg font-extrabold text-purple-900">0%</span>
                  </div>
                  <div class="flex items-center justify-between p-3 rounded-xl bg-white border border-pink-100">
                    <div class="flex items-center gap-2">
                      <span class="w-3.5 h-3.5 rounded-full bg-pink-400"></span>
                      <span class="text-sm font-semibold text-slate-700">Kepemilikan Dilepas ke Investor</span>
                    </div>
                    <span id="sim-inv-investor-pct" class="text-lg font-extrabold text-pink-700">0%</span>
                  </div>
                  <p id="sim-inv-post-val" class="text-sm text-slate-600">Total nilai usaha setelah dana masuk (Post-Money): <strong>Rp 0</strong></p>
                </div>
              </div>
            </div>
          </div>

          <!-- C. Simulasi Bootstrapping (Penghematan Biaya) -->
          <div class="bento-card p-6 sm:p-7">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
              <div class="flex items-center gap-3">
                <span class="w-10 h-10 rounded-2xl bg-amber-100 text-amber-900 font-bold flex items-center justify-center text-lg">C</span>
                <div>
                  <h3 class="text-xl font-bold text-slate-900">Simulasi Bootstrapping (Hemat Modal Sendiri)</h3>
                  <p class="text-sm text-slate-600">Centang atau isi strategi penghematan bulanan untuk mengurangi ketergantungan pada dana luar</p>
                </div>
              </div>
              <div class="bg-amber-50 border border-amber-200 px-4 py-2.5 rounded-2xl text-right">
                <p class="text-xs font-semibold text-amber-900">Total Penghematan Setahun (12 Bln)</p>
                <p id="sim-boot-annual" class="text-xl font-extrabold text-slate-900 font-display">Rp 0</p>
              </div>
            </div>

            <div id="bootstrapping-list" class="grid grid-cols-1 md:grid-cols-2 gap-3.5">
              <!-- Diisi via JS -->
            </div>

            <div class="mt-5 p-4 rounded-2xl bg-purple-50 border border-purple-100 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <span class="text-base font-medium text-slate-800">Penghematan per bulan dari strategi terpilih:</span>
              <span id="sim-boot-monthly" class="text-lg font-bold text-purple-900">Rp 0 / bulan</span>
            </div>
          </div>
        </section>

        <!-- ==================================================================
             TAB 6: PELACAK DANA (PAPAN KANBAN)
             ================================================================== -->
        <section id="tab-pelacak" class="tab-section hidden space-y-6" aria-label="Pelacak Dana Kanban">
          
          <!-- Progress Bar Dana Cair vs Total Kebutuhan -->
          <div class="bento-card p-6 bg-gradient-soft">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="text-xl font-bold text-slate-900">Progres Penggalangan Dana</h3>
                <p class="text-sm text-slate-700">Membandingkan total nominal kartu di kolom <strong>Cair</strong> dengan <strong>Total Kebutuhan Dana</strong> Anda</p>
              </div>
              <div class="text-left sm:text-right">
                <span id="tracker-progress-text" class="text-lg font-extrabold text-purple-900">Rp 0 / Rp 0</span>
                <span id="tracker-progress-pct" class="ml-2 px-2.5 py-0.5 rounded-full text-sm font-bold bg-white text-purple-900">0%</span>
              </div>
            </div>
            <div class="w-full h-4 bg-white/80 rounded-full overflow-hidden border border-purple-200/70">
              <div id="tracker-progress-bar" class="h-full bg-gradient-brand rounded-full transition-all duration-300" style="width: 0%"></div>
            </div>
          </div>

          <!-- Form Tambah Kartu Pelacak Baru -->
          <div class="bento-card p-5 sm:p-6">
            <h4 class="text-lg font-bold text-slate-900 mb-3">Tambah Target Sumber Dana Baru</h4>
            <form id="tracker-add-form" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-3" onsubmit="handleAddTrackerCard(event)">
              <div class="lg:col-span-2">
                <label for="trk-source" class="block text-xs font-semibold text-slate-600 mb-1">Sumber Dana</label>
                <input type="text" id="trk-source" required placeholder="Contoh: KUR BRI / Dana Pribadi" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-base" />
              </div>
              <div>
                <label for="trk-amount" class="block text-xs font-semibold text-slate-600 mb-1">Nominal (Rp)</label>
                <input type="number" min="0" step="500000" id="trk-amount" required placeholder="Contoh: 30000000" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-base" />
              </div>
              <div>
                <label for="trk-contact" class="block text-xs font-semibold text-slate-600 mb-1">Kontak / Pihak</label>
                <input type="text" id="trk-contact" placeholder="Contoh: Pak Budi (Mantri KUR)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-base" />
              </div>
              <div>
                <label for="trk-date" class="block text-xs font-semibold text-slate-600 mb-1">Tanggal Tindak Lanjut</label>
                <input type="date" id="trk-date" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-base" />
              </div>
              <div class="flex items-end">
                <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-gradient-brand text-white font-semibold text-base hover:opacity-95 transition cursor-pointer">+ Tambah</button>
              </div>
              <div class="sm:col-span-2 lg:col-span-6">
                <label for="trk-note" class="block text-xs font-semibold text-slate-600 mb-1">Catatan Singkat</label>
                <input type="text" id="trk-note" placeholder="Contoh: Siapkan NIB, SKU, dan catatan penjualan 3 bulan terakhir" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-base" />
              </div>
            </form>
          </div>

          <!-- Papan Kanban 5 Kolom -->
          <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-5 gap-4" id="kanban-board">
            <!-- Diisi via JS -->
          </div>
        </section>

        <!-- ==================================================================
             TAB 7: PERSIAPAN & ELEVATOR PITCH
             ================================================================== -->
        <section id="tab-persiapan" class="tab-section hidden space-y-6" aria-label="Persiapan dan Elevator Pitch">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            
            <!-- Checklist 3 Langkah Persiapan (5 kolom) -->
            <div class="lg:col-span-5 bento-card p-6 sm:p-7 space-y-5">
              <div>
                <h3 class="text-xl font-bold text-slate-900">Checklist 3 Langkah Persiapan</h3>
                <p class="text-sm text-slate-600 mt-1">Centang setiap poin yang sudah Anda selesaikan sebelum menemui bank, mitra, atau investor.</p>
              </div>

              <div id="prep-checklist-container" class="space-y-4">
                <!-- Diisi via JS -->
              </div>
            </div>

            <!-- Pembuat Elevator Pitch 60 Detik (7 kolom) -->
            <div class="lg:col-span-7 bento-card p-6 sm:p-7 space-y-5">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-4 border-b border-purple-100">
                <div>
                  <h3 class="text-xl font-bold text-slate-900">Pembuat Elevator Pitch (60 Detik)</h3>
                  <p class="text-sm text-slate-600">Susun penjelasan singkat usaha Anda dalam 1 menit saat bertemu calon pemberi dana.</p>
                </div>

                <!-- Timer 60 Detik Interaktif -->
                <div class="flex items-center gap-2 bg-purple-50 px-3.5 py-2 rounded-2xl border border-purple-100 shrink-0">
                  <span id="pitch-timer-display" class="font-display font-extrabold text-xl text-purple-900 w-14 text-center">01:00</span>
                  <button type="button" id="pitch-timer-toggle" onclick="togglePitchTimer()" class="px-3 py-1.5 rounded-xl bg-purple-800 text-white text-sm font-semibold hover:bg-purple-900 cursor-pointer">Mulai</button>
                  <button type="button" onclick="resetPitchTimer()" class="px-2.5 py-1.5 rounded-xl bg-white text-slate-700 border border-slate-200 text-sm font-medium hover:bg-slate-50 cursor-pointer">Reset</button>
                </div>
              </div>

              <!-- 4 Kolom Input Pitch -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="pitch-problem" class="block text-sm font-bold text-purple-900 mb-1">1. Masalah (20 detik)</label>
                  <textarea id="pitch-problem" rows="3" placeholder="Masalah kesehatan apa yang dialami warga sekitar?" class="w-full p-3 rounded-xl border border-slate-300 text-base" oninput="updatePitchField('problem', this.value)"></textarea>
                </div>
                <div>
                  <label for="pitch-solution" class="block text-sm font-bold text-pink-800 mb-1">2. Solusi Kita (20 detik)</label>
                  <textarea id="pitch-solution" rows="3" placeholder="Bagaimana apotek/klinik/toko Anda menyelesaikannya?" class="w-full p-3 rounded-xl border border-slate-300 text-base" oninput="updatePitchField('solution', this.value)"></textarea>
                </div>
                <div>
                  <label for="pitch-team" class="block text-sm font-bold text-amber-900 mb-1">3. Kemampuan Tim (10 detik)</label>
                  <textarea id="pitch-team" rows="3" placeholder="Apa keahlian apoteker/tenaga kesehatan/tim Anda?" class="w-full p-3 rounded-xl border border-slate-300 text-base" oninput="updatePitchField('team', this.value)"></textarea>
                </div>
                <div>
                  <label for="pitch-market" class="block text-sm font-bold text-slate-800 mb-1">4. Peluang Pasar (10 detik)</label>
                  <textarea id="pitch-market" rows="3" placeholder="Seberapa besar kebutuhan pelanggan di lokasi Anda?" class="w-full p-3 rounded-xl border border-slate-300 text-base" oninput="updatePitchField('market', this.value)"></textarea>
                </div>
              </div>

              <!-- Pratinjau Pitch Gabungan + Penghitung Kata + Tombol Salin -->
              <div class="bg-gradient-soft rounded-2xl p-5 border border-purple-100 space-y-3">
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <span class="text-sm font-bold text-purple-950">Pratinjau Naskah Pitch Gabungan</span>
                  <span id="pitch-word-count" class="text-xs font-semibold px-3 py-1 rounded-full bg-white text-slate-700">0 kata (~0 detik bicara)</span>
                </div>
                <p id="pitch-combined-preview" class="text-base text-slate-800 leading-relaxed italic bg-white/80 p-4 rounded-xl border border-white">
                  Isi keempat kolom di atas untuk melihat gabungan naskah elevator pitch Anda...
                </p>
                <div class="flex justify-end">
                  <button type="button" onclick="copyPitchText()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-brand text-white font-semibold text-base shadow-xs hover:opacity-95 transition cursor-pointer">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3"/></svg>
                    <span>Salin Teks Pitch</span>
                  </button>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- ==================================================================
             TAB 8: KAMUS MINI ISTILAH PENDANAAN
             ================================================================== -->
        <section id="tab-kamus" class="tab-section hidden space-y-6" aria-label="Kamus Mini Pendanaan">
          
          <div class="bento-card p-6 sm:p-7 bg-gradient-soft">
            <div class="max-w-2xl">
              <h3 class="text-xl sm:text-2xl font-bold text-slate-900">Kamus Mini Istilah Keuangan & Pendanaan</h3>
              <p class="text-base text-slate-700 mt-1 mb-4">Penjelasan singkat dalam bahasa sehari-hari agar Anda percaya diri saat berdiskusi dengan bank, pemasok, maupun investor.</p>
              <label for="glossary-search" class="sr-only">Cari istilah keuangan</label>
              <div class="relative">
                <input type="search" id="glossary-search" placeholder="Ketik istilah yang ingin dicari (misal: burn rate, KUR, leasing, ekuitas)..." class="w-full pl-11 pr-4 py-3.5 rounded-2xl border border-purple-200 bg-white text-base text-slate-900 shadow-xs" oninput="renderGlossary(this.value)" />
                <svg class="w-5 h-5 text-purple-600 absolute left-4 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/></svg>
              </div>
            </div>
          </div>

          <div id="glossary-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            <!-- Diisi via JS -->
          </div>
        </section>

        <!-- ==================================================================
             LEMBAR KHUSUS CETAK / PDF (HANYA MUNCUL SAAT @media print)
             ================================================================== -->
        <section id="print-report-sheet" class="hidden space-y-4">
          <div class="border-b-2 border-purple-800 pb-3 mb-4">
            <h1 class="text-2xl font-bold text-slate-900">Ringkasan Perencanaan Dana — Peta Dana Usaha Kesehatan</h1>
            <p id="print-date-line" class="text-sm text-slate-600 mt-1"></p>
          </div>
          <div id="print-content-body" class="space-y-4"></div>
        </section>

      </main>

      <!-- ====================================================================
           FOOTER WAJIB (DISCLAIMER MATERI & NAMA KELOMPOK)
           ==================================================================== -->
      <footer class="px-4 sm:px-6 lg:px-8 pt-4 pb-8 mt-auto">
        <div class="bento-card p-6 text-sm sm:text-base text-slate-600 space-y-3 bg-white/90">
          <p class="leading-relaxed">
            Alat bantu belajar, bukan nasihat keuangan. Konsultasikan keputusan dana dengan penasihat atau lembaga resmi. Sumber materi: Barringer &amp; Ireland, <em>Entrepreneurship: Successfully Launching New Ventures</em>, Bab 10 (data buku tahun 2014, istilah SBA adalah program Amerika Serikat; padanan di Indonesia harus dicek ke sumber resmi).
          </p>
          <div class="pt-3 border-t border-slate-100 font-semibold text-purple-950">
            Dibuat oleh Kelompok: Jelita Hasanah Hutri, Rara Febrianti, Sarah Latifah, Richa Safitri, Naesya Salsabila Putri, Ziza Nadhira
          </div>
        </div>
      </footer>
    </div>
  </div>

  <!-- ========================================================================
       BOTTOM NAVIGATION BAR (KHUSUS HP / TABLET KECIL < lg)
       ======================================================================== -->
  <nav id="mobile-bottom-nav" aria-label="Menu Navigasi Bawah" class="lg:hidden fixed bottom-0 inset-x-0 z-40 bg-white/95 backdrop-blur-md border-t border-purple-100 shadow-[0_-4px_20px_rgba(107,63,160,0.08)] px-1.5 py-1.5 no-print">
    <div id="mobile-nav-items" class="flex items-center justify-between overflow-x-auto gap-1">
      <!-- Diisi via JS -->
    </div>
  </nav>

  <!-- ========================================================================
       SCRIPT UTAMA APLIKASI (STATE, LOGIKA SKORING, KALKULATOR, UI)
       ======================================================================== -->
  <script>
    /* ========================================================================
       1. KONFIGURASI DATA & KAMUS STATIS
       ======================================================================== */
    const STORAGE_KEY = 'peta_dana_usaha_kesehatan_v1';

    // Daftar 8 Tab Navigasi
    const NAV_TABS = [
      { id: 'dashboard',   label: 'Dashboard',    short: 'Home',      subtitle: 'Pantau kesiapan dana dan strategi pendanaan usaha kesehatan Anda', icon: '<path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/>' },
      { id: 'profil',      label: 'Profil Usaha', short: 'Profil',    subtitle: 'Lengkapi data profil usaha kesehatan sebagai dasar rekomendasi dana', icon: '<path stroke-linecap="round" stroke-linejoin="round" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"/>' },
      { id: 'kalkulator',  label: 'Kebutuhan Dana', short: 'Biaya',   subtitle: 'Hitung biaya awal, biaya bulanan (burn rate), cadangan, dan runway', icon: '<path stroke-linecap="round" stroke-linejoin="round" d="M9 7h6m0 10v-3m-3 3h.01M9 17h.01M9 14h.01M12 14h.01M15 11h.01M12 11h.01M9 11h.01M7 21h10a2 2 0 002-2V5a2 2 0 00-2-2H7a2 2 0 00-2 2v14a2 2 0 002 2z"/>' },
      { id: 'rekomendasi', label: 'Rekomendasi',  short: 'Sumber',    subtitle: 'Peringkat 15 sumber dana yang paling sesuai dengan kondisi usaha Anda', icon: '<path stroke-linecap="round" stroke-linejoin="round" d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z"/>' },
      { id: 'simulasi',    label: 'Simulasi',     short: 'Simulasi',  subtitle: 'Simulasikan cicilan pinjaman, bagi saham investor, dan hemat bootstrapping', icon: '<path stroke-linecap="round" stroke-linejoin="round" d="M11 3.055A9.001 9.001 0 1020.945 13H11V3.055z"/><path stroke-linecap="round" stroke-linejoin="round" d="M20.488 9H15V3.512A9.025 9.025 0 0120.488 9z"/>' },
      { id: 'pelacak',     label: 'Pelacak Dana', short: 'Pelacak',   subtitle: 'Kelola dan pantau progres pengajuan dana dari rencana hingga cair', icon: '<path stroke-linecap="round" stroke-linejoin="round" d="M9 17V7m0 10a2 2 0 01-2 2H5a2 2 0 01-2-2V7a2 2 0 012-2h2a2 2 0 012 2m0 10a2 2 0 002 2h2a2 2 0 002-2M9 7a2 2 0 012-2h2a2 2 0 012 2m0 10V7m0 10a2 2 0 002 2h2a2 2 0 002-2V7a2 2 0 00-2-2h-2a2 2 0 00-2 2"/>' },
      { id: 'persiapan',   label: 'Persiapan & Pitch', short: 'Pitch', subtitle: 'Checklist dokumen pendanaan dan pembuat elevator pitch 60 detik', icon: '<path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>' },
      { id: 'kamus',       label: 'Kamus',        short: 'Kamus',     subtitle: 'Istilah keuangan dan pendanaan dalam bahasa sehari-hari', icon: '<path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>' }
    ];

    // Daftar 12 Istilah Kamus Mini (1 kalimat bahasa sehari-hari per istilah)
    const GLOSSARY_TERMS = [
      { term: 'Burn Rate', def: 'Kecepatan habisnya uang kas usaha setiap bulan untuk membayar biaya operasional rutin sebelum usaha menghasilkan untung bersih.' },
      { term: 'Bootstrapping', def: 'Cara membangun dan menjalankan usaha dengan mengandalkan modal sendiri, penghematan biaya, serta memutar uang dari hasil penjualan tanpa pinjaman besar.' },
      { term: 'Sweat Equity', def: 'Modal berupa tenaga, waktu, keahlian, dan kerja keras pendiri yang dicurahkan untuk membangun usaha sebagai pengganti setoran uang tunai.' },
      { term: 'Ekuitas', def: 'Porsi kepemilikan saham dalam suatu usaha yang bisa diberikan kepada investor sebagai imbalan atas modal uang yang mereka tanamkan.' },
      { term: 'Utang', def: 'Dana pinjaman dari pihak lain seperti bank atau lembaga keuangan yang wajib dikembalikan beserta bunganya dalam jangka waktu tertentu tanpa melepas kepemilikan usaha.' },
      { term: 'Crowdfunding', def: 'Pengumpulan dana patungan dari banyak orang secara online, biasanya dengan imbalan produk awal atau hadiah menarik bagi para pendukung.' },
      { term: 'IPO (Initial Public Offering)', def: 'Penawaran saham perusahaan untuk pertama kalinya kepada masyarakat luas di bursa efek agar perusahaan mendapatkan dana ekspansi yang sangat besar.' },
      { term: 'Due Diligence', def: 'Proses pemeriksaan menyeluruh oleh calon investor atau bank terhadap laporan keuangan, izin usaha, dan legalitas sebelum menyetujui pencairan dana.' },
      { term: 'Elevator Pitch', def: 'Penjelasan singkat, padat, dan menarik berdurasi sekitar 30 sampai 60 detik tentang masalah, solusi, dan keunggulan usaha Anda.' },
      { term: 'Collateral (Jaminan)', def: 'Aset berharga seperti sertifikat tanah, bangunan, atau kendaraan yang diserahkan sebagai pengaman agar bank bersedia memberikan pinjaman.' },
      { term: 'Factoring (Anjak Piutang)', def: 'Cara mencairkan dana lebih cepat dengan menjual tagihan piutang pelanggan bisnis atau instansi (misalnya klaim BPJS atau klinik mitra) kepada lembaga pembiayaan.' },
      { term: 'Leasing (Sewa Guna Usaha)', def: 'Pembiayaan untuk memakai peralatan mahal seperti alat kesehatan atau kendaraan dengan sistem sewa cicilan tanpa harus membayar uang muka besar di awal.' }
    ];

    // Checklist 3 Langkah Persiapan
    const CHECKLIST_GROUPS = [
      {
        step: 'Langkah 1: Hitung Jumlah Dana Pasti',
        items: [
          { id: 'chk_1_1', label: 'Menghitung total biaya awal sekali bayar (izin, renovasi, rak, stok awal)' },
          { id: 'chk_1_2', label: 'Menghitung biaya rutin bulanan (burn rate) dan dana cadangan 3–6 bulan' }
        ]
      },
      {
        step: 'Langkah 2: Pilih Jenis Dana yang Tepat',
        items: [
          { id: 'chk_2_1', label: 'Menentukan kombinasi dana sendiri, pinjaman (utang), atau bagi hasil (ekuitas)' }
        ]
      },
      {
        step: 'Langkah 3: Siapkan Strategi & Dokumen',
        items: [
          { id: 'chk_3_1', label: 'Menyusun laporan arus kas masuk dan keluar sederhana' },
          { id: 'chk_3_2', label: 'Membuat proyeksi penjualan realistis 6–12 bulan ke depan' },
          { id: 'chk_3_3', label: 'Menyiapkan rencana bisnis ringkas serta izin usaha (NIB, SIPA, izin klinik/toko alkes)' },
          { id: 'chk_3_4', label: 'Mencari perkenalan hangat lewat kenalan, asosiasi apoteker/kesehatan, atau mantri bank' }
        ]
      }
    ];

    // Master Data 15 Sumber Dana (termasuk kelebihan & kekurangan untuk modal/accordion)
    const FUNDING_SOURCES_INFO = [
      {
        id: 'dana_pribadi',
        name: 'Dana Pribadi (Tabungan Sendiri)',
        category: 'Modal Sendiri',
        pros: ['Tidak ada bunga atau cicilan bulanan', 'Kepemilikan dan keputusan usaha 100% di tangan Anda', 'Proses pencairan paling cepat tanpa birokrasi'],
        cons: ['Jumlah dana terbatas sesuai tabungan pribadi', 'Risiko keuangan pribadi ikut tertahan jika usaha melambat']
      },
      {
        id: 'teman_keluarga',
        name: 'Teman dan Keluarga',
        category: 'Lingkaran Terdekat',
        pros: ['Syarat lebih fleksibel dibanding bank', 'Proses cepat dan berbasis kepercayaan personal', 'Bisa disepakati sebagai pinjaman lunak atau bagi hasil'],
        cons: ['Berisiko merusak hubungan personal jika terjadi keterlambatan bayar', 'Tetap perlu perjanjian tertulis agar tidak salah paham']
      },
      {
        id: 'bootstrapping',
        name: 'Bootstrapping (Hemat & Putar Omzet)',
        category: 'Mandiri & Efisiensi',
        pros: ['Melatih disiplin pengelolaan uang sejak hari pertama', 'Tidak menambah beban utang maupun melepas saham', 'Nilai usaha tetap utuh milik pendiri'],
        cons: ['Pertumbuhan cabang atau stok bisa lebih bertahap', 'Membutuhkan kreativitas ekstra untuk menekan biaya awal']
      },
      {
        id: 'kur_pemerintah',
        name: 'Pinjaman Berjaminan Pemerintah (Padanan: KUR)',
        category: 'Pinjaman Subsidi',
        pros: ['Suku bunga rendah karena disubsidi pemerintah (sekitar 6%–9% per tahun)', 'KUR Mikro tidak mewajibkan agunan tambahan besar', 'Cocok untuk modal kerja stok obat dan alkes'],
        cons: ['Memerlukan kelengkapan izin usaha (NIB/SKU) dan survei lapangan', 'Plafon pinjaman dibatasi sesuai kelas KUR']
      },
      {
        id: 'kredit_vendor',
        name: 'Kredit Vendor (Tempo Pembayaran PBF / Pemasok)',
        category: 'Kredit Dagang',
        pros: ['Stok obat atau alat kesehatan masuk dulu, bayar 14–45 hari kemudian', 'Umumnya tanpa bunga jika dibayar tepat waktu', 'Sangat membantu arus kas apotek dan toko alkes'],
        cons: ['Biasanya baru diberikan setelah beberapa kali transaksi tunai lancar', 'Keterlambatan bayar bisa menghentikan pasokan barang']
      },
      {
        id: 'leasing',
        name: 'Leasing (Sewa Guna Usaha Alat & Perlengkapan)',
        category: 'Pembiayaan Aset',
        pros: ['Bisa memakai alat kesehatan, chiller obat, atau komputer kasir tanpa uang muka besar', 'Uang tunai bisa disimpan untuk membeli stok barang cepat laku', 'Cicilan tetap sehingga mudah dianggarkan'],
        cons: ['Total biaya sewa jangka panjang lebih mahal daripada beli tunai', 'Alat tetap milik perusahaan leasing sampai cicilan lunas']
      },
      {
        id: 'pinjaman_bank',
        name: 'Pinjaman Bank Komersial (Kredit Modal Kerja)',
        category: 'Utang Perbankan',
        pros: ['Plafon pinjaman bisa besar untuk renovasi atau buka cabang', 'Tidak mengurangi persentase kepemilikan usaha', 'Membangun riwayat kredit bisnis yang baik'],
        cons: ['Wajib memiliki arus kas kuat dan aset jaminan (agunan)', 'Proses analisis dokumen memakan waktu 2–6 minggu']
      },
      {
        id: 'p2p_berizin',
        name: 'Pinjaman Online Berizin (P2P Lending Produktif OJK)',
        category: 'Utang Digital',
        pros: ['Proses pengajuan online jauh lebih cepat daripada bank', 'Sering kali tanpa jaminan aset fisik (agunan)', 'Cocok untuk kebutuhan stok mendesak jangka pendek'],
        cons: ['Suku bunga dan biaya admin jauh lebih tinggi daripada bank/KUR', 'Wajib memastikan penyelenggara berizin resmi OJK']
      },
      {
        id: 'factoring',
        name: 'Factoring (Anjak Piutang Tagihan)',
        category: 'Pencairan Piutang',
        pros: ['Mencairkan tagihan invoice klinik, perusahaan, atau BPJS lebih cepat', 'Tidak menambah utang baru di neraca usaha', 'Membantu menutup biaya gaji saat pembayaran mitra mundur'],
        cons: ['Hanya berlaku jika usaha memiliki tagihan B2B/instansi yang sah', 'Ada potongan biaya jasa factoring sebesar beberapa persen']
      },
      {
        id: 'crowdfunding',
        name: 'Crowdfunding (Patungan Publik / Pra-Pemesanan)',
        category: 'Komunitas & Publik',
        pros: ['Sekaligus memvalidasi minat pasar dan promosi produk kesehatan', 'Tidak menimbulkan beban utang bulanan', 'Membangun komunitas pelanggan loyal sejak awal'],
        cons: ['Membutuhkan materi kampanye dan video yang sangat menarik', 'Tidak cocok untuk apotek konvensional tanpa produk unik']
      },
      {
        id: 'hibah',
        name: 'Hibah (Grant / Lomba Wirausaha / Program CSR)',
        category: 'Dana Cuma-Cuma',
        pros: ['Dana tidak perlu dikembalikan dan tidak mengambil saham', 'Meningkatkan reputasi usaha di bidang kesehatan masyarakat', 'Sering disertai pendampingan bisnis'],
        cons: ['Persaingan sangat ketat dan jadwal pencairan tidak bisa dipercepat', 'Umumnya mensyaratkan dampak sosial atau inovasi kesehatan tertentu']
      },
      {
        id: 'mitra_strategis',
        name: 'Mitra Strategis (Kerja Sama Operasional / KSO)',
        category: 'Kemitraan Bisnis',
        pros: ['Mendapat modal sekaligus akses jaringan dokter, laboratorium, atau distributor', 'Berbagi risiko operasional dan keahlian manajemen', 'Mempercepat kepercayaan pasien'],
        cons: ['Keputusan strategis harus disepakati bersama mitra', 'Ada pembagian keuntungan sesuai perjanjian kerja sama']
      },
      {
        id: 'business_angel',
        name: 'Business Angel (Investor Perorangan)',
        category: 'Ekuitas Tahap Awal',
        pros: ['Investor biasanya pengusaha senior atau dokter yang paham industri kesehatan', 'Tidak ada cicilan bulanan yang membebani arus kas awal', 'Mendapat bimbingan dan jaringan luas'],
        cons: ['Harus melepas sebagian kepemilikan saham usaha', 'Membutuhkan kesepakatan valuasi dan rencana pertumbuhan jelas']
      },
      {
        id: 'venture_capital',
        name: 'Venture Capital (Modal Ventura)',
        category: 'Ekuitas Skala Besar',
        pros: ['Suntikan dana sangat besar untuk ekspansi puluhan cabang atau aplikasi kesehatan', 'Mendukung pertumbuhan cepat dan tata kelola profesional'],
        cons: ['Hanya tertarik pada usaha berteknologi atau skala jaringan yang tumbuh sangat cepat', 'Pendiri melepas saham signifikan dan diawasi ketat targetnya']
      },
      {
        id: 'ipo',
        name: 'IPO (Penawaran Saham Perdana di Bursa Efek)',
        category: 'Pasar Modal Publik',
        pros: ['Akses modal publik terbesar untuk ekspansi nasional', 'Meningkatkan kredibilitas perusahaan secara nasional'],
        cons: ['Tidak cocok untuk UMKM atau usaha baru karena butuh skala besar & audit bertahun-tahun', 'Biaya persiapan dan kewajiban pelaporan publik sangat tinggi']
      }
    ];

    /* ========================================================================
       2. DATA DEMO AWAL ("TOKO SEHAT SENTOSA") & DATA KOSONG
       ======================================================================== */
    function getDemoState() {
      return {
        activeTab: 'dashboard',
        profile: {
          name: 'Toko Sehat Sentosa',
          type: 'Apotek & Alat Kesehatan',
          stage: 'baru',
          monthlyRevenue: 18000000,
          cashFlow: 'cukup',
          willingEquity: 'tidak',
          hasCollateral: 'tidak',
          urgency: 'sedang'
        },
        calculator: {
          cashOwned: 25000000,
          startupCosts: [
            { id: 'st_1', name: 'Izin dan legalitas (NIB, SIPA, izin toko alkes)', amount: 4500000 },
            { id: 'st_2', name: 'Renovasi ringan & papan nama', amount: 8000000 },
            { id: 'st_3', name: 'Rak obat, etalase kaca & peralatan', amount: 12000000 },
            { id: 'st_4', name: 'Stok awal obat bebas, herbal & alkes dasar', amount: 22000000 },
            { id: 'st_5', name: 'Sewa tempat di muka (6 bulan)', amount: 15000000 },
            { id: 'st_6', name: 'Pemasaran peluncuran & spanduk', amount: 2500000 }
          ],
          monthlyCosts: [
            { id: 'mo_1', name: 'Alokasi sewa tempat bulanan', amount: 2500000 },
            { id: 'mo_2', name: 'Gaji apoteker & asisten toko', amount: 5500000 },
            { id: 'mo_3', name: 'Listrik, air & internet kasir', amount: 850000 },
            { id: 'mo_4', name: 'Pembelian stok rutin (restock)', amount: 8000000 },
            { id: 'mo_5', name: 'Pemasaran & promosi lokal', amount: 500000 },
            { id: 'mo_6', name: 'Lain-lain & kebersihan', amount: 450000 }
          ]
        },
        simulations: {
          loan: { amount: 45000000, rate: 6, months: 24 },
          investor: { amount: 60000000, valuation: 240000000 },
          bootstrapping: [
            { id: 'bt_1', label: 'Beli rak & etalase bekas layak pakai', monthlySave: 450000, enabled: true },
            { id: 'bt_2', label: 'Sewa alat cek kesehatan (tensi/gula darah) daripada beli baru', monthlySave: 300000, enabled: true },
            { id: 'bt_3', label: 'Bayar di muka ke PBF untuk dapat diskon tunai 3%', monthlySave: 350000, enabled: false },
            { id: 'bt_4', label: 'Berbagi tempat dengan praktik bidan/dokter umum', monthlySave: 1200000, enabled: true },
            { id: 'bt_5', label: 'Pakai tenaga magang farmasi untuk bantu administrasi', monthlySave: 900000, enabled: false }
          ]
        },
        tracker: [
          {
            id: 'trk_demo_1',
            status: 'cair',
            source: 'Dana Pribadi (Tabungan Pendiri)',
            amount: 25000000,
            contact: 'Rekening Usaha Mandiri',
            note: 'Sudah disetor ke rekening khusus operasional toko',
            followUpDate: '2026-11-15'
          },
          {
            id: 'trk_demo_2',
            status: 'proses',
            source: 'Pinjaman Berjaminan Pemerintah (KUR Mikro)',
            amount: 50000000,
            contact: 'Ibu Ratna — Mantri KUR Bank BRI Cabang Kota',
            note: 'Survei lokasi toko dijadwalkan minggu depan, NIB & SKU sudah lengkap',
            followUpDate: '2026-12-22'
          },
          {
            id: 'trk_demo_3',
            status: 'rencana',
            source: 'Kredit Vendor (Tempo PBF Sehat Jaya)',
            amount: 15000000,
            contact: 'Pak Hendra — Sales Supervisor PBF',
            note: 'Ajukan tempo pembayaran 30 hari setelah 3 kali belanja tunai lancar',
            followUpDate: '2027-01-10'
          }
        ],
        checklist: {
          chk_1_1: true,
          chk_1_2: true,
          chk_2_1: true,
          chk_3_1: false,
          chk_3_2: false,
          chk_3_3: true,
          chk_3_4: false
        },
        pitch: {
          problem: 'Warga di perumahan padat pinggiran kota sering kesulitan mendapatkan obat resep, suplemen herbal terpercaya, dan cek tensi dasar di malam hari tanpa harus antre jauh ke rumah sakit.',
          solution: 'Toko Sehat Sentosa hadir sebagai apotek dan gerai alat kesehatan ramah keluarga dengan layanan konsultasi apoteker gratis serta pesan antar cepat di bawah 30 menit.',
          team: 'Dikelola langsung oleh apoteker berpengalaman 5 tahun di ritel farmasi bersama asisten tenaga teknis kefarmasian bersertifikat.',
          market: 'Melayani lebih dari 3.500 kepala keluarga di radius 2 kilometer dengan kebutuhan belanja kesehatan rutin tiap bulan.'
        }
      };
    }

    function getEmptyState() {
      return {
        activeTab: 'dashboard',
        profile: {
          name: '',
          type: 'Apotek',
          stage: 'baru',
          monthlyRevenue: 0,
          cashFlow: 'lemah',
          willingEquity: 'tidak',
          hasCollateral: 'tidak',
          urgency: 'sedang'
        },
        calculator: {
          cashOwned: 0,
          startupCosts: [
            { id: 'st_1', name: 'Izin dan legalitas', amount: 0 },
            { id: 'st_2', name: 'Renovasi', amount: 0 },
            { id: 'st_3', name: 'Rak dan peralatan', amount: 0 },
            { id: 'st_4', name: 'Stok awal', amount: 0 },
            { id: 'st_5', name: 'Sewa di muka', amount: 0 },
            { id: 'st_6', name: 'Pemasaran peluncuran', amount: 0 }
          ],
          monthlyCosts: [
            { id: 'mo_1', name: 'Sewa', amount: 0 },
            { id: 'mo_2', name: 'Gaji', amount: 0 },
            { id: 'mo_3', name: 'Listrik dan air', amount: 0 },
            { id: 'mo_4', name: 'Pembelian stok rutin', amount: 0 },
            { id: 'mo_5', name: 'Pemasaran', amount: 0 },
            { id: 'mo_6', name: 'Lain-lain', amount: 0 }
          ]
        },
        simulations: {
          loan: { amount: 0, rate: 6, months: 12 },
          investor: { amount: 0, valuation: 0 },
          bootstrapping: [
            { id: 'bt_1', label: 'Beli bekas (rak, meja, etalase)', monthlySave: 0, enabled: false },
            { id: 'bt_2', label: 'Sewa alat kesehatan daripada beli baru', monthlySave: 0, enabled: false },
            { id: 'bt_3', label: 'Bayar di muka untuk diskon pemasok', monthlySave: 0, enabled: false },
            { id: 'bt_4', label: 'Berbagi tempat operasional (sharing space)', monthlySave: 0, enabled: false },
            { id: 'bt_5', label: 'Pakai tenaga magang terlatih', monthlySave: 0, enabled: false }
          ]
        },
        tracker: [],
        checklist: {},
        pitch: { problem: '', solution: '', team: '', market: '' }
      };
    }

    /* ========================================================================
       3. MANAJEMEN STATE & LOCALSTORAGE DENGAN ERROR HANDLING (TRY/CATCH)
       ======================================================================== */
    let appState = null;
    let storageAvailable = true;

    function loadState() {
      try {
        const raw = window.localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          // Gabungkan dengan struktur default untuk menjaga kompatibilitas properti
          const base = getDemoState();
          return {
            ...base,
            ...parsed,
            profile: { ...base.profile, ...(parsed.profile || {}) },
            calculator: { ...base.calculator, ...(parsed.calculator || {}) },
            simulations: { ...base.simulations, ...(parsed.simulations || {}) },
            pitch: { ...base.pitch, ...(parsed.pitch || {}) }
          };
        }
      } catch (err) {
        storageAvailable = false;
        const banner = document.getElementById('storage-warning-banner');
        if (banner) banner.classList.remove('hidden');
      }
      return getDemoState();
    }

    function saveState() {
      if (!storageAvailable) return;
      try {
        window.localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (err) {
        storageAvailable = false;
        const banner = document.getElementById('storage-warning-banner');
        if (banner) banner.classList.remove('hidden');
      }
    }

    /* ========================================================================
       4. UTILITAS FORMAT RUPIAH & VALIDASI ANGKA NON-NEGATIF
       ======================================================================== */
    function formatRupiah(num) {
      const safeNum = Math.max(0, Math.round(Number(num) || 0));
      return 'Rp ' + safeNum.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.');
    }

    function sanitizeNonNegative(val) {
      const parsed = parseFloat(val);
      if (isNaN(parsed) || parsed < 0) return 0;
      return parsed;
    }

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    /* ========================================================================
       5. KALKULASI KEUANGAN INTI & LOGIKA SKORING REKOMENDASI (TERPISAH)
       ======================================================================== */
    function computeFinancialMetrics() {
      const startupTotal = appState.calculator.startupCosts.reduce((sum, item) => sum + sanitizeNonNegative(item.amount), 0);
      const monthlyBurn = appState.calculator.monthlyCosts.reduce((sum, item) => sum + sanitizeNonNegative(item.amount), 0);
      const reserve3Mo = monthlyBurn * 3;
      const reserve6Mo = monthlyBurn * 6;
      const recommendedTotal6Mo = startupTotal + reserve6Mo;
      const recommendedTotal3Mo = startupTotal + reserve3Mo;
      const cashOwned = sanitizeNonNegative(appState.calculator.cashOwned);
      const fundingGap = Math.max(0, recommendedTotal6Mo - cashOwned);
      const runwayMonths = monthlyBurn > 0 ? (cashOwned / monthlyBurn) : 0;

      // Total dana yang sudah cair dari papan Pelacak Dana
      const raisedTotal = appState.tracker
        .filter(item => item.status === 'cair')
        .reduce((sum, item) => sum + sanitizeNonNegative(item.amount), 0);

      const raisedPct = recommendedTotal6Mo > 0
        ? Math.min(100, Math.round((raisedTotal / recommendedTotal6Mo) * 100))
        : 0;

      return {
        startupTotal,
        monthlyBurn,
        reserve3Mo,
        reserve6Mo,
        recommendedTotal6Mo,
        recommendedTotal3Mo,
        cashOwned,
        fundingGap,
        runwayMonths,
        raisedTotal,
        raisedPct
      };
    }

    /**
     * FUNGSI LOGIKA SKORING REKOMENDASI SUMBER DANA (15 SUMBER)
     * Dapat dikustomisasi bobotnya dengan mudah di bagian ini.
     */
    function calculateFundingRecommendations() {
      const p = appState.profile;
      const m = computeFinancialMetrics();
      const needAmount = m.fundingGap > 0 ? m.fundingGap : m.recommendedTotal6Mo;

      const isNew = p.stage === 'baru';
      const isStrongCF = p.cashFlow === 'kuat';
      const isWeakCF = p.cashFlow === 'lemah';
      const allowEquity = p.willingEquity === 'ya';
      const hasAsset = p.hasCollateral === 'ada';
      const isSmallNeed = needAmount <= 50000000;
      const isMediumNeed = needAmount > 50000000 && needAmount <= 250000000;
      const isLargeNeed = needAmount > 250000000;
      const isUrgent = p.urgency === 'cepat';

      // Cek apakah ada biaya peralatan/renovasi signifikan untuk rekomendasi leasing
      const equipmentCost = appState.calculator.startupCosts
        .filter(c => /rak|alat|renovasi|peralatan|mesin/i.test(c.name))
        .reduce((s, c) => s + sanitizeNonNegative(c.amount), 0);

      const scoredList = FUNDING_SOURCES_INFO.map(src => {
        let score = 50; // Skor dasar netral
        let reason = '';

        switch (src.id) {
          case 'dana_pribadi':
            if (isNew) score += 22;
            if (isWeakCF) score += 18;
            if (isSmallNeed) score += 16;
            if (!allowEquity) score += 10;
            if (m.cashOwned > 0) score += 6;
            reason = isNew || isWeakCF
              ? 'Paling aman untuk usaha tahap awal tanpa membebani arus kas dengan cicilan bunga.'
              : 'Membantu menutup kekurangan modal secara cepat tanpa kehilangan kendali usaha.';
            break;

          case 'teman_keluarga':
            if (isNew) score += 20;
            if (isWeakCF) score += 15;
            if (isSmallNeed) score += 16;
            if (!hasAsset) score += 8;
            reason = 'Fleksibel saat riwayat keuangan usaha belum panjang untuk diajukan ke perbankan.';
            break;

          case 'bootstrapping':
            if (isNew) score += 18;
            if (isWeakCF || p.cashFlow === 'cukup') score += 16;
            if (!allowEquity) score += 12;
            if (isSmallNeed) score += 12;
            reason = 'Menghemat pengeluaran awal dan memutar hasil penjualan agar kebutuhan dana luar mengecil.';
            break;

          case 'kur_pemerintah':
            if (!allowEquity) score += 18;
            if (isStrongCF) score += 22;
            else if (p.cashFlow === 'cukup') score += 14;
            if (!isNew) score += 12;
            if (isSmallNeed || isMediumNeed) score += 12;
            if (!hasAsset && isSmallNeed) score += 8; // KUR Mikro tanpa agunan besar
            reason = isStrongCF || p.cashFlow === 'cukup'
              ? 'Bunga subsidi rendah dan tidak perlu melepas kepemilikan usaha kesehatan Anda.'
              : 'Opsi pinjaman berbunga ringan jika izin usaha sudah lengkap dan arus kas mulai stabil.';
            break;

          case 'kredit_vendor':
            if (!allowEquity) score += 12;
            if (p.type.includes('Apotek') || p.type.includes('Alat Kesehatan') || p.type.includes('Herbal')) score += 16;
            if (isStrongCF || p.cashFlow === 'cukup') score += 14;
            if (!isNew) score += 12;
            reason = 'PBF atau distributor alkes sering memberi tempo bayar 14–45 hari sehingga stok terisi tanpa uang tunai di depan.';
            break;

          case 'leasing':
            if (equipmentCost >= 10000000) score += 24;
            if (!allowEquity) score += 10;
            if (isSmallNeed || isMediumNeed) score += 10;
            if (p.cashFlow === 'cukup' || isStrongCF) score += 10;
            reason = equipmentCost >= 10000000
              ? `Anda memiliki rencana biaya rak/peralatan ${formatRupiah(equipmentCost)} yang bisa dicicil tanpa uang muka besar.`
              : 'Membantu pengadaan alat kesehatan atau komputer kasir tanpa menguras modal stok obat.';
            break;

          case 'pinjaman_bank':
            if (isStrongCF) score += 28;
            else if (isWeakCF) score -= 25;
            if (hasAsset) score += 22;
            else score -= 12;
            if (!allowEquity) score += 14;
            if (!isNew) score += 12;
            reason = isStrongCF && hasAsset
              ? 'Arus kas kuat dan adanya aset jaminan membuat pengajuan kredit modal kerja bank sangat berpeluang disetujui.'
              : 'Membutuhkan arus kas yang sudah terbukti kuat serta aset agunan sebagai syarat utama.';
            break;

          case 'p2p_berizin':
            if (isUrgent) score += 22;
            if (!hasAsset) score += 12;
            if (!allowEquity) score += 8;
            if (isWeakCF) score -= 15;
            if (isSmallNeed) score += 10;
            reason = isUrgent
              ? 'Proses pencairan digital cepat tanpa jaminan fisik saat butuh dana mendesak, namun perhatikan bunganya.'
              : 'Alternatif cepat tanpa agunan fisik jika arus kas sanggup menutup cicilan jangka pendek.';
            break;

          case 'factoring':
            if (!isNew && (p.type.includes('Klinik') || p.type.includes('Alat Kesehatan'))) score += 20;
            if (isUrgent) score += 14;
            if (isStrongCF || p.cashFlow === 'cukup') score += 10;
            if (isNew) score -= 20;
            reason = 'Bermanfaat jika usaha Anda memiliki tagihan piutang ke klinik, perusahaan, atau klaim institusi yang cairnya bertempo.';
            break;

          case 'crowdfunding':
            if (p.type.includes('Herbal') || p.type.includes('Lainnya')) score += 18;
            if (isNew) score += 10;
            if (!hasAsset) score += 8;
            if (isSmallNeed || isMediumNeed) score += 8;
            reason = 'Cocok bila Anda punya produk kesehatan atau herbal unik yang menarik minat komunitas pembeli di awal.';
            break;

          case 'hibah':
            if (isNew) score += 14;
            if (!allowEquity) score += 10;
            if (isUrgent) score -= 18;
            if (isSmallNeed) score += 10;
            reason = 'Dana tanpa pengembalian bila usaha kesehatan Anda membawa inovasi atau manfaat sosial bagi masyarakat.';
            break;

          case 'mitra_strategis':
            if (p.type.includes('Klinik') || p.type.includes('Apotek')) score += 16;
            if (isMediumNeed || isLargeNeed) score += 16;
            if (allowEquity) score += 12;
            reason = 'Kerja sama operasional dengan dokter, laboratorium, atau distributor membantu berbagi beban modal dan jaringan pasien.';
            break;

          case 'business_angel':
            if (allowEquity) score += 28;
            else score -= 35;
            if (isNew) score += 14;
            if (isMediumNeed || isLargeNeed) score += 16;
            reason = allowEquity
              ? 'Anda bersedia berbagi kepemilikan dan membutuhkan dana pertumbuhan di tahap awal usaha.'
              : 'Skor rendah karena Anda memilih untuk tidak melepas sebagian kepemilikan usaha.';
            break;

          case 'venture_capital':
            if (allowEquity) score += 24;
            else score -= 40;
            if (isLargeNeed) score += 26;
            else if (isSmallNeed) score -= 18;
            reason = allowEquity && isLargeNeed
              ? 'Kebutuhan modal besar dan kesiapan berbagi saham sesuai dengan karakteristik pendanaan modal ventura.'
              : 'Umumnya hanya menyasar usaha kesehatan berskala besar dengan target ekspansi sangat cepat.';
            break;

          case 'ipo':
            score = 12;
            if (allowEquity && needAmount >= 5000000000) score = 45;
            reason = 'Ditujukan untuk perusahaan kesehatan berskala besar yang sudah mapan dan siap melantai di bursa saham.';
            break;
        }

        // Batasi skor di rentang 5 - 99
        score = Math.max(5, Math.min(99, Math.round(score)));
        return { ...src, score, reason };
      });

      return scoredList.sort((a, b) => b.score - a.score);
    }

    /* ========================================================================
       6. NAVIGASI TAB & RENDER UI UTAMA
       ======================================================================== */
    function renderNavigation() {
      const desktopNav = document.getElementById('desktop-nav');
      const mobileNav = document.getElementById('mobile-nav-items');
      const current = appState.activeTab;

      desktopNav.innerHTML = NAV_TABS.map(tab => {
        const active = tab.id === current;
        return `
          <button type="button" onclick="switchTab('${tab.id}')"
            class="w-full flex items-center gap-3 px-4 py-3 rounded-2xl text-left text-base font-medium transition cursor-pointer ${
              active
                ? 'bg-gradient-brand text-white font-semibold shadow-sm'
                : 'text-slate-700 hover:bg-purple-50 hover:text-purple-900'
            }"
            aria-current="${active ? 'page' : 'false'}">
            <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">${tab.icon}</svg>
            <span class="truncate">${tab.label}</span>
          </button>
        `;
      }).join('');

      mobileNav.innerHTML = NAV_TABS.map(tab => {
        const active = tab.id === current;
        return `
          <button type="button" onclick="switchTab('${tab.id}')"
            class="flex flex-col items-center justify-center min-w-[68px] px-2 py-1.5 rounded-xl text-xs font-medium transition cursor-pointer ${
              active
                ? 'bg-purple-100 text-purple-950 font-bold'
                : 'text-slate-600 hover:bg-slate-100'
            }"
            aria-current="${active ? 'page' : 'false'}">
            <svg class="w-5 h-5 mb-0.5 ${active ? 'text-purple-800' : 'text-slate-500'}" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">${tab.icon}</svg>
            <span class="truncate max-w-[64px]">${tab.short}</span>
          </button>
        `;
      }).join('');
    }

    function switchTab(tabId) {
      appState.activeTab = tabId;
      saveState();

      // Sembunyikan semua section, tampilkan yang dipilih
      document.querySelectorAll('.tab-section').forEach(sec => sec.classList.add('hidden'));
      const activeSection = document.getElementById('tab-' + tabId);
      if (activeSection) activeSection.classList.remove('hidden');

      // Perbarui judul & subjudul topbar
      const tabInfo = NAV_TABS.find(t => t.id === tabId) || NAV_TABS[0];
      document.getElementById('topbar-title').textContent = tabInfo.label;
      document.getElementById('topbar-subtitle').textContent = tabInfo.subtitle;

      renderNavigation();
      refreshAllViews();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function refreshAllViews() {
      renderSidebarSummary();
      renderDashboard();
      renderProfileForm();
      renderCalculator();
      renderRecommendations();
      renderSimulations();
      renderKanbanBoard();
      renderPreparationAndPitch();
    }

    function renderSidebarSummary() {
      const p = appState.profile;
      document.getElementById('sidebar-biz-name').textContent = p.name.trim() || 'Usaha Kesehatan Anda';
      document.getElementById('sidebar-biz-meta').textContent = p.type || 'Bidang Kesehatan';
    }

    /* ========================================================================
       7. RENDER DASHBOARD (BENTO GRID)
       ======================================================================== */
    function renderDashboard() {
      const p = appState.profile;
      const m = computeFinancialMetrics();
      const recs = calculateFundingRecommendations();
      const topRec = recs[0];

      document.getElementById('dash-biz-name').textContent = p.name.trim() || 'Usaha Kesehatan Baru';
      document.getElementById('dash-stage-badge').textContent = p.stage === 'baru' ? 'Tahap: Baru Mulai' : 'Tahap: Sudah Berjalan';
      document.getElementById('dash-biz-desc').textContent = `Jenis: ${p.type} • Omzet saat ini: ${formatRupiah(p.monthlyRevenue)}/bulan`;

      document.getElementById('dash-total-need').textContent = formatRupiah(m.recommendedTotal6Mo);
      document.getElementById('dash-need-gap').innerHTML = `Kekurangan dana setelah uang sendiri: <span class="font-bold text-purple-800">${formatRupiah(m.fundingGap)}</span>`;
      document.getElementById('dash-need-3mo').textContent = formatRupiah(m.recommendedTotal3Mo);

      document.getElementById('dash-burn-rate').textContent = formatRupiah(m.monthlyBurn);
      
      const runwayText = m.monthlyBurn > 0 ? `${m.runwayMonths.toFixed(1).replace('.', ',')} Bulan` : '∞ (Belum ada biaya)';
      document.getElementById('dash-runway').textContent = runwayText;
      document.getElementById('dash-cash-on-hand').textContent = `Dari uang dimiliki saat ini: ${formatRupiah(m.cashOwned)}`;

      const statusBadge = document.getElementById('dash-runway-status');
      if (m.runwayMonths >= 6 || m.monthlyBurn === 0) {
        statusBadge.textContent = 'Aman (≥ 6 bln)';
        statusBadge.className = 'text-xs font-semibold px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-900';
      } else if (m.runwayMonths >= 3) {
        statusBadge.textContent = 'Cukup (3–5 bln)';
        statusBadge.className = 'text-xs font-semibold px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-900';
      } else {
        statusBadge.textContent = 'Perlu cadangan';
        statusBadge.className = 'text-xs font-semibold px-2.5 py-0.5 rounded-full bg-pink-100 text-pink-900';
      }

      // Progress Dana Cair vs Target
      document.getElementById('dash-raised-amount').textContent = `${formatRupiah(m.raisedTotal)} dari ${formatRupiah(m.recommendedTotal6Mo)}`;
      document.getElementById('dash-raised-pct').textContent = `${m.raisedPct}%`;
      document.getElementById('dash-raised-bar').style.width = `${m.raisedPct}%`;

      // Rekomendasi Utama #1
      if (topRec) {
        document.getElementById('dash-top-rec-title').textContent = topRec.name;
        document.getElementById('dash-top-rec-reason').textContent = topRec.reason;
        document.getElementById('dash-top-rec-score').textContent = `Skor Kecocokan: ${topRec.score}/100`;
      }

      // Tugas Checklist yang belum selesai
      const allTasks = CHECKLIST_GROUPS.flatMap(g => g.items);
      const completedCount = allTasks.filter(t => appState.checklist[t.id]).length;
      const pendingTasks = allTasks.filter(t => !appState.checklist[t.id]);

      document.getElementById('dash-checklist-summary').textContent = `${completedCount} dari ${allTasks.length} tugas persiapan selesai`;
      const pendingListEl = document.getElementById('dash-pending-tasks');

      if (pendingTasks.length === 0) {
        pendingListEl.innerHTML = `<li class="p-3.5 rounded-xl bg-emerald-50 text-emerald-900 font-medium">Semua langkah persiapan pendanaan sudah selesai! Anda siap mengajukan dana.</li>`;
      } else {
        pendingListEl.innerHTML = pendingTasks.slice(0, 3).map(t => `
          <li class="flex items-start gap-2.5 p-2.5 rounded-xl bg-slate-50 border border-slate-100">
            <span class="w-5 h-5 rounded-md border-2 border-purple-400 shrink-0 mt-0.5"></span>
            <span class="text-slate-800 text-sm sm:text-base">${escapeHtml(t.label)}</span>
          </li>
        `).join('');
      }
    }

    /* ========================================================================
       8. PROFIL USAHA HANDLERS
       ======================================================================== */
    function renderProfileForm() {
      const p = appState.profile;
      document.getElementById('prof-name').value = p.name;
      document.getElementById('prof-type').value = p.type;
      document.getElementById('prof-stage').value = p.stage;
      document.getElementById('prof-revenue').value = p.monthlyRevenue || '';
      document.getElementById('prof-revenue-formatted').textContent = formatRupiah(p.monthlyRevenue);
      document.getElementById('prof-cashflow').value = p.cashFlow;
      document.getElementById('prof-equity').value = p.willingEquity;
      document.getElementById('prof-collateral').value = p.hasCollateral;
      document.getElementById('prof-urgency').value = p.urgency;
    }

    function updateProfileField(field, value) {
      appState.profile[field] = value;
      saveState();
      renderSidebarSummary();
      renderDashboard();
      renderRecommendations();
      renderSimulations();
    }

    function updateProfileNumber(field, rawValue) {
      const num = sanitizeNonNegative(rawValue);
      appState.profile[field] = num;
      document.getElementById('prof-revenue-formatted').textContent = formatRupiah(num);
      saveState();
      renderDashboard();
      renderRecommendations();
      renderSimulations();
    }

    /* ========================================================================
       9. KALKULATOR KEBUTUHAN DANA (TABEL DINAMIS)
       ======================================================================== */
    function renderCalculator() {
      const m = computeFinancialMetrics();

      document.getElementById('calc-total-startup').textContent = formatRupiah(m.startupTotal);
      document.getElementById('calc-total-monthly').textContent = formatRupiah(m.monthlyBurn);
      document.getElementById('calc-reserves').textContent = `${formatRupiah(m.reserve3Mo)} / ${formatRupiah(m.reserve6Mo)}`;
      document.getElementById('calc-grand-total').textContent = formatRupiah(m.recommendedTotal6Mo);

      const cashInput = document.getElementById('calc-cash-owned');
      if (document.activeElement !== cashInput) {
        cashInput.value = appState.calculator.cashOwned || '';
      }
      document.getElementById('calc-cash-owned-fmt').textContent = formatRupiah(m.cashOwned);

      const runwayStr = m.monthlyBurn > 0 ? `${m.runwayMonths.toFixed(1).replace('.', ',')} Bulan` : 'Belum ada biaya bulanan';
      document.getElementById('calc-runway-months').textContent = runwayStr;
      document.getElementById('calc-runway-explain').textContent = m.monthlyBurn > 0
        ? `Jika belum ada pemasukan sama sekali, uang dimiliki (${formatRupiah(m.cashOwned)}) cukup menutup biaya bulanan (${formatRupiah(m.monthlyBurn)}) selama ${m.runwayMonths.toFixed(1).replace('.', ',')} bulan.`
        : 'Isi tabel biaya operasional bulanan di bawah untuk melihat berapa bulan uang Anda dapat bertahan.';
      document.getElementById('calc-shortfall').textContent = formatRupiah(m.fundingGap);

      // Render tabel biaya awal
      renderCostTableRows('startup', appState.calculator.startupCosts, 'startup-cost-tbody');
      document.getElementById('table-startup-subtotal').textContent = formatRupiah(m.startupTotal);

      // Render tabel biaya bulanan
      renderCostTableRows('monthly', appState.calculator.monthlyCosts, 'monthly-cost-tbody');
      document.getElementById('table-monthly-subtotal').textContent = formatRupiah(m.monthlyBurn);
    }

    function renderCostTableRows(type, list, tbodyId) {
      const tbody = document.getElementById(tbodyId);
      if (list.length === 0) {
        tbody.innerHTML = `<tr><td colspan="3" class="py-4 text-center text-sm text-slate-500">Belum ada pos biaya. Klik "+ Tambah Baris" di atas.</td></tr>`;
        return;
      }
      tbody.innerHTML = list.map((item, idx) => `
        <tr>
          <td class="py-2 pr-2">
            <label for="cost-name-${type}-${idx}" class="sr-only">Nama pos biaya</label>
            <input type="text" id="cost-name-${type}-${idx}" value="${escapeHtml(item.name)}" placeholder="Nama pos biaya..."
              class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:border-purple-600 text-base text-slate-900"
              onchange="updateCostItem('${type}', '${item.id}', 'name', this.value)" />
          </td>
          <td class="py-2 px-2">
            <label for="cost-amt-${type}-${idx}" class="sr-only">Nominal Rupiah</label>
            <input type="number" min="0" step="50000" id="cost-amt-${type}-${idx}" value="${item.amount || ''}" placeholder="0"
              class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:border-purple-600 text-base text-right font-medium text-slate-900"
              oninput="updateCostItem('${type}', '${item.id}', 'amount', this.value)" />
          </td>
          <td class="py-2 pl-2 text-center">
            <button type="button" onclick="removeCostRow('${type}', '${item.id}')"
              class="p-2 rounded-xl text-slate-400 hover:text-pink-700 hover:bg-pink-50 transition cursor-pointer"
              aria-label="Hapus baris ${escapeHtml(item.name)}">
              <svg class="w-5 h-5 mx-auto" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
            </button>
          </td>
        </tr>
      `).join('');
    }

    function updateCashOwned(val) {
      appState.calculator.cashOwned = sanitizeNonNegative(val);
      saveState();
      renderCalculator();
      renderDashboard();
      renderRecommendations();
    }

    function updateCostItem(type, id, field, value) {
      const targetList = type === 'startup' ? appState.calculator.startupCosts : appState.calculator.monthlyCosts;
      const item = targetList.find(i => i.id === id);
      if (!item) return;
      if (field === 'amount') {
        item.amount = sanitizeNonNegative(value);
      } else {
        item.name = value;
      }
      saveState();
      // Perbarui angka ringkasan tanpa merusak fokus input yang sedang diketik
      const m = computeFinancialMetrics();
      document.getElementById('calc-total-startup').textContent = formatRupiah(m.startupTotal);
      document.getElementById('calc-total-monthly').textContent = formatRupiah(m.monthlyBurn);
      document.getElementById('calc-reserves').textContent = `${formatRupiah(m.reserve3Mo)} / ${formatRupiah(m.reserve6Mo)}`;
      document.getElementById('calc-grand-total').textContent = formatRupiah(m.recommendedTotal6Mo);
      document.getElementById('table-startup-subtotal').textContent = formatRupiah(m.startupTotal);
      document.getElementById('table-monthly-subtotal').textContent = formatRupiah(m.monthlyBurn);
      document.getElementById('calc-shortfall').textContent = formatRupiah(m.fundingGap);
      const runwayStr = m.monthlyBurn > 0 ? `${m.runwayMonths.toFixed(1).replace('.', ',')} Bulan` : 'Belum ada biaya bulanan';
      document.getElementById('calc-runway-months').textContent = runwayStr;
      renderDashboard();
    }

    function addCostRow(type) {
      const targetList = type === 'startup' ? appState.calculator.startupCosts : appState.calculator.monthlyCosts;
      targetList.push({
        id: type + '_' + Date.now() + '_' + Math.floor(Math.random() * 100),
        name: '',
        amount: 0
      });
      saveState();
      renderCalculator();
    }

    function removeCostRow(type, id) {
      if (type === 'startup') {
        appState.calculator.startupCosts = appState.calculator.startupCosts.filter(i => i.id !== id);
      } else {
        appState.calculator.monthlyCosts = appState.calculator.monthlyCosts.filter(i => i.id !== id);
      }
      saveState();
      renderCalculator();
      renderDashboard();
    }

    /* ========================================================================
       10. RENDER REKOMENDASI SUMBER DANA & AKSI TAMBAH KE PELACAK
       ======================================================================== */
    function renderRecommendations() {
      const m = computeFinancialMetrics();
      const scored = calculateFundingRecommendations();
      const targetNeed = m.fundingGap > 0 ? m.fundingGap : m.recommendedTotal6Mo;

      document.getElementById('rec-target-gap').textContent = formatRupiah(targetNeed);

      // Top 3 Cards
      const top3 = scored.slice(0, 3);
      const rankBadges = [
        { label: 'Peringkat #1', bg: 'bg-amber-100 text-amber-950 border-amber-300' },
        { label: 'Peringkat #2', bg: 'bg-purple-100 text-purple-950 border-purple-200' },
        { label: 'Peringkat #3', bg: 'bg-pink-100 text-pink-950 border-pink-200' }
      ];

      document.getElementById('top-3-recommendations').innerHTML = top3.map((item, idx) => `
        <article class="bento-card bento-card-interactive p-6 flex flex-col justify-between border-2 ${idx === 0 ? 'border-purple-300' : 'border-purple-100'}">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="px-3 py-1 rounded-full text-xs font-bold border ${rankBadges[idx].bg}">${rankBadges[idx].label}</span>
              <span class="text-sm font-extrabold text-purple-900">Skor ${item.score}/100</span>
            </div>
            <h4 class="text-lg sm:text-xl font-bold text-slate-900">${escapeHtml(item.name)}</h4>
            <p class="text-xs font-semibold text-purple-700 mt-0.5">${escapeHtml(item.category)}</p>
            <p class="text-base text-slate-700 mt-3 leading-relaxed">${escapeHtml(item.reason)}</p>
          </div>

          <div class="mt-5 pt-4 border-t border-slate-100 space-y-2.5">
            <button type="button" onclick="addRecommendationToTracker('${item.id}')"
              class="w-full py-2.5 px-4 rounded-xl bg-gradient-brand text-white font-semibold text-sm sm:text-base hover:opacity-95 transition cursor-pointer">
              + Tambahkan ke Pelacak
            </button>
            <button type="button" onclick="openProsConsModal('${item.id}')"
              class="w-full py-2 px-4 rounded-xl bg-slate-50 text-slate-800 border border-slate-200 font-medium text-sm hover:bg-purple-50 hover:text-purple-900 transition cursor-pointer">
              Lihat Kelebihan & Kekurangan
            </button>
          </div>
        </article>
      `).join('');

      // Semua 15 Sumber Dana
      document.getElementById('all-15-recommendations').innerHTML = scored.map((item, idx) => `
        <article class="bento-card p-5 flex flex-col justify-between">
          <div>
            <div class="flex items-start justify-between gap-3">
              <div>
                <span class="text-xs font-bold text-slate-500">#${idx + 1} • ${escapeHtml(item.category)}</span>
                <h5 class="text-lg font-bold text-slate-900 mt-0.5">${escapeHtml(item.name)}</h5>
              </div>
              <span class="px-3 py-1 rounded-xl text-sm font-bold shrink-0 ${
                item.score >= 75 ? 'bg-emerald-100 text-emerald-900' :
                item.score >= 55 ? 'bg-purple-100 text-purple-900' : 'bg-slate-100 text-slate-700'
              }">Skor ${item.score}</span>
            </div>
            <p class="text-sm sm:text-base text-slate-700 mt-2">${escapeHtml(item.reason)}</p>
          </div>

          <div class="mt-4 pt-3 border-t border-slate-100 flex flex-wrap items-center gap-2">
            <button type="button" onclick="addRecommendationToTracker('${item.id}')"
              class="px-3.5 py-2 rounded-xl bg-purple-100 text-purple-950 font-semibold text-sm hover:bg-purple-200 transition cursor-pointer">
              + Tambahkan ke Pelacak
            </button>
            <button type="button" onclick="openProsConsModal('${item.id}')"
              class="px-3.5 py-2 rounded-xl text-slate-700 hover:bg-slate-100 font-medium text-sm underline underline-offset-2 cursor-pointer">
              Kelebihan & Kekurangan
            </button>
          </div>
        </article>
      `).join('');
    }

    function addRecommendationToTracker(sourceId) {
      const info = FUNDING_SOURCES_INFO.find(s => s.id === sourceId);
      if (!info) return;
      const m = computeFinancialMetrics();
      const suggestedNominal = m.fundingGap > 0 ? m.fundingGap : (m.recommendedTotal6Mo || 25000000);

      const nextWeek = new Date();
      nextWeek.setDate(nextWeek.getDate() + 7);
      const dateStr = nextWeek.toISOString().split('T')[0];

      appState.tracker.push({
        id: 'trk_' + Date.now(),
        status: 'rencana',
        source: info.name,
        amount: suggestedNominal,
        contact: 'Belum ditentukan',
        note: 'Ditambahkan dari menu Rekomendasi Sumber Dana',
        followUpDate: dateStr
      });
      saveState();
      renderKanbanBoard();
      renderDashboard();
      showToast(`"${info.name}" berhasil ditambahkan ke kolom Rencana di Pelacak Dana.`);
    }

    function openProsConsModal(sourceId) {
      const info = FUNDING_SOURCES_INFO.find(s => s.id === sourceId);
      if (!info) return;

      const bodyHtml = `
        <div class="space-y-4">
          <span class="inline-block px-3 py-1 rounded-full text-xs font-bold bg-purple-100 text-purple-900">${escapeHtml(info.category)}</span>
          <div class="p-4 rounded-2xl bg-emerald-50 border border-emerald-200">
            <h4 class="font-bold text-emerald-950 mb-1.5">Kelebihan:</h4>
            <ul class="list-disc pl-5 space-y-1 text-sm sm:text-base text-emerald-900">
              ${info.pros.map(p => `<li>${escapeHtml(p)}</li>`).join('')}
            </ul>
          </div>
          <div class="p-4 rounded-2xl bg-pink-50 border border-pink-200">
            <h4 class="font-bold text-pink-950 mb-1.5">Kekurangan & Hal yang Perlu Diwaspadai:</h4>
            <ul class="list-disc pl-5 space-y-1 text-sm sm:text-base text-pink-900">
              ${info.cons.map(c => `<li>${escapeHtml(c)}</li>`).join('')}
            </ul>
          </div>
        </div>
      `;

      openModal(info.name, bodyHtml, [
        {
          label: '+ Tambahkan ke Pelacak',
          primary: true,
          onClick: () => {
            closeModal();
            addRecommendationToTracker(sourceId);
          }
        },
        {
          label: 'Tutup',
          primary: false,
          onClick: closeModal
        }
      ]);
    }

    /* ========================================================================
       11. SIMULASI (PINJAMAN, INVESTOR, BOOTSTRAPPING)
       ======================================================================== */
    function renderSimulations() {
      // A. Simulasi Pinjaman (perhitungan bunga flat / efektif sederhana yang mudah dipahami UMKM)
      const loan = appState.simulations.loan;
      const loanAmtEl = document.getElementById('sim-loan-amount');
      const loanRateEl = document.getElementById('sim-loan-rate');
      const loanMoEl = document.getElementById('sim-loan-months');

      if (document.activeElement !== loanAmtEl) loanAmtEl.value = loan.amount || '';
      if (document.activeElement !== loanRateEl) loanRateEl.value = loan.rate ?? '';
      if (document.activeElement !== loanMoEl) loanMoEl.value = loan.months || '';

      document.getElementById('sim-loan-amount-fmt').textContent = formatRupiah(loan.amount);

      const months = Math.max(1, Math.round(sanitizeNonNegative(loan.months) || 1));
      const principal = sanitizeNonNegative(loan.amount);
      const annualRate = sanitizeNonNegative(loan.rate);
      const years = months / 12;
      const totalInterest = principal * (annualRate / 100) * years;
      const totalPaid = principal + totalInterest;
      const monthlyInstallment = totalPaid / months;

      document.getElementById('sim-loan-monthly').textContent = formatRupiah(monthlyInstallment);
      document.getElementById('sim-loan-interest').textContent = formatRupiah(totalInterest);
      document.getElementById('sim-loan-total').textContent = formatRupiah(totalPaid);

      const principalShare = totalPaid > 0 ? Math.round((principal / totalPaid) * 100) : 100;
      const interestShare = 100 - principalShare;
      document.getElementById('sim-loan-principal-label').textContent = `Pokok Pinjaman (${principalShare}%)`;
      document.getElementById('sim-loan-interest-label').textContent = `Total Bunga (${interestShare}%)`;
      document.getElementById('sim-loan-bar-principal').style.width = `${principalShare}%`;

      // Peringatan jika cicilan > 30% omzet bulanan
      const rev = sanitizeNonNegative(appState.profile.monthlyRevenue);
      const warnBox = document.getElementById('sim-loan-warning');
      if (principal === 0) {
        warnBox.className = 'p-4 rounded-xl text-sm font-medium bg-slate-100 text-slate-700';
        warnBox.textContent = 'Masukkan nominal pinjaman untuk melihat perbandingan cicilan terhadap omzet bulanan usaha Anda.';
      } else if (rev === 0) {
        warnBox.className = 'p-4 rounded-xl text-sm font-semibold bg-amber-100 text-amber-950 border border-amber-300';
        warnBox.textContent = 'Peringatan: Omzet bulanan di Profil Usaha masih Rp 0. Pastikan usaha sudah menghasilkan pemasukan sebelum mengambil cicilan rutin.';
      } else {
        const ratio = (monthlyInstallment / rev) * 100;
        if (ratio > 30) {
          warnBox.className = 'p-4 rounded-xl text-sm sm:text-base font-semibold bg-pink-100 text-pink-950 border border-pink-300';
          warnBox.textContent = `Peringatan Berat Cicilan: Cicilan ${formatRupiah(monthlyInstallment)}/bulan mencapai ${ratio.toFixed(1)}% dari omzet bulanan Anda (${formatRupiah(rev)}). Batas aman disarankan maksimal 30% omzet.`;
        } else {
          warnBox.className = 'p-4 rounded-xl text-sm sm:text-base font-medium bg-emerald-100 text-emerald-950 border border-emerald-200';
          warnBox.textContent = `Batas Aman: Cicilan bulanan sekitar ${ratio.toFixed(1)}% dari omzet bulanan Anda (di bawah batas aman 30%).`;
        }
      }

      // B. Simulasi Investor
      const inv = appState.simulations.investor;
      const invAmtEl = document.getElementById('sim-inv-amount');
      const invValEl = document.getElementById('sim-inv-valuation');
      if (document.activeElement !== invAmtEl) invAmtEl.value = inv.amount || '';
      if (document.activeElement !== invValEl) invValEl.value = inv.valuation || '';

      document.getElementById('sim-inv-amount-fmt').textContent = formatRupiah(inv.amount);
      document.getElementById('sim-inv-valuation-fmt').textContent = formatRupiah(inv.valuation);

      const invAmount = sanitizeNonNegative(inv.amount);
      const preVal = sanitizeNonNegative(inv.valuation);
      const postVal = preVal + invAmount;
      const investorPct = postVal > 0 ? (invAmount / postVal) * 100 : 0;
      const founderPct = Math.max(0, 100 - investorPct);

      document.getElementById('sim-inv-founder-pct').textContent = `${founderPct.toFixed(1).replace('.', ',')}%`;
      document.getElementById('sim-inv-investor-pct').textContent = `${investorPct.toFixed(1).replace('.', ',')}%`;
      document.getElementById('sim-inv-founder-center').textContent = `${Math.round(founderPct)}%`;
      document.getElementById('sim-inv-post-val').innerHTML = `Total nilai usaha setelah dana masuk (Post-Money): <strong>${formatRupiah(postVal)}</strong>`;

      // Update SVG Donut (keliling lingkaran r=46 adalah ~289)
      const circumference = 289;
      const offset = circumference - (circumference * (founderPct / 100));
      document.getElementById('sim-inv-donut').style.strokeDashoffset = offset;

      // C. Simulasi Bootstrapping
      const bootList = appState.simulations.bootstrapping;
      const bootContainer = document.getElementById('bootstrapping-list');
      bootContainer.innerHTML = bootList.map(item => `
        <div class="p-4 rounded-2xl border transition ${item.enabled ? 'bg-amber-50/70 border-amber-300' : 'bg-slate-50 border-slate-200'} flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <label class="flex items-start gap-3 cursor-pointer flex-1">
            <input type="checkbox" ${item.enabled ? 'checked' : ''} onchange="toggleBootstrapItem('${item.id}', this.checked)"
              class="w-5 h-5 mt-0.5 rounded accent-purple-700 cursor-pointer" />
            <span class="text-base font-medium text-slate-900">${escapeHtml(item.label)}</span>
          </label>
          <div class="flex items-center gap-2 sm:w-44 shrink-0">
            <span class="text-xs font-semibold text-slate-500">Hemat/bln:</span>
            <input type="number" min="0" step="50000" value="${item.monthlySave || ''}" placeholder="0"
              aria-label="Hemat per bulan untuk ${escapeHtml(item.label)}"
              oninput="updateBootstrapSave('${item.id}', this.value)"
              class="w-full px-3 py-1.5 rounded-xl border border-slate-300 bg-white text-right text-sm font-semibold text-slate-900" />
          </div>
        </div>
      `).join('');

      const monthlySaveTotal = bootList
        .filter(i => i.enabled)
        .reduce((sum, i) => sum + sanitizeNonNegative(i.monthlySave), 0);
      document.getElementById('sim-boot-monthly').textContent = `${formatRupiah(monthlySaveTotal)} / bulan`;
      document.getElementById('sim-boot-annual').textContent = formatRupiah(monthlySaveTotal * 12);
    }

    function updateSimLoan(field, val) {
      appState.simulations.loan[field] = sanitizeNonNegative(val);
      saveState();
      renderSimulations();
    }

    function updateSimInvestor(field, val) {
      appState.simulations.investor[field] = sanitizeNonNegative(val);
      saveState();
      renderSimulations();
    }

    function toggleBootstrapItem(id, checked) {
      const item = appState.simulations.bootstrapping.find(b => b.id === id);
      if (item) item.enabled = checked;
      saveState();
      renderSimulations();
    }

    function updateBootstrapSave(id, val) {
      const item = appState.simulations.bootstrapping.find(b => b.id === id);
      if (item) {
        item.monthlySave = sanitizeNonNegative(val);
        if (item.monthlySave > 0) item.enabled = true;
      }
      saveState();
      const monthlySaveTotal = appState.simulations.bootstrapping
        .filter(i => i.enabled)
        .reduce((sum, i) => sum + sanitizeNonNegative(i.monthlySave), 0);
      document.getElementById('sim-boot-monthly').textContent = `${formatRupiah(monthlySaveTotal)} / bulan`;
      document.getElementById('sim-boot-annual').textContent = formatRupiah(monthlySaveTotal * 12);
    }

    /* ========================================================================
       12. PELACAK DANA (PAPAN KANBAN 5 KOLOM)
       ======================================================================== */
    const KANBAN_COLUMNS = [
      { id: 'rencana',   title: 'Rencana',        badgeBg: 'bg-slate-200 text-slate-800' },
      { id: 'dihubungi', title: 'Sudah Dihubungi', badgeBg: 'bg-purple-100 text-purple-900' },
      { id: 'proses',    title: 'Dalam Proses',   badgeBg: 'bg-amber-100 text-amber-950' },
      { id: 'cair',      title: 'Cair',           badgeBg: 'bg-emerald-100 text-emerald-950' },
      { id: 'ditolak',   title: 'Ditolak',        badgeBg: 'bg-pink-100 text-pink-950' }
    ];

    function renderKanbanBoard() {
      const m = computeFinancialMetrics();
      document.getElementById('tracker-progress-text').textContent = `${formatRupiah(m.raisedTotal)} / ${formatRupiah(m.recommendedTotal6Mo)}`;
      document.getElementById('tracker-progress-pct').textContent = `${m.raisedPct}%`;
      document.getElementById('tracker-progress-bar').style.width = `${m.raisedPct}%`;

      const board = document.getElementById('kanban-board');
      board.innerHTML = KANBAN_COLUMNS.map((col, colIdx) => {
        const cards = appState.tracker.filter(c => c.status === col.id);
        const colSum = cards.reduce((s, c) => s + sanitizeNonNegative(c.amount), 0);

        return `
          <div class="bento-card p-4 flex flex-col bg-white/95 min-h-[260px]"
               ondragover="event.preventDefault()"
               ondrop="handleDropCard(event, '${col.id}')">
            <div class="flex items-center justify-between gap-2 pb-3 mb-3 border-b border-slate-100">
              <div>
                <span class="inline-block px-2.5 py-0.5 rounded-full text-xs font-bold ${col.badgeBg}">${col.title} (${cards.length})</span>
                <p class="text-xs font-semibold text-slate-500 mt-1">${formatRupiah(colSum)}</p>
              </div>
            </div>

            <div class="space-y-3 flex-1">
              ${cards.length === 0 ? `<p class="text-xs text-slate-400 text-center py-6 border border-dashed border-slate-200 rounded-xl">Belum ada kartu</p>` : ''}
              ${cards.map(card => `
                <article draggable="true" ondragstart="handleDragStart(event, '${card.id}')"
                  class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/90 hover:border-purple-300 shadow-2xs space-y-2 cursor-grab active:cursor-grabbing">
                  <div class="flex items-start justify-between gap-2">
                    <h5 class="text-sm font-bold text-slate-900 leading-snug">${escapeHtml(card.source)}</h5>
                    <button type="button" onclick="deleteTrackerCard('${card.id}')" aria-label="Hapus kartu ${escapeHtml(card.source)}"
                      class="text-slate-400 hover:text-pink-700 p-1 rounded-lg cursor-pointer shrink-0">
                      <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                    </button>
                  </div>
                  <p class="text-base font-extrabold text-purple-900">${formatRupiah(card.amount)}</p>
                  ${card.contact ? `<p class="text-xs text-slate-600"><strong>Kontak:</strong> ${escapeHtml(card.contact)}</p>` : ''}
                  ${card.note ? `<p class="text-xs text-slate-600 bg-white p-2 rounded-lg border border-slate-100">${escapeHtml(card.note)}</p>` : ''}
                  ${card.followUpDate ? `<p class="text-xs font-medium text-amber-900">Tindak lanjut: ${escapeHtml(card.followUpDate)}</p>` : ''}

                  <!-- Tombol Geser Antar Kolom (Mudah untuk HP & Keyboard) -->
                  <div class="pt-2 border-t border-slate-200/70 flex items-center justify-between gap-1">
                    <button type="button" ${colIdx === 0 ? 'disabled' : ''} onclick="moveTrackerCard('${card.id}', -1)"
                      class="px-2 py-1 rounded-lg text-xs font-semibold border ${colIdx === 0 ? 'opacity-30 cursor-not-allowed border-slate-200' : 'bg-white border-slate-300 text-slate-700 hover:bg-purple-50 cursor-pointer'}">
                      &larr; Mundur
                    </button>
                    <button type="button" ${colIdx === KANBAN_COLUMNS.length - 1 ? 'disabled' : ''} onclick="moveTrackerCard('${card.id}', 1)"
                      class="px-2 py-1 rounded-lg text-xs font-semibold border ${colIdx === KANBAN_COLUMNS.length - 1 ? 'opacity-30 cursor-not-allowed border-slate-200' : 'bg-purple-100 border-purple-200 text-purple-950 hover:bg-purple-200 cursor-pointer'}">
                      Lanjut &rarr;
                    </button>
                  </div>
                </article>
              `).join('')}
            </div>
          </div>
        `;
      }).join('');
    }

    let draggedCardId = null;
    function handleDragStart(event, cardId) {
      draggedCardId = cardId;
      if (event.dataTransfer) event.dataTransfer.setData('text/plain', cardId);
    }

    function handleDropCard(event, targetStatus) {
      event.preventDefault();
      const id = draggedCardId || (event.dataTransfer && event.dataTransfer.getData('text/plain'));
      if (!id) return;
      const card = appState.tracker.find(c => c.id === id);
      if (card) {
        card.status = targetStatus;
        saveState();
        renderKanbanBoard();
        renderDashboard();
      }
      draggedCardId = null;
    }

    function moveTrackerCard(cardId, delta) {
      const card = appState.tracker.find(c => c.id === cardId);
      if (!card) return;
      const currentIdx = KANBAN_COLUMNS.findIndex(c => c.id === card.status);
      const nextIdx = Math.max(0, Math.min(KANBAN_COLUMNS.length - 1, currentIdx + delta));
      card.status = KANBAN_COLUMNS[nextIdx].id;
      saveState();
      renderKanbanBoard();
      renderDashboard();
    }

    function handleAddTrackerCard(event) {
      event.preventDefault();
      const source = document.getElementById('trk-source').value.trim();
      const amount = sanitizeNonNegative(document.getElementById('trk-amount').value);
      const contact = document.getElementById('trk-contact').value.trim();
      const followUpDate = document.getElementById('trk-date').value;
      const note = document.getElementById('trk-note').value.trim();

      if (!source) return;

      appState.tracker.push({
        id: 'trk_' + Date.now(),
        status: 'rencana',
        source,
        amount,
        contact,
        note,
        followUpDate
      });
      saveState();
      event.target.reset();
      renderKanbanBoard();
      renderDashboard();
      showToast('Target pendanaan baru ditambahkan ke kolom Rencana.');
    }

    function deleteTrackerCard(cardId) {
      appState.tracker = appState.tracker.filter(c => c.id !== cardId);
      saveState();
      renderKanbanBoard();
      renderDashboard();
      showToast('Kartu berhasil dihapus dari Pelacak Dana.');
    }

    /* ========================================================================
       13. PERSIAPAN & ELEVATOR PITCH (TIMER 60 DETIK + SALIN TEKS)
       ======================================================================== */
    function renderPreparationAndPitch() {
      const container = document.getElementById('prep-checklist-container');
      container.innerHTML = CHECKLIST_GROUPS.map(group => `
        <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-2.5">
          <h4 class="text-base font-bold text-purple-950">${escapeHtml(group.step)}</h4>
          <div class="space-y-2">
            ${group.items.map(item => `
              <label class="flex items-start gap-3 cursor-pointer p-1.5 rounded-xl hover:bg-white transition">
                <input type="checkbox" ${appState.checklist[item.id] ? 'checked' : ''}
                  onchange="toggleChecklist('${item.id}', this.checked)"
                  class="w-5 h-5 mt-0.5 rounded accent-purple-700 cursor-pointer shrink-0" />
                <span class="text-sm sm:text-base ${appState.checklist[item.id] ? 'line-through text-slate-400' : 'text-slate-800'}">${escapeHtml(item.label)}</span>
              </label>
            `).join('')}
          </div>
        </div>
      `).join('');

      // Sinkronkan 4 kolom pitch
      const pt = appState.pitch;
      const fields = ['problem', 'solution', 'team', 'market'];
      fields.forEach(f => {
        const el = document.getElementById('pitch-' + f);
        if (el && document.activeElement !== el) el.value = pt[f] || '';
      });
      updatePitchPreview();
    }

    function toggleChecklist(itemId, checked) {
      appState.checklist[itemId] = checked;
      saveState();
      renderPreparationAndPitch();
      renderDashboard();
    }

    function updatePitchField(field, value) {
      appState.pitch[field] = value;
      saveState();
      updatePitchPreview();
    }

    function getCombinedPitchString() {
      const pt = appState.pitch;
      return [pt.problem, pt.solution, pt.team, pt.market]
        .map(s => (s || '').trim())
        .filter(Boolean)
        .join(' ');
    }

    function updatePitchPreview() {
      const combined = getCombinedPitchString();
      const previewEl = document.getElementById('pitch-combined-preview');
      const countEl = document.getElementById('pitch-word-count');

      if (!combined) {
        previewEl.textContent = 'Isi keempat kolom di atas untuk melihat gabungan naskah elevator pitch Anda...';
        countEl.textContent = '0 kata (~0 detik bicara)';
        return;
      }

      previewEl.textContent = combined;
      const words = combined.split(/\s+/).filter(Boolean).length;
      // Kecepatan bicara normal Bahasa Indonesia ~2.2 kata per detik (sekitar 130 kata/menit)
      const estSeconds = Math.round(words / 2.2);
      countEl.textContent = `${words} kata (~${estSeconds} detik bicara)`;
    }

    function copyPitchText() {
      const text = getCombinedPitchString();
      if (!text) {
        showToast('Naskah pitch masih kosong. Silakan isi kolom pitch terlebih dahulu.');
        return;
      }

      // Gunakan textarea tersembunyi + document.execCommand('copy') agar aman di semua iframe/browser
      const tempArea = document.createElement('textarea');
      tempArea.value = text;
      tempArea.style.position = 'fixed';
      tempArea.style.opacity = '0';
      document.body.appendChild(tempArea);
      tempArea.select();
      try {
        document.execCommand('copy');
        showToast('Naskah Elevator Pitch berhasil disalin ke papan klip!');
      } catch (err) {
        showToast('Gagal menyalin otomatis. Silakan blok dan salin teks secara manual.');
      }
      document.body.removeChild(tempArea);
    }

    // Timer 60 Detik
    let pitchTimerSeconds = 60;
    let pitchTimerInterval = null;

    function togglePitchTimer() {
      const btn = document.getElementById('pitch-timer-toggle');
      if (pitchTimerInterval) {
        clearInterval(pitchTimerInterval);
        pitchTimerInterval = null;
        btn.textContent = 'Lanjut';
      } else {
        if (pitchTimerSeconds <= 0) pitchTimerSeconds = 60;
        btn.textContent = 'Jeda';
        pitchTimerInterval = setInterval(() => {
          pitchTimerSeconds--;
          updateTimerDisplay();
          if (pitchTimerSeconds <= 0) {
            clearInterval(pitchTimerInterval);
            pitchTimerInterval = null;
            btn.textContent = 'Mulai';
            showToast('Waktu 60 detik selesai! Latihan pitch Anda sudah tepat waktu.');
          }
        }, 1000);
      }
    }

    function resetPitchTimer() {
      if (pitchTimerInterval) {
        clearInterval(pitchTimerInterval);
        pitchTimerInterval = null;
      }
      pitchTimerSeconds = 60;
      document.getElementById('pitch-timer-toggle').textContent = 'Mulai';
      updateTimerDisplay();
    }

    function updateTimerDisplay() {
      const mins = String(Math.floor(pitchTimerSeconds / 60)).padStart(2, '0');
      const secs = String(pitchTimerSeconds % 60).padStart(2, '0');
      const display = document.getElementById('pitch-timer-display');
      display.textContent = `${mins}:${secs}`;
      if (pitchTimerSeconds <= 10) {
        display.classList.add('text-pink-700');
      } else {
        display.classList.remove('text-pink-700');
      }
    }

    /* ========================================================================
       14. KAMUS MINI (PENCARIAN REAL-TIME)
       ======================================================================== */
    function renderGlossary(query = '') {
      const q = query.trim().toLowerCase();
      const filtered = GLOSSARY_TERMS.filter(item =>
        item.term.toLowerCase().includes(q) || item.def.toLowerCase().includes(q)
      );

      const grid = document.getElementById('glossary-grid');
      if (filtered.length === 0) {
        grid.innerHTML = `<div class="col-span-full bento-card p-6 text-center text-slate-600">Tidak ditemukan istilah yang cocok dengan kata kunci "<strong>${escapeHtml(query)}</strong>".</div>`;
        return;
      }

      const cardAccents = ['border-purple-200', 'border-pink-200', 'border-amber-200'];
      grid.innerHTML = filtered.map((item, idx) => `
        <article class="bento-card p-5 border-t-4 ${cardAccents[idx % 3]}">
          <h4 class="text-lg font-bold text-purple-950 font-display">${escapeHtml(item.term)}</h4>
          <p class="text-base text-slate-700 mt-2 leading-relaxed">${escapeHtml(item.def)}</p>
        </article>
      `).join('');
    }

    /* ========================================================================
       15. AKSI GLOBAL: EKSPOR RINGKASAN (PRINT/PDF), HAPUS CONTOH, RESET DATA
       ======================================================================== */
    function exportSummaryPrint() {
      const p = appState.profile;
      const m = computeFinancialMetrics();
      const recs = calculateFundingRecommendations().slice(0, 3);
      const nowStr = new Date().toLocaleDateString('id-ID', { dateStyle: 'full' });

      document.getElementById('print-date-line').textContent = `Dicetak pada: ${nowStr}`;
      document.getElementById('print-content-body').innerHTML = `
        <div class="print-box">
          <h2 class="text-lg font-bold mb-2">1. Profil Usaha Kesehatan</h2>
          <p><strong>Nama Usaha:</strong> ${escapeHtml(p.name || '-')} (${escapeHtml(p.type)})</p>
          <p><strong>Tahap & Omzet:</strong> ${p.stage === 'baru' ? 'Baru Mulai' : 'Sudah Berjalan'} • Omzet ${formatRupiah(p.monthlyRevenue)}/bulan</p>
          <p><strong>Kondisi:</strong> Arus kas ${escapeHtml(p.cashFlow)}, Melepas kepemilikan: ${escapeHtml(p.willingEquity)}, Aset jaminan: ${escapeHtml(p.hasCollateral)}</p>
        </div>

        <div class="print-box">
          <h2 class="text-lg font-bold mb-2">2. Ringkasan Kebutuhan Dana</h2>
          <p><strong>Total Biaya Awal Sekali Bayar:</strong> ${formatRupiah(m.startupTotal)}</p>
          <p><strong>Biaya Operasional Bulanan (Burn Rate):</strong> ${formatRupiah(m.monthlyBurn)}</p>
          <p><strong>Dana Cadangan (3 Bulan / 6 Bulan):</strong> ${formatRupiah(m.reserve3Mo)} / ${formatRupiah(m.reserve6Mo)}</p>
          <p><strong>Total Kebutuhan Disarankan (Awal + 6 Bln):</strong> ${formatRupiah(m.recommendedTotal6Mo)}</p>
          <p><strong>Uang Dimiliki Saat Ini:</strong> ${formatRupiah(m.cashOwned)} (Runway: ${m.monthlyBurn > 0 ? m.runwayMonths.toFixed(1) + ' bulan' : '-'})</p>
          <p><strong>Kekurangan Dana yang Dicari:</strong> ${formatRupiah(m.fundingGap)}</p>
        </div>

        <div class="print-box">
          <h2 class="text-lg font-bold mb-2">3. Top 3 Rekomendasi Sumber Dana</h2>
          <ol class="list-decimal pl-5 space-y-1">
            ${recs.map(r => `<li><strong>${escapeHtml(r.name)} (Skor ${r.score}/100):</strong> ${escapeHtml(r.reason)}</li>`).join('')}
          </ol>
        </div>

        <div class="print-box">
          <h2 class="text-lg font-bold mb-2">4. Naskah Elevator Pitch</h2>
          <p>${escapeHtml(getCombinedPitchString() || 'Belum diisi.')}</p>
        </div>
      `;

      window.print();
    }

    function confirmClearDemo() {
      openModal(
        'Hapus Data Contoh?',
        'Semua data contoh "Toko Sehat Sentosa" akan dikosongkan menjadi Rp 0 agar Anda bisa mengisi data usaha kesehatan Anda sendiri dari awal.',
        [
          {
            label: 'Ya, Kosongkan Sekarang',
            primary: true,
            onClick: () => {
              const currentTab = appState.activeTab;
              appState = getEmptyState();
              appState.activeTab = currentTab;
              saveState();
              refreshAllViews();
              closeModal();
              showToast('Data contoh berhasil dikosongkan. Silakan isi data usaha Anda.');
            }
          },
          { label: 'Batal', primary: false, onClick: closeModal }
        ]
      );
    }

    function confirmResetDemo() {
      openModal(
        'Reset ke Data Awal?',
        'Seluruh perubahan akan dikembalikan ke data contoh awal ("Toko Sehat Sentosa"). Lanjutkan?',
        [
          {
            label: 'Ya, Reset Data',
            primary: true,
            onClick: () => {
              const currentTab = appState.activeTab;
              appState = getDemoState();
              appState.activeTab = currentTab;
              saveState();
              refreshAllViews();
              closeModal();
              showToast('Aplikasi berhasil dikembalikan ke data awal.');
            }
          },
          { label: 'Batal', primary: false, onClick: closeModal }
        ]
      );
    }

    /* ========================================================================
       16. KOMPONEN MODAL KUSTOM & TOAST NOTIFICATION
       ======================================================================== */
    function openModal(title, bodyHtml, buttons = []) {
      document.getElementById('modal-title').textContent = title;
      document.getElementById('modal-body').innerHTML = bodyHtml;

      const actionsEl = document.getElementById('modal-actions');
      actionsEl.innerHTML = '';
      buttons.forEach(btn => {
        const buttonEl = document.createElement('button');
        buttonEl.type = 'button';
        buttonEl.textContent = btn.label;
        buttonEl.className = btn.primary
          ? 'px-5 py-2.5 rounded-xl bg-gradient-brand text-white font-semibold text-base hover:opacity-95 transition cursor-pointer'
          : 'px-5 py-2.5 rounded-xl bg-slate-100 text-slate-800 font-semibold text-base hover:bg-slate-200 transition cursor-pointer';
        buttonEl.onclick = btn.onClick;
        actionsEl.appendChild(buttonEl);
      });

      const modal = document.getElementById('custom-modal');
      modal.classList.remove('hidden');
    }

    function closeModal() {
      document.getElementById('custom-modal').classList.add('hidden');
    }

    // Tutup modal dengan tombol Escape
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') closeModal();
    });

    function showToast(message) {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      toast.className = 'pointer-events-auto bg-slate-900 text-white px-4 py-3 rounded-2xl shadow-lg text-sm sm:text-base font-medium border border-purple-400/30 transition-opacity duration-300';
      toast.textContent = message;
      container.appendChild(toast);

      setTimeout(() => {
        toast.style.opacity = '0';
        setTimeout(() => toast.remove(), 300);
      }, 3200);
    }

    /* ========================================================================
       17. INISIALISASI SAAT HALAMAN DIMUAT
       ======================================================================== */
    window.addEventListener('DOMContentLoaded', () => {
      appState = loadState();
      renderGlossary('');
      switchTab(appState.activeTab || 'dashboard');
    });
  </script>
</body>
</html>
